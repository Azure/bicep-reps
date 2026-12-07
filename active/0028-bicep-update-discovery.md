---
REP Number: "Unassigned"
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
- **Dependency kind**: One of artifacts, the Bicep CLI, or (deferred) resources. Each kind has its own declaration site, version scheme, and source of versions.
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

| | Artifacts | Resources | Bicep CLI |
| --- | --- | --- | --- |
| Declared in | `module` and `extension` references in `.bicep` files; `extensions` in `bicepconfig.json` | `resource` declarations in `.bicep` files | `bicep.version` in `bicepconfig.json` |
| Version scheme | Usually SemVer tags | Dates, optionally with a suffix such as `-preview` | SemVer |
| Update cadence | Frequent | Rare and deliberate | Frequent |
| Source of versions | OCI registries, mostly the Microsoft Artifact Registry | Types built into each Bicep release | The Bicep CDN, which mirrors GitHub releases |
| Tracks | Published infrastructure code, such as AVM, and extension types | Azure Resource Manager (ARM) resource provider API contracts | The compiler |

Modules and extensions share one kind because they share everything that matters here: both are OCI artifacts with SemVer tags, resolved through the same aliases and registry code, and REP 0022 already treats them uniformly.

Artifacts and the CLI map to existing Dependabot patterns: Rust has separate [`cargo`](https://github.com/dependabot/dependabot-core/tree/main/cargo) and [`rust_toolchain`](https://github.com/dependabot/dependabot-core/tree/main/rust_toolchain) ecosystems, split along the same line between packages and the compiler.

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

One group covers the different dependency kinds; there are no kind-specific subgroups. Discovery reports every supported kind unless restricted with `--kind artifacts` or `--kind cli`. Updates identify the kind from the target: an artifact reference for modules and extensions, or `bicep@<version>` for the CLI pin. Resource API versions remain [deferred](#resource-api-versions-deferred); adding them later would require a new kind and a defined update target syntax, not another command group.

The name covers both artifacts and the CLI pin without suggesting that Bicep is a package manager. It also avoids the ambiguity of a top-level update command, which could be read as upgrading the running CLI itself, as [`az bicep upgrade`](https://learn.microsoft.com/en-us/cli/azure/bicep#az-bicep-upgrade) does.

#### Discovery operation

```text
bicep dependency outdated <file> [--kind artifacts|cli] [--exclude <glob>]... [--config <path>] [--format human|json]
bicep dependency outdated --pattern <glob> [--pattern <glob>]... [--kind artifacts|cli] [--exclude <glob>]... [--config <path>] [--format human|json]
```

The input is either one explicit file or a union of glob matches, following the `--pattern` convention of `build`, `lint`, `format`, and `restore`. These new operations allow `--pattern` to repeat; this is a requirement for their implementation, not a claim that existing commands support repetition. Patterns are relative to the current directory and can name different directories. Bicep deduplicates matched entrypoints before following the graph. The file and pattern forms are mutually exclusive, and an empty union is an input error.

For example, `bicep dependency outdated --pattern 'infra/*.bicep' --pattern 'infra/*.bicepparam' --pattern 'apps/*.bicep'` analyzes both file types and multiple directories in one invocation, without relying on brace expansion.

`--kind` restricts the report to one kind; without it, every supported kind is reported. Automation should always pass `--kind`. `--exclude` (repeatable) names files that are read to follow the graph but never reported or edited, which is how Dependabot's `exclude-paths` reaches Bicep. Exclusion globs match normalized, current-directory-relative paths with `/` separators, the same paths used in JSON; local callers can use `../` to exclude reached files outside that directory. Hosted jobs still reject references outside the repository. `--config` behaves as in [REP 0029](https://github.com/Azure/bicep-reps/blob/main/active/0029-cli-config-option.md). `--format` defaults to `human`, and the command makes no changes.

Human output groups occurrences by kind and shows only those with a newer version:

```text
$ bicep dependency outdated infra/main.bicep
Artifacts
  Source                  Dependency                                                   Current        Latest
  shared/storage.bicep:1  br/public:avm/res/storage/storage-account                    0.6.0          0.33.1
  bicepconfig.json:3      br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0    0.1.8-preview  1.0.0

Bicep CLI
  Source                  Dependency                                                   Current        Latest
  build/bicepconfig.json:1  bicep                                                      0.50.0         0.51.0
```

**Dependency** is written the way it's written in source; add `:` or `@` and a version to pass it to `bicep dependency update`. **Latest** is the newest stable version at the dependency's [source](#version-sources); when the current version is itself a prerelease, prereleases are considered too, so a preview extension can move to a newer preview or to a stable release. This prerelease filter is a policy of the human table, applied after strict SemVer parsing and precedence comparison; it is not inherited from the module linter. The table states what's available; it doesn't recommend updating. When nothing is newer, the command prints `No newer versions found.` rather than an empty table.

This shape follows [`npm outdated`](https://docs.npmjs.com/cli/v11/commands/npm-outdated/) and [`dotnet package list --outdated`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-list), which also offers a versioned JSON format for tools. npm's extra "Wanted" column is the newest version within the range in `package.json`; Bicep artifacts are exact pins, so there's no equivalent.

With `--format json`, the command writes an inventory to stdout. Dependencies are grouped by canonical identity, with every occurrence and every comparable version, including prereleases regardless of the current version, so a caller can apply its own policy:

```json
{
  "schemaVersion": 1,
  "bicep": {
    "running": "0.51.0",
    "constraints": [
      { "constraint": "0.50.0", "declaredIn": ["build/bicepconfig.json"] }
    ],
    "satisfied": false,
    "resolved": "0.50.0",
    "downloadUrl": "https://downloads.bicep.azure.com/v0.50.0/bicep-linux-x64"
  },
  "dependencies": [
    {
      "kind": "artifacts",
      "type": "module",
      "name": "br:mcr.microsoft.com/bicep/avm/res/storage/storage-account",
      "versions": [
        { "version": "0.6.0", "publishedAt": "2024-02-09T08:45:33Z" },
        { "version": "0.6.1", "publishedAt": "2024-02-16T10:03:40Z" },
        { "version": "0.33.1", "publishedAt": "2026-09-16T08:17:53Z" }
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
      "kind": "artifacts",
      "type": "extension",
      "name": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0",
      "versions": [
        { "version": "0.1.8-preview", "publishedAt": "2025-01-22T21:20:13Z" },
        { "version": "0.1.9-preview", "publishedAt": "2025-01-28T18:43:54Z" },
        { "version": "0.2.0-preview", "publishedAt": "2025-03-11T20:43:08Z" },
        { "version": "1.0.0", "publishedAt": "2026-01-08T19:57:28Z" }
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
      "kind": "cli",
      "name": "bicep",
      "versions": [
        { "version": "0.50.0", "publishedAt": "2027-01-12T18:00:00Z" },
        { "version": "0.51.0", "publishedAt": "2027-02-09T18:00:00Z" }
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

- `bicep` describes the running CLI and the effective `bicep.version` constraints across all reached files, used by the [bootstrap](#bicep-cli-bootstrap) below. `running` is a version string; `constraints` is an array grouping each distinct constraint string with the paths that declare it, deduplicating inherited declarations. It remains present even with `--kind artifacts`. `satisfied` is a boolean or `null` when unknown; `resolved` and `downloadUrl` are strings or `null`. All five fields are always present.
- `name` is the canonical identity: for artifacts, the fully qualified reference with aliases resolved through each occurrence's own effective configuration. It's the form automation should pass to `update`. `type` distinguishes modules from extensions.
- `versions` lists every comparable version known at the source, with `publishedAt` where the source provides it, which Dependabot needs for [cooldowns](#release-dates-for-cooldowns). Dependabot applies its own prerelease and other filters to this list, independently of the human table.
- Paths are relative to the current directory, and positions are 1-based. An occurrence's position identifies the opening quote of the reference or version string. An occurrence declared in configuration, such as a CLI pin or an extension, is in the file that declares it, which can differ for each source file.
- `errors` is always an array. Each error has a stable `code` and a human-readable `message`; `location` identifies a source or configuration file when available, with 1-based `line` and `column` when known. Callers use codes, not message text, for decisions.

The pin-resolution fields have these meanings:

| Pin state | `constraints` | `satisfied` | `resolved` / `downloadUrl` | `errors` / exit code |
| --- | --- | --- | --- | --- |
| No effective pin | `[]` | `true` | Both `null`; no handoff needed | `[]` / 0 |
| At least one release satisfies all constraints | Declared constraints and files | Whether `running` satisfies all constraints | Newest matching CDN version and its URL for the running platform | `[]` / 0, even when `satisfied` is `false` |
| Reached pins conflict | Declared constraints and files | `false` | Both `null` | `bicep-version-conflict` / 1 |
| Constraints are compatible but no published release matches | Declared constraints and files | Whether `running` satisfies all constraints | Both `null` | `bicep-version-not-found` / 1 |
| Configuration or release lookup prevents resolution | Constraints discovered before failure | `null` (unknown) | Both `null` | `config-read-failed`, `bicep-version-invalid`, or `cli-release-lookup-failed`, as appropriate / 1 |

The success rows assume no unrelated discovery errors. A conflict is an error for this invocation, including with `--kind cli`, not merely a request to switch compilers. `satisfied: false` with a non-null `resolved` and no errors is the successful bootstrap handoff shown above. A combined invocation requests one common compiler; unrelated entrypoints can require different compilers without either project being invalid. Their combined constraints may conflict or may overlap only where no release exists. The adapter handles both cases by splitting the invocation as described below, not by accepting the failed inventory.

Occurrences are retained even when they cannot supply candidates:

| `status` | Additional fields | Meaning |
| --- | --- | --- |
| `checked` | None | Lookup succeeded, including when no newer version exists. |
| `unsupported` | `reason`, such as `non-comparable-tag`, `template-spec`, `digest-reference`, `version-range`, or `reference-kind-not-supported` | Reference cannot be edited by this preview; not an error by itself. |
| `error` | None | Analysis or lookup failed; a matching entry in `errors` identifies the occurrence and the failure, such as `registry-auth-failed`. |

An unsupported or failed occurrence keeps its original `reference`, `version` when present, and location. Use the canonical `name` when resolvable, otherwise the original versionless dependency reference; `versions` is empty if no versions could be obtained. Callers must inspect occurrence status before selecting an update.

A CLI range occurrence has `kind: "cli"` on its dependency, `status: "unsupported"`, `reason: "version-range"`, and `reference` containing the original range text; `version` is omitted because there is no exact installed version to update. The range still participates in `bicep.constraints` and bootstrap resolution. Dependabot reports it but does not propose an edit.

For a recognized invocation requesting JSON, stdout contains exactly one inventory object, including on analysis, input-validation, or lookup failure. Exit code 0 means no errors, including an empty `dependencies` array or unsupported occurrences; exit code 1 means `errors` is nonempty. An early input failure uses `dependencies: []` and the unknown-resolution pin state above, with an `invalid-input` error. A failed inventory may be partial; Dependabot must not propose updates from it. Human-readable diagnostics also go to stderr, never stdout. Command-line syntax errors that prevent invocation and abrupt process failures need not produce JSON; callers must handle nonzero exits with absent or invalid JSON. Neither stream contains credentials.

Artifact tags and dates in these examples are real, though the module's `versions` list is abbreviated. Bicep CLI versions are hypothetical future releases that include these operations. The JSON is a versioned CLI contract with its own `schemaVersion`, not an export of compiler objects. Bicep commits to keeping a schema version stable once it ships outside experimental, and adds new kinds or fields under the same version only when older callers can ignore them. The `bicep` block is part of every schema version, because a newer CLI uses it to hand off to an older one.

#### Update operation

```text
bicep dependency update <file> <dependency> [--from <version>] [--exclude <glob>]... [--config <path>] [--format human|json]
bicep dependency update --pattern <glob> [--pattern <glob>]... <dependency> [--from <version>] [--exclude <glob>]... [--config <path>] [--format human|json]
```

The file and repeatable-pattern forms select entrypoints exactly as for `outdated`; `--format` defaults to `human`. `<dependency>` names a dependency and its target version in Bicep's own syntax:

```sh
bicep dependency update infra/main.bicep 'br/public:avm/res/storage/storage-account:0.8.0'
bicep dependency update infra/main.bicep 'br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:1.0.0' --from 0.1.8-preview
bicep dependency update infra/main.bicep 'bicep@0.51.0'
```

Artifacts use the `:tag` form of an artifact reference, and the CLI uses the reserved name `bicep`. That name can't be confused with an artifact, which always has a scheme or alias prefix.

`update` applies these rules:

- Change every non-excluded, reachable occurrence whose identity matches and whose version is older than the target, including artifacts declared in configuration.
- Updating an extension edits matching `extension` declarations and `extensions` entries in `bicepconfig.json`.
- Leave occurrences already at or past the target alone: updating `0.6.0` and `0.8.0` occurrences to `0.8.0` moves only the first.
- Resolve an input alias through each entrypoint's effective configuration, and compare each occurrence through its own. Equivalent alias and canonical references match, and each keeps its own spelling.
- Reject an alias that resolves to different registries across the graph as ambiguous; the caller must pass the canonical `name` from `outdated`.
- With `--from`, change only occurrences currently at that version. Dependabot always passes it so the pull request changes exactly the requirements it describes.
- For a CLI pin, edit the configuration file that declares `bicep.version`, including a base configuration reached through `extends`.

Only the version text changes; aliases, formatting, comments, and other references are preserved. Before writing anything, `update` checks that:

- at least one occurrence would change;
- the target exists at the dependency's source: a registry tag or a CDN release;
- the target compares with the current versions as SemVer, so a non-comparable tag is never "upgraded"; and
- a CLI pin is an exact version, not a range.

If any check fails, it exits with code 1 and changes nothing; otherwise all edits are written together and it exits with code 0. Human output is `Updated br/public:avm/res/storage/storage-account 0.6.0 -> 0.8.0 in shared/storage.bicep`.

With `--format json`, stdout contains exactly one object with `schemaVersion`, `changedFiles`, and `errors`. Success is `{"schemaVersion":1,"changedFiles":["shared/storage.bicep"],"errors":[]}`. A pre-write failure returns an empty `changedFiles` array and errors using the discovery error shape, with human-readable diagnostics also on stderr:

```json
{
  "schemaVersion": 1,
  "changedFiles": [],
  "errors": [
    { "code": "no-matching-occurrences", "message": "No occurrences match the dependency and --from version." }
  ]
}
```

Other stable pre-write error codes are `invalid-input`, `ambiguous-dependency`, `target-version-not-found`, `non-comparable-tag`, and `non-exact-cli-pin`, plus the applicable configuration and lookup codes from discovery. The same exception for command-line syntax errors and abrupt process failures applies. Dependabot requires both exit code 0 and an empty `errors` array before accepting changed files.

`update` applies no selection policy of its own. Its caller has already chosen an exact version, whether a person reading `outdated` or Dependabot applying its own filters. This mirrors [`cargo update <spec> --precise <version>`](https://doc.rust-lang.org/cargo/commands/cargo-update.html), [`go get <module>@<version>`](https://go.dev/ref/mod#go-get), [`npm install <package>@<version>`](https://docs.npmjs.com/cli/v11/commands/npm-install/), and [`dotnet package add <package> --version <version>`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-add). It's also Dependabot's own model: one dependency moves to one version across every file that requires it.

#### Following the source and configuration graph

`bicep dependency outdated main.bicep` follows the local references it reaches, including local targets selected through aliases or redirects. For each reached file, Bicep resolves its own effective configuration, including an `extends` chain that can leave the entrypoint's directory. Bicep also tracks which file declares each setting, which is how `update` knows to edit a base configuration rather than add an override to the leaf.

Traversal covers local source and configuration only, not the contents of published artifacts. A reference to a file outside the repository can work locally, but a hosted Dependabot job can't read it; the job must report that it couldn't analyze the graph rather than return a partial inventory.

#### Version sources

**Artifacts.** Bicep's registry code lists tags in the resolved repository, using the configured registry and credentials. Never assume a public index: an alias named `public` can point to a mirror. Strict SemVer tags are candidates, including prereleases. Ignore other available tags; if the currently referenced tag is not strict SemVer, report that occurrence as unsupported.

Extract strict SemVer parsing and precedence comparison from [`use-recent-module-versions`](https://github.com/Azure/bicep/pull/14309), not its candidate-selection policy or cached public-module lookup. Its `GetMoreRecentModuleVersions` currently uses strict `SemVersion.Parse` on available versions and does not filter prereleases. Live registry tags are arbitrary, so the shared parser must use `TryParse` rather than throw on an unrelated non-SemVer tag. Keep the linter's existing results unchanged; the human table and Dependabot apply their own prerelease policies on top of the shared comparison.

A reference that a mock or [redirect](https://github.com/Azure/bicep-reps/blob/main/active/0022-artifact-aliases-and-redirects.md) resolves to a local file gets no registry versions; Bicep follows the local file instead. Template Specs and digest references are reported as unsupported.

Private registries rely on Dependabot's existing registry credentials and proxy. That needs an end-to-end test in the packaged updater before we claim support. An authentication failure is an error, never a fallback to a public registry.

**Bicep CLI.** Versions come from the CDN's release list at `https://downloads.bicep.azure.com/releases`, which mirrors GitHub's release objects including `published_at`. This is the same host that `BicepInstaller` in `Azure.Bicep.RpcClient` already uses.

#### Release dates for cooldowns

Dependabot's [`cooldown`](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#cooldown--) waits until a version has been published for a set number of days, so it needs each version's release date. When a date is missing, Dependabot logs that cooldown wasn't applied and proposes the update anyway, so implementation must verify that `publishedAt` is actually populated:

- **CLI releases**: the CDN's release list includes `published_at`.
- **Artifacts**: `bicep publish` and `bicep publish-extension` both write an `org.opencontainers.image.created` annotation to the artifact's manifest. Reading it costs one manifest request per newer tag, so implementation should measure that against large repositories. Artifacts published by other tools may not have the annotation; their versions are reported without `publishedAt`.

#### Bicep CLI bootstrap

The updater always starts with the latest Bicep CLI from the CDN. `bicep-cli` jobs stay on that version, since their job is to find newer CLI releases; artifact jobs switch to the project's pinned version when needed. This happens in the updater's file parser step, described under [Dependabot integration](#dependabot-integration):

1. Run the latest CLI's `bicep dependency outdated --kind <kind> --format json` on all entrypoints. Its `bicep` block reports the effective [`bicep.version`](https://github.com/Azure/bicep-reps/blob/main/active/0011-bicep-version-pinning.md) constraints across every reached file, whether the running CLI satisfies them, and the newest CDN release that does. An unsatisfied but resolvable pin does not itself fail discovery; the operation must bypass compiler-version validation to report this handoff. Configuration, pin-resolution, and lookup failures still produce errors as specified above. A nonzero exit fails the job rather than selecting a compiler from a partial inventory, except for the combined-invocation pin-resolution retry described under [Dependabot integration](#dependabot-integration).
2. For `bicep-cli` jobs, or if the running CLI satisfies all constraints or there's no constraint, use its results.
3. Otherwise, if the pinned release has these operations, download `downloadUrl` and rerun with that version. The download logic is the same as `BicepInstaller`'s, and the `outdated` output is how the CLI shares it with an updater that isn't written in .NET.
4. If the pinned release predates these operations, fail the job with an unsupported-version error naming the minimum Bicep release that includes them; see [pins older than these operations](#pins-older-than-these-operations).
5. Conflicting pins or no matching published release fail step 1 with the defined JSON error and no download target. Either failure persisting within a single entrypoint fails the job; the updater never guesses a compiler.

Running the pinned version means the project is read by the compiler it was written for, and that `CompilerVersionValidator` doesn't reject the project for running the wrong compiler. The CLI-pin update operation must also bypass compiler-version validation so `bicep-cli` jobs can edit an unsatisfied pin using the latest CLI. Unlike the entrypoint-only lookup that the version pinning REP describes for AzCLI, step 1 considers every reached file.

#### Pins older than these operations

Because `bicep.version` shipped before these operations, a repository can pin a Bicep release that predates `bicep dependency` (so step 3 has no pinned CLI to switch to). In that case, `bicep-artifacts` jobs fail with a clear error naming the minimum supported Bicep release rather than falling back to the latest CLI.

`bicep-cli` jobs are unaffected because they always run on the latest CLI. A repository with `bicep-cli` enabled and an exact `bicep.version` pin still gets a pull request to update it, which unblocks `bicep-artifacts` once merged; a version range capped below the minimum supported release (such as `~0.48`) must be widened manually, and the unsupported-version error should say so. Failing on unsupported pins honors the repository's explicit compiler constraint, avoids adding a compiler-version validation bypass to artifact `update`, and stays consistent if `bicep-resources` is added later (where the compiler version determines the type catalog).

#### Resource API versions (deferred)

Resource API version updates aren't part of the initial implementation. Before enabling a `bicep-resources` ecosystem, we need more research on how often an API version change breaks a deployment or changes its behavior, and how severe those changes are. That research should also inform the policy question this REP previously left open: whether to propose only the versions [`use-recent-api-versions`](https://github.com/Azure/bicep/pull/7612) would suggest (with its [730-day maximum age](https://github.com/Azure/bicep/pull/10344) and [90-day grace period](https://github.com/Azure/bicep/pull/19205)), or every newer version once someone has opted in.

The design leaves room for resources without committing to them. They'd be a new `--kind` and a new ecosystem served by the same updater image, with versions from the type catalog of the running Bicep release. Two findings carry forward:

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

A single `bicep` updater image handles every Bicep `package-ecosystem` value and routes them internally, sharing the CLI bootstrap, process runner, and JSON adapter. Following [Dependabot's new ecosystem guide](https://github.com/dependabot/dependabot-core/blob/main/NEW_ECOSYSTEMS.md):

- **File fetcher** clones the repository, as several existing ecosystems do, so Bicep can follow references and `extends` chains without the updater parsing them first. The entrypoints are the `.bicep` and `.bicepparam` files directly in `directory`; `directories` adds more. They select where analysis starts, not the edge of the graph.
- **File parser** downloads the latest CLI from the CDN and runs the [bootstrap](#bicep-cli-bootstrap): `bicep dependency outdated --kind <kind> --format json` with separate `--pattern` options for `.bicep` and `.bicepparam` entrypoints in each configured directory. It runs from the repository root, prefixing each pattern with its repository-relative directory, rather than relying on brace expansion or multiple globbing roots. It translates each `exclude-paths` entry from Dependabot's directory semantics into repository-relative `--exclude` patterns. It reruns with the pinned CLI if the `bicep` block calls for one, records which CLI produced the final results, and maps each dependency to a Dependabot dependency with one requirement per occurrence, carrying `publishedAt` into Dependabot's release metadata. `bicep-cli` jobs skip the switch and always use the latest CLI.
- **Update checker** selects a target version from `versions`, as below.
- **File updater** runs `bicep dependency update --format json` with the same CLI the parser settled on for the affected entrypoints, passing the canonical `name` with its target version, `--from`, and the same entrypoints and exclusions, and returns the changed files.

If a combined discovery invocation returns `bicep-version-conflict` or `bicep-version-not-found`, the parser discards its inventory and retries each explicit entrypoint separately with the latest CLI, applying bootstrap independently. Either error within one entrypoint's reference closure still fails the job. Otherwise, different entrypoints can use different pinned compilers; the adapter retains the CLI and entrypoint associated with each successful inventory instead of inventing one global resolution. This applies to `bicep-cli` jobs too, except that each retry stays on the latest CLI. Shared occurrences are deduplicated by dependency identity and source location; before each edit, the updater rediscovers the affected entrypoints after any earlier edits, so a shared occurrence already updated is not submitted again with a stale `--from`.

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

1. The `bicep-artifacts` job starts with the latest CLI, finds the `0.50.0` pin through the root configuration's `extends`, downloads `0.50.0`, and reruns `outdated` with it. If the pin were older than the first release with these operations, this step would fail with an error naming the minimum supported release; the `bicep-cli` job below would still propose updating the pin.
2. `outdated` follows `infra/main.bicep` to `shared/storage.bicep`, outside `/infra`, and reports every newer tag through `0.33.1`, each with its publication date.
3. Dependabot selects `0.33.1` and runs `bicep dependency update infra/main.bicep 'br:mcr.microsoft.com/bicep/avm/res/storage/storage-account:0.33.1' --from 0.6.0`. Only the tag in `shared/storage.bicep` changes, and it keeps its `br/public:` spelling.
4. The `bicep-cli` job proposes `bicep@0.51.0`, editing `build/bicepconfig.json`, where the pin is declared.
5. The resource API version is untouched; resource updates aren't part of this proposal.

Without Dependabot, a person can run `bicep dependency outdated infra/main.bicep` to see the same table and `bicep dependency update` to apply a version they choose.

## Tradeoffs

- **Separate ecosystems mean separate opt-ins.** Users enable and document each one. This is what keeps compiler or (eventually) resource changes from appearing in an existing artifact job, and the single updater image keeps the implementation cost close to one ecosystem.
- **One edit can reach outside `directory`.** Following the graph can update a shared file used by several deployments. Pull requests show every changed file, and `exclude-paths` keeps files read-only.
- **The JSON output becomes a compatibility commitment.** Bicep must version and maintain it. In exchange, Dependabot doesn't need a Ruby Bicep parser or an unsupported compiler library API.
- **The bootstrap costs a download per job and depends on the CDN.** It's needed for the analysis to run on the project's pinned compiler, and repositories pinned to a release older than these operations must update their pin (which `bicep-cli` can propose for exact pins; ranges capped below the minimum must be widened manually) before `bicep-artifacts` jobs can run.
- **Deferring resources leaves [#8324](https://github.com/Azure/bicep/issues/8324) open.** Its long-standing request goes unanswered for now, in exchange for not automating changes whose deployment risk we haven't measured.

## Alternatives

**One ecosystem with Bicep-side settings.** Dependabot has no ecosystem-specific configuration, so selecting kinds would need a Dependabot section in `bicepconfig.json`. That puts one tool's configuration in another's file, and the kinds would still differ in version scheme, source, and cadence underneath one name.

**Separate ecosystems for modules and extensions.** Both are OCI artifacts with SemVer tags, resolved through the same aliases and registry code, and REP 0022 already treats them as one concept. Splitting them would double the opt-ins without any difference in how updates work.

**One updater image per ecosystem.** Earlier drafts assumed each ecosystem would be its own updater. The Dependabot team prefers one image because each updater carries significant packaging and onboarding overhead, and the ecosystems would share nearly all of it.

**Parse and edit Bicep in the updater.** This is how the proof of concept worked. It duplicates alias, redirect, mock, and configuration resolution, and depends on compiler internals with no compatibility promise. It also leaves people without a native discovery command.

**Occurrence-scoped `update`.** An earlier draft had `update` take a file, line, column, and expected reference. That's exact, but awkward to type, requires rediscovery after every edit, and doesn't match how Dependabot or other package managers model an update. `--from` provides the narrowing that matters.

**Return edits from `outdated`.** `outdated` could return text edits for each candidate and let the updater apply them. This removes a command but leaves people without an update command, and puts file writes back in Ruby.

**Have Bicep switch versions itself.** Go's [`toolchain` directive](https://go.dev/doc/toolchain) and rustup's [`rust-toolchain.toml`](https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file) download and run the pinned compiler automatically. Bicep could do the same for every command, which would help CI and AzCLI as well as Dependabot. That's a broader change to the version pinning design and isn't needed here. If Bicep gains it later, steps 2 and 3 of the bootstrap collapse into Bicep.

**Fall back to the latest CLI for old pins.** When a pin predates `bicep dependency`, Dependabot could run `bicep-artifacts` on the latest CLI with a warning so those repositories still get artifact pull requests immediately. That ignores the repository's explicit pin (risking newer configuration or parsing rules reading the project differently), requires a compiler-version validation bypass on artifact `update`, and wouldn't generalize to future resource updates whose type catalog depends on the compiler version. Because `bicep-cli` already runs on the latest CLI and can propose updating exact pins (while capped ranges can be widened manually), failing `bicep-artifacts` with the minimum supported version is cleaner.

## Rollout plan

1. Coordinate the `dependency` command group with the CLI naming convention proposed in [#33](https://github.com/Azure/bicep-reps/pull/33).
2. Extract strict SemVer parsing and precedence comparison into shared code without changing linter results, and reuse registry lookup for live artifact tags. Keep prerelease selection outside that comparison. Preserve the existing resource linter's handling of every ARM API version suffix for any future resource design; no resource support ships in this rollout.
3. Implement the operations for artifacts and CLI pins, marked experimental in CLI help until the JSON schema stabilizes. Test unsupported references, lookup errors, inherited pins and extension declarations, release dates, and stale `--from` values.
4. Add the `bicep` updater image to dependabot-core with the `bicep-artifacts` and `bicep-cli` ecosystems, run against a prerelease Bicep build. Open the matching smoke test pull request, including cooldown cases for both ecosystems, and validate end to end against public AVM consumers, such as [Azure/alz-bicep-accelerator](https://github.com/Azure/alz-bicep-accelerator) and [Azure-Samples/azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo), then against a private registry before claiming support.
5. Merge and release the Bicep operations, then merge the updater and enable it in hosted Dependabot with the Dependabot team.
6. Research resource API version changes separately; any `bicep-resources` ecosystem gets its own design review.

No ARM feature flag or deployment API change is needed. Discovery doesn't deploy anything, and a proposed version isn't proof that a deployment will succeed with it.

## Unresolved questions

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

_Drafted by Copilot with GPT-6 Sol, Claude Opus 5.5, GPT-6.1 Sol, and Gemini 4 Neon._
