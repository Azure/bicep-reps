---
REP Number: "0028"
Author: andyleejordan (Andy Jordan)
Start Date: 2026-09-18
Feature Status: Private Preview
Bicep Issue Number(s): "[#8324](https://github.com/Azure/bicep/issues/8324)"
---

# Bicep update discovery and Dependabot integration

## Summary

Add two operations under the `bicep dependency` CLI command group. `outdated` reports newer versions of a project's dependencies, as a human-readable table or versioned JSON. `update` moves one named dependency to an exact version everywhere the project references it. Bicep owns reading source and configuration, following local references, looking up versions, and editing files.

Dependabot uses these operations to support Bicep through separate ecosystems, one per kind of dependency. The initial implementation covers two:

| Ecosystem | Updates |
| --- | --- |
| `bicep-artifacts` | Registry module and extension versions referenced from Bicep files and `bicepconfig.json` |
| `bicep-cli` | The `bicep.version` pin in `bicepconfig.json` |

The Dependabot team has agreed to separate ecosystems and prefers to ship a single `bicep` updater image that serves all of them. Resource API version updates, the subject of [#8324](https://github.com/Azure/bicep/issues/8324), are [deferred](#resource-api-versions-deferred) until we've researched how often and how severely an API version change breaks or changes a deployment.

## Terms and definitions

- **Artifact**: A module or extension published to an OCI registry and referenced by Bicep, following the `artifacts` terminology of [REP 0022](https://github.com/Azure/bicep-reps/blob/main/active/0022-artifact-aliases-and-redirects.md).
- **Dependency kind**: One of artifacts, the Bicep version pin, or (deferred) resources. Each kind has its own declaration site, version scheme, and source of versions.
- **Ecosystem**: A Dependabot `package-ecosystem` value that users enable in `dependabot.yml`. Each ecosystem has its own schedule, `allow`/`ignore` rules, grouping, and cooldown.
- **Updater image**: The container image Dependabot runs for an update job. One `bicep` image handles every Bicep ecosystem.
- **Entrypoint**: A Bicep or Bicep parameters file selected for analysis. Files it references can live outside its directory.
- **Occurrence**: One versioned reference in a source or configuration file. The same dependency can have several occurrences at different versions.
- **Effective configuration**: The configuration Bicep resolves for a source file from its nearest `bicepconfig.json` (or `--config`), any `extends` chain, and the built-in defaults, as described in [REP 0023](https://github.com/Azure/bicep-reps/blob/main/final/0023-bicep-configuration-inheritance.md) and [REP 0029](https://github.com/Azure/bicep-reps/blob/main/active/0029-cli-config-option.md).
- **Available version**: A version that exists at the dependency's source. Discovery reports what's available; it doesn't say whether updating is safe.

## Motivation

[dependabot/dependabot-core#15952](https://github.com/dependabot/dependabot-core/issues/15952) asks for Dependabot updates to Azure Verified Modules (AVM), and [#8324](https://github.com/Azure/bicep/issues/8324) has asked for resource API version updates since 2022. Bicep already has the [`use-recent-module-versions`](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/linter-rule-use-recent-module-versions) and [`use-recent-api-versions`](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/linter-rule-use-recent-api-versions) linter rules, but a warning with a "use latest" quick fix isn't an update tool. There's no way to list what's outdated across a project, or to move a dependency to a specific version.

Doing this outside Bicep means reimplementing Bicep. An artifact reference can use an alias, a mock, or a redirect. Configuration can be inherited through `extends` from a file in another directory, or replaced with `--config`. A local module can resolve a different configuration than the file that references it. A Ruby parser and registry client in Dependabot would have to duplicate all of that and keep up as the language changes. We built a proof of concept that way, using a C# helper over `Azure.Bicep.Core`. It updated a public AVM module tag end to end, but it relied on an unsupported library API and couldn't follow configuration inheritance. So Bicep should own discovery and editing, and the Dependabot updater should stay a thin adapter.

### Three kinds of dependency

A Bicep project depends on three different things:

| | Artifacts | Resources | Bicep version pin |
| --- | --- | --- | --- |
| Declared in | `module` and `extension` references in `.bicep` files; `extensions` in `bicepconfig.json` | `resource` declarations in `.bicep` files | `bicep.version` in `bicepconfig.json` |
| Version scheme | Usually SemVer tags | Dates, optionally with a suffix such as `-preview` | SemVer |
| Update cadence | Frequent | Rare and deliberate | Frequent |
| Source of versions | OCI registries, mostly the Microsoft Artifact Registry | Types built into each Bicep release | The Bicep CDN, which mirrors GitHub releases |
| Tracks | Published infrastructure code, such as AVM, and extension types | Azure Resource Manager (ARM) resource provider API contracts | The compiler |

Modules and extensions share one kind because they share everything that matters here: both are OCI artifacts with the same tag syntax, resolved through the same aliases and registry code, and REP 0022 already treats them uniformly.

Artifacts and the Bicep version pin map to existing Dependabot patterns: Rust has separate [`cargo`](https://github.com/dependabot/dependabot-core/tree/main/cargo) and [`rust_toolchain`](https://github.com/dependabot/dependabot-core/tree/main/rust_toolchain) ecosystems, split along the same line between packages and the compiler.

Resources have no direct analog. They resemble versioned type packages, but languages that version types as packages (TypeScript's [`@types`](https://github.com/DefinitelyTyped/DefinitelyTyped) packages, Python's [typeshed](https://github.com/python/typeshed) stubs) do so because types were added after the fact. A Bicep resource's API version selects a resource provider's API contract, and its types are built into Bicep rather than downloaded. Changing that version can change deployment behavior, which is why the Bicep team has [cautioned against automated resource API updates](https://github.com/Azure/bicep/issues/8324#issuecomment-1577531181) and why `use-recent-api-versions` is off by default. If resource updates are ever offered, they must be a deliberate opt-in, never a side effect of enabling artifact updates.

Dependabot configuration has no ecosystem-specific options. With one Bicep ecosystem, users would need some Bicep-side setting to choose which kinds to update, which would put Dependabot configuration into `bicepconfig.json`. Separate ecosystems let each kind use Dependabot's native schedule, filters, grouping, and cooldown, and leave room to add resources later as their own opt-in.

### Goals

1. A native discovery experience that's useful without Dependabot.
2. An exact, explicit update; neither operation silently picks "latest".
3. One source of truth for references, configuration, version sources, and edits, so the Dependabot updater stays thin.
4. A versioned JSON contract between Bicep and Dependabot.
5. Reuse the version lookup and comparison behind Bicep's existing linter rules, rather than building parallel ones.

## Detailed design

### Client side changes

#### Command group

The operations are `bicep dependency outdated` and `bicep dependency update`, following the singular-noun command group convention proposed in [#33](https://github.com/Azure/bicep-reps/pull/33). The group names what the operations act on, not how many dependencies they process, consistent with [`helm dependency`](https://helm.sh/docs/helm/helm_dependency/) and [`dotnet package`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-list).

The group also accepts the short alias `dep` (`bicep dep outdated` and `bicep dep update`). Both commands initially appear as `[Experimental]` in CLI help.

One group covers the different dependency kinds; there are no kind-specific subgroups. Discovery reports every supported kind unless restricted with `--kind artifacts` or `--kind cli`. Updates require both `--kind` and `--target`, so Bicep doesn't have to guess the kind from a prefix. Resource API versions remain [deferred](#resource-api-versions-deferred).

The group name covers both artifacts and the Bicep version pin without suggesting that Bicep is a package manager. CLI help and human output call `cli` the **Bicep version pin**. `outdated --kind cli` reports the project's `bicep.version` in `bicepconfig.json`, and `update --kind cli` edits it. Neither upgrades the installed CLI the way [`az bicep upgrade`](https://learn.microsoft.com/en-us/cli/azure/bicep#az-bicep-upgrade) does.

#### JSON output and failures

With `--format json`, both operations write exactly one JSON object with `schemaVersion: 1` to stdout once they run, even when they report errors. Exit code 0 means `errors` is empty; exit code 1 means it isn't. Human-readable diagnostics go to stderr, never stdout. Neither stream contains credentials.

If Bicep can't parse the command line, validate the arguments, or set up the invocation, the operation never runs. As with other Bicep commands, the CLI writes diagnostics to stderr and exits with a nonzero code, without writing a JSON result to stdout. This includes:

- an invalid `--kind` or `--format`, or a missing `--kind` or `--target` on `update`;
- specifying both `<file>` and `--pattern` or neither, naming a file that doesn't exist or isn't a `.bicep` or `.bicepparam` file, or passing an empty `--pattern` or `--exclude`;
- no files matching any of the supplied patterns, or a missing file named by `--config`.

For example, a missing `--config` file prevents invocation, but a failure to read a `bicepconfig.json` discovered in the workspace produces a JSON result with `config-read-failed`. Bicep uses `bicep-version-invalid` only when the configuration diagnostic identifies the `bicep.version` property. Malformed JSON still yields `config-read-failed` even if the file path contains `bicep.version`. Dependabot and other callers must handle both invocation and operation failures, as well as absent or invalid JSON if the process stops unexpectedly.

#### Discovery operation

```text
bicep dependency outdated <file> [--kind artifacts|cli] [--exclude <glob>]... [--config <path>] [--format human|json]
bicep dependency outdated --pattern <glob> [--pattern <glob>]... [--kind artifacts|cli] [--exclude <glob>]... [--config <path>] [--format human|json]
```

The input is either one explicit file or a union of glob matches, following the `--pattern` convention of `build`, `lint`, `format`, and `restore`. These new operations allow `--pattern` to repeat; this is a requirement for their implementation, not a claim that existing commands support repetition. Patterns are relative to the current directory and can name different directories. Bicep deduplicates matched entrypoints before following the graph. The file and pattern forms are mutually exclusive, and an empty union is an input error.

For example, `bicep dependency outdated --pattern 'infra/*.bicep' --pattern 'infra/*.bicepparam' --pattern 'apps/*.bicep'` analyzes both file types and multiple directories in one invocation, without relying on brace expansion.

`--kind` restricts the report to one kind; without it, every supported kind is reported. Automation should always pass `--kind`. `--exclude` (repeatable) names files that are read to follow the graph but never reported or edited, which is how Dependabot's `exclude-paths` reaches Bicep. Exclusion globs match normalized, current-directory-relative paths with `/` separators, the same paths used in JSON; local callers can use `../` to exclude reached files outside that directory. Hosted jobs still reject references outside the repository. `--config` behaves as in [REP 0029](https://github.com/Azure/bicep-reps/blob/main/active/0029-cli-config-option.md). `--format` defaults to `human`, and the command makes no changes.

Human output uses Spectre.Console to render a table for each kind with newer versions. Only occurrences with a newer version appear (table borders omitted here):

```text
$ bicep dependency outdated infra/main.bicep
Artifacts
  Source                    Dependency                                                   Current        Latest
  bicepconfig.json:3        br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0    0.1.8-preview  1.0.0
  shared/storage.bicep:1    br:mcr.microsoft.com/bicep/avm/res/storage/storage-account   0.6.0          0.33.1

Bicep version pin
  Source                    Dependency                                                   Current        Latest
  build/bicepconfig.json:1  bicep                                                        0.50.0         0.51.0
```

**Source** shows `file:line`. **Dependency** shows the canonical `name` from the JSON inventory, even when the source uses an alias. For `--kind artifacts`, append `:` and the version you choose to that name and pass it as `--target`. For `--kind cli`, pass just the version.

**Latest** is the newest stable version at the dependency's [source](#version-sources); when the current version is itself a prerelease, prereleases are considered too, so a preview extension can move to a newer preview or to a stable release. This prerelease filter is a policy of the human table, applied after strict SemVer parsing and precedence comparison; it is not inherited from the module linter. The table states what's available; it doesn't recommend updating. When discovery succeeds and nothing is newer, the command prints `No newer versions found.` rather than an empty table.

This shape follows [`npm outdated`](https://docs.npmjs.com/cli/v11/commands/npm-outdated/) and [`dotnet package list --outdated`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-list), which also offers a versioned JSON format for tools. npm's extra "Wanted" column is the newest version within the range in `package.json`; Bicep artifacts are exact pins, so there's no equivalent.

With `--format json`, the command writes an inventory to stdout. Artifacts are grouped by type and canonical name. Each dependency lists its occurrences and comparable versions, including prereleases regardless of the current version, so a caller can apply its own policy:

```json
{
  "schemaVersion": 1,
  "dependencies": [
    {
      "kind": "artifacts",
      "type": "extension",
      "name": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0",
      "versions": [
        { "version": "0.1.8-preview", "target": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:0.1.8-preview", "publishedAt": "2025-01-22T21:20:13Z" },
        { "version": "0.1.9-preview", "target": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:0.1.9-preview", "publishedAt": "2025-01-28T18:43:54Z" },
        { "version": "0.2.0-preview", "target": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:0.2.0-preview", "publishedAt": "2025-03-11T20:43:08Z" },
        { "version": "1.0.0", "target": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:1.0.0", "publishedAt": "2026-01-08T19:57:28Z" }
      ],
      "occurrences": [
        {
          "location": { "file": "bicepconfig.json", "line": 3, "column": 37 },
          "reference": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:0.1.8-preview",
          "version": "0.1.8-preview",
          "status": "checked"
        }
      ]
    },
    {
      "kind": "artifacts",
      "type": "module",
      "name": "br:mcr.microsoft.com/bicep/avm/res/storage/storage-account",
      "versions": [
        { "version": "0.6.0", "target": "br:mcr.microsoft.com/bicep/avm/res/storage/storage-account:0.6.0", "publishedAt": "2024-02-09T08:45:33Z" },
        { "version": "0.6.1", "target": "br:mcr.microsoft.com/bicep/avm/res/storage/storage-account:0.6.1", "publishedAt": "2024-02-16T10:03:40Z" },
        { "version": "0.33.1", "target": "br:mcr.microsoft.com/bicep/avm/res/storage/storage-account:0.33.1", "publishedAt": "2026-09-16T08:17:53Z" }
      ],
      "occurrences": [
        {
          "location": { "file": "shared/storage.bicep", "line": 1, "column": 11 },
          "reference": "br/public:avm/res/storage/storage-account:0.6.0",
          "version": "0.6.0",
          "status": "checked"
        }
      ]
    },
    {
      "kind": "cli",
      "name": "bicep",
      "versions": [
        { "version": "0.50.0", "target": "0.50.0", "publishedAt": "2027-01-12T18:00:00Z" },
        { "version": "0.51.0", "target": "0.51.0", "publishedAt": "2027-02-09T18:00:00Z" }
      ],
      "occurrences": [
        {
          "location": { "file": "build/bicepconfig.json", "line": 1, "column": 25 },
          "reference": "0.50.0",
          "version": "0.50.0",
          "status": "checked"
        }
      ]
    }
  ],
  "errors": []
}
```

- `name` is the canonical identity: for artifacts, the fully qualified reference with aliases resolved through each occurrence's own effective configuration. `type` distinguishes modules from extensions.
- `versions` lists every comparable version known at the source, with `publishedAt` when available for [cooldowns](#release-dates-for-cooldowns). Dependabot applies its own prerelease and other filters to this list, independently of the human table.
- Each entry in `versions` pairs `version` with `target`, the canonical artifact reference including its tag or just the CLI version. Dependabot selects a `version` and passes the dependency's `kind` and the selected entry's `target` verbatim to `bicep dependency update --kind <kind> --target <target>`. That keeps the target syntax in Bicep, even for kinds we add later.
- Paths are relative to the current directory, and positions are 1-based. An occurrence's position identifies the opening quote of the reference or version string. An occurrence declared in configuration, such as a Bicep version pin or an extension, is in the file that declares it, which can differ for each source file.
- `errors` is always an array. Each error has a stable `code` and a human-readable `message`; `location` identifies a source or configuration file when available, with 1-based `line` and `column` when known. Callers use codes, not message text, for decisions.

`bicep.version` is a dependency to report, not a constraint on the CLI running `outdated` or `update`. Two entrypoints can pin different releases without having to agree on a compiler. `--kind artifacts` doesn't query the Bicep CDN.

Occurrences are retained even when they cannot supply candidates:

| `status` | Additional fields | Meaning |
| --- | --- | --- |
| `checked` | None | Lookup succeeded, including when no newer version exists. |
| `unsupported` | `reason`, such as `non-comparable-tag`, `template-spec`, `digest-reference`, `version-range`, or `reference-kind-not-supported` | `outdated` can't supply update candidates for this occurrence; not an error by itself. |
| `error` | None | Analysis or lookup failed. One entry in `errors` can cover several occurrences. |

An unsupported or failed occurrence keeps its original `reference`, `version` when present, and location. Use the canonical `name` when resolvable, otherwise the original versionless dependency reference; `versions` is empty if no versions could be obtained. Callers must inspect occurrence status before selecting an update.

A CLI range occurrence has `kind: "cli"` on its dependency, `status: "unsupported"`, `reason: "version-range"`, and `reference` containing the original range text; `version` is omitted because there is no exact pin to update. Dependabot reports it but does not propose an edit.

An empty `dependencies` array or unsupported occurrences alone don't make discovery fail. If Bicep can't load a referenced file or resolve a reference while following the graph, both `outdated` and `update` report `invalid-input`.

Discovery reports a failed registry lookup once at the first affected occurrence, with `registry-auth-failed` for authentication or `registry-lookup-failed` for other registry errors. A failed release lookup yields one `cli-release-lookup-failed` without a location, even if several files pin Bicep. A failed inventory may be partial; Dependabot must not propose updates from it.

Artifact tags and dates in these examples are real, though the module's `versions` list is abbreviated. Bicep CLI versions are hypothetical. The JSON is a versioned CLI contract with its own `schemaVersion`, not an export of compiler objects. Bicep commits to keeping a schema version stable once it ships outside experimental, and adds new kinds or fields under the same version only when older callers can ignore them.

#### Update operation

```text
bicep dependency update <file> --kind artifacts|cli --target <target> [--from <version>] [--exclude <glob>]... [--config <path>] [--format human|json]
bicep dependency update --pattern <glob> [--pattern <glob>]... --kind artifacts|cli --target <target> [--from <version>] [--exclude <glob>]... [--config <path>] [--format human|json]
```

The file and repeatable-pattern forms select entrypoints exactly as for `outdated`; `--format` defaults to `human`. As in `bicep publish <file> --target <ref>`, the only positional argument is the file. Otherwise, the first positional argument would be a file without `--pattern` and a dependency with it.

For `--kind artifacts`, `--target` takes a tagged Bicep reference with a `br:`, `br/<alias>:`, or `<alias>::` prefix. A bare `registry/repo:tag` returns `invalid-input`; Bicep doesn't add `br:` for you. For `--kind cli`, `--target` takes the exact version to write to `bicep.version`:

```sh
bicep dependency update infra/main.bicep --kind artifacts --target 'br/public:avm/res/storage/storage-account:0.8.0'
bicep dependency update infra/main.bicep --kind artifacts --target 'br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:1.0.0' --from 0.1.8-preview
bicep dependency update infra/main.bicep --kind cli --target 0.51.0
```

**Without `--from`, `update` only upgrades.** It changes occurrences older than the target, using strict SemVer precedence for OCI tags and `bicep.version` ordering for Bicep version pins. For example, given `0.6.0`, `0.8.0`, and `latest` references to the same artifact, a target of `0.8.0` changes only `0.6.0`. Bicep skips tags it can't compare. If all matching occurrences have non-comparable tags, or the target tag itself isn't strict SemVer, `update` returns `non-comparable-tag` and suggests specifying `--from`.

**With `--from`, `update` replaces an exact, case-sensitive match.** There's no ordering check, so you can downgrade an artifact or pin an earlier Bicep release. You can also replace opaque OCI tags in either direction, for example `latest` with `1.2.0`, `1.2.0` with `latest`, or `v1.2.0` with `v1.3.0`. If `--from` equals the target version, nothing changes and the command returns `no-matching-occurrences`. Dependabot always passes `--from` so the pull request changes exactly the requirements it describes.

In both cases, `update` applies these rules:

- Change every reachable occurrence that matches the dependency and version criteria, except excluded files, digest-pinned references (`@sha256:...`), and redirected references.
- Updating an extension edits matching `extension` declarations and `extensions` entries in `bicepconfig.json`.
- Resolve an input alias through each entrypoint's effective configuration, and compare each occurrence through its own. Equivalent alias and canonical references match, and each keeps its own spelling.
- Reject an alias that resolves to different registries or repositories across entrypoints as ambiguous; the caller must pass a fully qualified `br:` reference.
- For a Bicep version pin, edit the configuration file that declares `bicep.version`, including a base configuration reached through `extends`.

Only the version text changes; aliases, formatting, comments, and other references are preserved. Before writing anything, `update` checks that:

- at least one occurrence would change;
- for an artifact, the target tag appears exactly as written in the repository's tag list (`--from` needn't still exist in the registry); and
- for `--kind cli`, the pin, target, and `--from` when supplied are valid exact `bicep.version` values, not ranges, and the target exists on the CDN.

If any check fails, `update` exits with code 1 and changes nothing. It prepares all edits in memory before writing the files one at a time. If a write fails, earlier files can remain changed and the process can exit without a JSON result. Dependabot must discard those edits.

On success `update` exits with code 0 and prints one line per change in human output, using the canonical name even if the source uses an alias: `Updated br:mcr.microsoft.com/bicep/avm/res/storage/storage-account 0.6.0 -> 0.8.0 in shared/storage.bicep`.

With `--format json`, a successful update returns `{"schemaVersion":1,"changedFiles":["shared/storage.bicep"],"errors":[]}` for this example. If the operation fails a check before writing, it returns an empty `changedFiles` array and errors using the discovery error shape:

```json
{
  "schemaVersion": 1,
  "changedFiles": [],
  "errors": [
    { "code": "no-matching-occurrences", "message": "No occurrences of 'br:mcr.microsoft.com/bicep/avm/res/storage/storage-account' older than '0.8.0' matched the update criteria." }
  ]
}
```

`invalid-input` covers validation during the operation, such as a malformed artifact reference after alias resolution or an invalid CLI target version. Omitting `--target` altogether is a [command-line error](#json-output-and-failures), not an `invalid-input` result.

Other stable pre-write error codes are `ambiguous-dependency`, `target-version-not-found`, `non-comparable-tag`, and `non-exact-cli-pin`, plus the applicable configuration codes and the same lookup codes as discovery (`registry-auth-failed`, `registry-lookup-failed`, and `cli-release-lookup-failed`). Dependabot requires both exit code 0 and an empty `errors` array before accepting changed files.

The caller chooses the target, whether a person naming a tag or Dependabot applying its own filters. This mirrors [`cargo update <spec> --precise <version>`](https://doc.rust-lang.org/cargo/commands/cargo-update.html), [`go get <module>@<version>`](https://go.dev/ref/mod#go-get), [`npm install <package>@<version>`](https://docs.npmjs.com/cli/v11/commands/npm-install/), and [`dotnet package add <package> --version <version>`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-add). It's also Dependabot's own model: one dependency moves to one version across every file that requires it.

#### Following the source and configuration graph

`bicep dependency outdated main.bicep` follows the local references it reaches, including local targets selected through aliases or redirects. For each reached file, Bicep resolves its own effective configuration, including an `extends` chain that can leave the entrypoint's directory. Bicep also tracks which file declares each setting, which is how `update` knows to edit a base configuration rather than add an override to the leaf.

Traversal covers local source and configuration only, not the contents of published artifacts. A reference to a file outside the repository can work locally, but a hosted Dependabot job can't read it; the job must report that it couldn't analyze the graph rather than return a partial inventory.

#### Version sources

**Artifacts.** Bicep's registry code lists tags in the resolved repository, using the configured registry and credentials. Never assume a public index: an alias named `public` can point to a mirror. `outdated` considers only strict SemVer tags, including prereleases. It reports an occurrence pinned to any other tag as `unsupported` with reason `non-comparable-tag`, even though `update --from` can replace it.

Extract strict SemVer parsing and precedence comparison from [`use-recent-module-versions`](https://github.com/Azure/bicep/pull/14309), not its candidate-selection policy or cached public-module lookup. Its `GetMoreRecentModuleVersions` currently uses strict `SemVersion.Parse` on available versions and does not filter prereleases. Live registry tags are arbitrary, so the shared parser must use `TryParse` rather than throw on an unrelated non-SemVer tag. Keep the linter's existing results unchanged; the human table and Dependabot apply their own prerelease policies on top of the shared comparison.

A reference that a mock or [redirect](https://github.com/Azure/bicep-reps/blob/main/active/0022-artifact-aliases-and-redirects.md) resolves to a local file gets no registry versions; Bicep follows the local file instead. Template Specs and digest references are reported as unsupported.

Private registries rely on Dependabot's existing registry credentials and proxy. That needs an end-to-end test in the packaged updater before we claim support. An authentication failure is an error, never a fallback to a public registry.

**Bicep version pin.** Versions come from the CDN's release list at `https://downloads.bicep.azure.com/releases`, which mirrors GitHub's release objects including `published_at`. This is the same host that `BicepInstaller` in `Azure.Bicep.RpcClient` already uses.

The list includes only the latest 30 or so releases. The current pin needn't appear in that list for `outdated` to report newer versions. If a CLI update target is missing from the list, `update` checks that release's download URL with `HEAD` before reporting `target-version-not-found`.

#### Release dates for cooldowns

Dependabot's [`cooldown`](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#cooldown--) waits until a version has been published for a set number of days, so it needs each version's release date. When a date is missing, Dependabot logs that cooldown wasn't applied and proposes the update anyway, so implementation must verify that `publishedAt` is actually populated:

- **CLI releases**: the CDN's release list includes `published_at`.
- **Artifacts**: `bicep publish` and `bicep publish-extension` both write an `org.opencontainers.image.created` annotation to the artifact's manifest. We verified the annotation on MCR for both AVM modules and Bicep extensions. Artifacts published by other tools may not have it; their versions are reported without `publishedAt`.

Reading the annotation costs one manifest request per tag. Only `outdated --format json` fetches manifests, and only for tags at or above the lowest pinned version of each artifact. Older tags still appear in `versions`, without `publishedAt`. Neither the human table nor `update` needs release dates, so both skip manifest requests entirely.

#### Pinned CLI bootstrap (proposed deferral)

[REP 0011](https://github.com/Azure/bicep-reps/blob/main/active/0011-bicep-version-pinning.md) makes compilation reproducible. Neither dependency operation compiles the project. Artifact tags come from OCI registries and CLI releases come from the CDN. Only [resource API versions](#resource-api-versions-deferred) depend on the type catalog built into a particular compiler. I propose [deferring the bootstrap](#unresolved-questions) along with resources.

If we need the pinned compiler later, the earlier design worked as follows:

1. Start with the bundled CLI. Have `outdated` collect effective pins across all reached files and return a `bicep` block with `running`, `constraints`, `satisfied`, `resolved`, and `downloadUrl`. Check satisfaction locally and resolve a download only if a switch is needed. Keep `bicep-cli` jobs on the bundled CLI so they can update the pin itself.
2. For a job that needs a different compiler, download the newest release satisfying all constraints, rerun discovery with it, and use that same CLI for edits. If the release predates `bicep dependency`, report the minimum supported version rather than silently using a different compiler.
3. If no single release works across entrypoints, discard the combined inventory and retry each entrypoint separately. Fail if an entrypoint still can't resolve its pins. Keep each inventory paired with its compiler and deduplicate shared occurrences before editing.

#### Resource API versions (deferred)

Resource API version updates aren't part of the initial implementation. Before enabling a `bicep-resources` ecosystem, we need more research on how often an API version change breaks a deployment or changes its behavior, and how severe those changes are. That research should also inform the policy question this REP previously left open: whether to propose only the versions [`use-recent-api-versions`](https://github.com/Azure/bicep/pull/7612) would suggest (with its [730-day maximum age](https://github.com/Azure/bicep/pull/10344) and [90-day grace period](https://github.com/Azure/bicep/pull/19205)), or every newer version once someone has opted in.

The design leaves room for resources without committing to them. They'd use `--kind resources` and a new ecosystem served by the same updater image, with versions from the type catalog of the running Bicep release. Bicep would define the `--target` syntax and return it in `versions[].target`, so Dependabot wouldn't need to construct resource references. Two findings carry forward:

- **Preview forms.** ARM API versions aren't marked prerelease only by `-preview`. Bicep's `AzureResourceApiVersion` parser already recognizes `-preview`, `-alpha`, `-beta`, `-rc`, and `-privatepreview`, case-insensitively. The shared comparison code extracted now must keep that behavior, and any future Dependabot version class for resources must treat every one of those as a prerelease and compare versions as dates, never as SemVer.
- **Release dates.** An API version's date is its name, not when it became usable; a version can appear in Bicep's type catalog months later. Cooldowns would need the date of the first Bicep release whose catalog included it.

### Dependabot integration

No new `dependabot.yml` keys or job fields are needed. Each kind is enabled on its own:

```yaml
version: 2
updates:
  - package-ecosystem: "bicep-artifacts"
    directory: "/infra"
    schedule:
      interval: "weekly"
  - package-ecosystem: "bicep-cli"
    directory: "/infra"
    schedule:
      interval: "monthly"
```

A single `bicep` updater image bundles the latest Bicep CLI. Both ecosystems use that copy for discovery and edits, even if the project pins a release older than `bicep dependency`. Neither job downloads a compiler or reruns discovery to satisfy a pin. Following [Dependabot's new ecosystem guide](https://github.com/dependabot/dependabot-core/blob/main/NEW_ECOSYSTEMS.md):

- **File fetcher** clones the repository, as several existing ecosystems do, so Bicep can follow references and `extends` chains without the updater parsing them first. The entrypoints are the `.bicep` and `.bicepparam` files directly in `directory`; `directories` adds more. They select where analysis starts, not the edge of the graph.
- **File parser** runs `bicep dependency outdated --kind <kind> --format json` with separate `--pattern` options for `.bicep` and `.bicepparam` entrypoints in each configured directory. It runs from the repository root, prefixing each pattern with its repository-relative directory, rather than relying on brace expansion or multiple globbing roots. It translates each `exclude-paths` entry from Dependabot's directory semantics into repository-relative `--exclude` patterns. It maps each dependency to a Dependabot dependency with one requirement per occurrence, carrying `publishedAt` into Dependabot's release metadata.
- **Update checker** selects a target version from `versions`, as below.
- **File updater** runs `bicep dependency update --kind <kind> --target <target> --from <version> --format json` with the same CLI, entrypoints, and exclusions the parser used. It passes `kind` and the selected `versions[].target` unchanged, uses the occurrence's current version for `--from`, and returns the changed files.

Shared occurrences are deduplicated by dependency identity and source location. After earlier edits, the updater rediscovers the affected entrypoints so a shared occurrence already updated isn't submitted again with a stale `--from`.

| Ecosystem | Version selection |
| --- | --- |
| `bicep-artifacts` | All `versions`, filtered by `allow`/`ignore` (including SemVer update types), Dependabot's prerelease handling, and cooldown where `publishedAt` is known. Select the newest permitted version; this need not match the module linter, which does not filter prereleases. If the newest is ignored, an older permitted version can still be proposed. |
| `bicep-cli` | CDN releases for exact pins, with cooldown from the discovery JSON's `publishedAt`, populated from the CDN's `published_at`. Range constraints are reported but not edited. |

Files reached from an entrypoint are eligible for updates even if they're outside `directory`, unless excluded with `exclude-paths`; excluded files are still read for analysis. This matches how the Terraform and Cargo ecosystems treat reachable local files. A dependency reached from several entrypoints is proposed once. A reference that leaves the repository fails the job, as described under [graph traversal](#following-the-source-and-configuration-graph).

Before the Bicep operations are merged and published in a release, the integration is validated with a dependabot-core pull request and a matching [smoke test](https://github.com/dependabot/smoke-tests) pull request, run against a prerelease build of Bicep. The tests must show that release dates reach Dependabot and that cooldowns hold back recent versions in both ecosystems. That way the JSON contract, command behavior, and cooldown metadata are proven against a real updater while they can still change.

### Server side changes

None. No new Bicep registry protocol or Azure service is needed. Hosted Dependabot enablement is coordinated with the Dependabot team separately from merging the updater.

### Microsoft.Resources/deployments API changes

None.

### Examples

Consider this repository:

```text
bicepconfig.json          Extends build/bicepconfig.json and declares the extension below
build/bicepconfig.json    { "bicep": { "version": "0.50.0" } }
infra/main.bicep          module storage '../shared/storage.bicep' = { ... }
shared/storage.bicep
```

`bicepconfig.json` contains:

```json
{
  "extends": "./build/bicepconfig.json",
  "extensions": { "microsoftGraph": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:0.1.8-preview" }
}
```

This is the extension at line 3 in the discovery example. `shared/storage.bicep` contains:

```bicep
module sa 'br/public:avm/res/storage/storage-account:0.6.0' = {
  name: 'sa'
}

resource legacy 'Microsoft.Storage/storageAccounts@2025-01-01' existing = {
  name: 'legacy'
}
```

With the `dependabot.yml` above:

1. The `bicep-artifacts` job runs `outdated --kind artifacts` with the bundled CLI. The `0.50.0` pin inherited from `build/bicepconfig.json` doesn't change which CLI runs.
2. `outdated` follows `infra/main.bicep` to `shared/storage.bicep`, outside `/infra`, and reports every newer tag through `0.33.1`, each with its publication date.
3. Dependabot selects `0.33.1` and runs `bicep dependency update infra/main.bicep --kind artifacts --target 'br:mcr.microsoft.com/bicep/avm/res/storage/storage-account:0.33.1' --from 0.6.0 --format json`. Only the tag in `shared/storage.bicep` changes, and it keeps its `br/public:` spelling.
4. The `bicep-cli` job runs `bicep dependency update infra/main.bicep --kind cli --target 0.51.0 --from 0.50.0 --format json`, editing `build/bicepconfig.json`, where the pin is declared.
5. The resource API version is untouched; resource updates aren't part of this proposal.

Without Dependabot, a person can run `bicep dependency outdated infra/main.bicep` to see the same table and `bicep dependency update` to apply a version they choose.

## Tradeoffs

- **Separate ecosystems mean separate opt-ins.** Users enable and document each one. This is what keeps compiler or (eventually) resource changes from appearing in an existing artifact job, and the single updater image keeps the implementation cost close to one ecosystem.
- **One edit can reach outside `directory`.** Following the graph can update a shared file used by several deployments. Pull requests show every changed file, and `exclude-paths` keeps files read-only.
- **The JSON output becomes a compatibility commitment.** Bicep must version and maintain it. In exchange, Dependabot doesn't need a Ruby Bicep parser or an unsupported compiler library API.
- **The bundled CLI can interpret a project differently from its pinned compiler.** Parsing and configuration rules can change between releases. Using the bundled CLI lets older projects get artifact updates without first changing compiler versions, but the project's build still needs to validate the edit with its pinned compiler.
- **Deferring resources leaves [#8324](https://github.com/Azure/bicep/issues/8324) open.** Its long-standing request goes unanswered for now, in exchange for not automating changes whose deployment risk we haven't measured.

## Alternatives

**One ecosystem with Bicep-side settings.** Dependabot has no ecosystem-specific configuration, so selecting kinds would need a Dependabot section in `bicepconfig.json`. That puts one tool's configuration in another's file, and the kinds would still differ in version scheme, source, and cadence underneath one name.

**Separate ecosystems for modules and extensions.** Both are OCI artifacts with the same tag syntax, resolved through the same aliases and registry code, and REP 0022 already treats them as one concept. Splitting them would double the opt-ins without any difference in how updates work.

**One updater image per ecosystem.** Earlier drafts assumed each ecosystem would be its own updater. The Dependabot team prefers one image because each updater carries significant packaging and onboarding overhead, and the ecosystems would share nearly all of it.

**Parse and edit Bicep in the updater.** This is how the proof of concept worked. It duplicates alias, redirect, mock, and configuration resolution, and depends on compiler internals with no compatibility promise. It also leaves people without a native discovery command.

**Occurrence-scoped `update`.** An earlier draft had `update` take a file, line, column, and expected reference. That's exact, but awkward to type, requires rediscovery after every edit, and doesn't match how Dependabot or other package managers model an update. `--from` provides the narrowing that matters.

**Return edits from `outdated`.** `outdated` could return text edits for each candidate and let the updater apply them. This removes a command but leaves people without an update command, and puts file writes back in Ruby.

**Have Bicep switch versions itself.** Go's [`toolchain` directive](https://go.dev/doc/toolchain) and rustup's [`rust-toolchain.toml`](https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file) download and run the pinned compiler automatically. Bicep could do the same for every command, which would help CI and AzCLI as well as Dependabot. That's a broader change to the version pinning design and isn't needed here.

## Rollout plan

1. Coordinate the `dependency` command group with the CLI naming convention proposed in [#33](https://github.com/Azure/bicep-reps/pull/33).
2. Extract strict SemVer parsing and precedence comparison into shared code without changing linter results, and reuse registry lookup for live artifact tags. Keep prerelease selection outside that comparison. Preserve the existing resource linter's handling of every ARM API version suffix for any future resource design; no resource support ships in this rollout.
3. Implement the operations for artifacts and Bicep version pins, marked experimental in CLI help until the JSON schema stabilizes. Test unsupported references, lookup errors, inherited pins and extension declarations, release dates, and stale `--from` values.
4. Add the `bicep` updater image to dependabot-core with the `bicep-artifacts` and `bicep-cli` ecosystems, run against a prerelease Bicep build. Open the matching smoke test pull request, including cooldown cases for both ecosystems, and validate end to end against public AVM consumers, such as [Azure/alz-bicep-accelerator](https://github.com/Azure/alz-bicep-accelerator) and [Azure-Samples/azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo), then against a private registry before claiming support.
5. Merge and release the Bicep operations, then merge the updater and enable it in hosted Dependabot with the Dependabot team.
6. Research resource API version changes separately; any `bicep-resources` ecosystem gets its own design review.

No ARM feature flag or deployment API change is needed. Discovery doesn't deploy anything, and a proposed version isn't proof that a deployment will succeed with it.

## Unresolved questions

**Should we call the dependency kind `compiler` instead of `cli`?** People using Bicep through VS Code, `az bicep`, Azure DevOps, or Ev2 may think of the compiler they pin rather than a CLI they run. `compiler` also matches the `"bicep"` compiler options section in [REP 0011](https://github.com/Azure/bicep-reps/blob/main/active/0011-bicep-version-pinning.md). On the other hand, `cli` names the full Bicep distribution we look up, not just the compiler. If we change it, should we do so consistently across the ecosystem (`bicep-compiler`), the command line (`--kind compiler`), JSON (`"kind": "compiler"`), and error codes (`compiler-release-lookup-failed` and `non-exact-compiler-pin`)?

**Should `bicep-artifacts` enforce `bicep.version` even though it doesn't compile the project?** I propose using the CLI bundled with Dependabot for both ecosystems and [deferring the pinned CLI bootstrap](#pinned-cli-bootstrap-proposed-deferral) until we take up resource API versions. Are there differences in how Bicep releases resolve references or configuration that make this unsafe for artifact edits today?

To resolve through implementation before stabilization:

- **Reachable files**: `dependabot-core` already clones the full repository and normalizes `../` paths in `DependencyFile#path` (used by ecosystems such as Maven and NuGet), so updating reachable files outside `directory` is well grounded; verify hosted Dependabot service behavior (including cross-directory PR deduplication) with Dependabot maintainers during implementation.
- **Release dates**: Verify that `publishedAt` reaches Dependabot's cooldown logic for both ecosystems, as a gate in the integration test pull request, and measure the cost of reading artifact manifests on large repositories.
- **Initial reference coverage**: Artifact versions appear in `module` declarations, compile-time `import ... from 'br:...'`, `.bicepparam` `using 'br:...'`, `extension` declarations, and `extensions` entries in `bicepconfig.json`. The first preview needn't handle all of them; anything not yet handled is reported as `unsupported`, not skipped.

## Out of scope

- Resource API version updates, [deferred](#resource-api-versions-deferred) to a future investigation and design review.
- Dependencies inside published artifacts, Template Spec updates, and digest refreshes.
- Editing `bicep.version` ranges, and range constraints for artifacts.
- Automatic compilation, deployment validation, or merging.
- Bicep automatically switching to a pinned version for all commands.

_Drafted by Copilot with GPT-6 Sol, Claude Opus 5.5, GPT-6.1 Sol, Gemini 4 Neon, and GPT-6.3 Astra._
