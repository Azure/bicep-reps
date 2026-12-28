---
REP Number: 0015
Author: anthony-c-martin (Anthony Martin)
Start Date: 2025-01-23
Feature Status: Public
---

# Preserve Bicep scope and parent relationships in ARM templates

## Summary

Introduce `@scope` and `@parent` in ARM Template JSON so Bicep can emit scope and parent expressions directly, including conditions and loops. A new ARM function, `symbolicRef()`, preserves references to resource declarations. An ID identifies the deployment target; a symbolic reference also tells ARM which declaration to depend on.

For example, suppose `rg` declares a resource group named `shared` in the current subscription. These two expressions target the same group but express different dependencies:

| Bicep | ARM Template JSON | Implicit dependency |
| - | - | - |
| `scope: rg` | `"@scope": "[symbolicRef('rg')]"` | Wait for `rg` if it is being deployed |
| `scope: resourceGroup('shared')` | `"@scope": "[resourceGroup('shared')]"` | None |

## Motivation

Bicep improved upon ARM Templates by offering a stronger concept of "scope", validating many of the restrictions imposed by the deployment engine and generating correct syntax in places where it was previously difficult. In the early days of Bicep, evolving the underlying JSON language was difficult, so much of this functionality had to be implemented in the compiler. This works well enough for simple cases, but breaks down when the compiler has to analyze and rewrite complex expressions at compile time (for example, https://github.com/Azure/bicep/issues/1876). The complexity and number of edge cases grow rapidly when layered with other features such as loops and conditions, reducing velocity for bug fixes and new capabilities.

Now that we have a well-defined mechanism for evolving the ARM Template language via language versions, this proposal introduces standardized scope and parent primitives in Template JSON so Bicep can emit expressions directly rather than reconstructing resource IDs, qualified names, and legacy scope properties at compile time.

This also simplifies work needed to implement https://github.com/Azure/bicep/issues/2246, where scope handling adds significant complexity.

Other issues this may help address or unblock:
* https://github.com/Azure/bicep/issues/1876
* https://github.com/Azure/bicep/issues/2246
* https://github.com/Azure/bicep/issues/3542
* https://github.com/Azure/bicep/issues/947
* https://github.com/Azure/bicep/issues/788
* https://github.com/Azure/bicep/issues/3734
* https://github.com/Azure/bicep/issues/4698
* https://github.com/Azure/bicep/issues/8783
* https://github.com/Azure/bicep/issues/7637
* https://github.com/Azure/bicep/issues/6182
* https://github.com/Azure/bicep/issues/10475
* https://github.com/Azure/bicep/issues/10131
* https://github.com/Azure/bicep/issues/10185
* https://github.com/Azure/bicep/issues/12533
* https://github.com/Azure/bicep/issues/10885

## Detailed design

The proposal requires symbolic names. The prototype uses `2.1-experimental` and `2.2-experimental`. The stable language version is [still open](#unresolved-questions).

### Resource targets

Both `@scope` and `@parent` accept an object or an ARM expression that evaluates to one. ARM determines the target from exactly one of two properties:

| Form | Example | Meaning |
| - | - | - |
| Symbolic reference | `{ "symbol": "rg" }` | Resolve a declaration or copy instance in this template. |
| Concrete identifier | `{ "id": "/subscriptions/<sub>/resourceGroups/shared" }` | Use the fully qualified ID directly, without looking for a matching declaration. |

The property name is case-insensitive and its value must be a non-empty string. Objects with both `symbol` and `id`, or neither, are invalid. Other properties are allowed but do not determine the target. This [duck typing](https://en.wikipedia.org/wiki/Duck_typing) lets ARM consume existing function results without changing their shape.

#### `symbolicRef()` versus `resourceInfo()`

`symbolicRef('rg')` constructs `{ "symbol": "rg" }` without fetching the resource or evaluating its ID. ARM resolves the symbol when `@scope` or `@parent` consumes the object. An unknown symbol is an error. For a collection, specify the instance, for example `symbolicRef('vnets[0]')` or `symbolicRef(format('vnets[{0}]', copyIndex()))`.

`resourceInfo('rg')` continues to return `id`, `name`, `type` and `apiVersion`. Passing that object as a target uses its `id`, **not** the symbol used to produce it. Unlike `symbolicRef('rg')`, it does not imply a provisioning dependency.

Symbols are local to the consuming template. Passing `{ "symbol": "rg" }` to a nested template would refer to the nested template's `rg`, not the caller's. To pass the caller's resource identity, pass an object with an `id` instead. Any required ordering must be established in the caller.

### Resource identity

`@scope` and `@parent` change how a resource's identity is expressed, not how ARM constructs its ID. For example, a subnet declared with `name: 'default'` and a parent virtual network named `vnet1` has the qualified name `vnet1/default`. Its ID ends in `/virtualNetworks/vnet1/subnets/default`, just as if the template had specified the qualified name directly.

`resourceInfo().id`, runtime references, authorization, preflight, What-If, deployment, Complete mode and Deployment Stacks must all use the same resolved resource ID. If a different parent or scope changes that ID between deployments, the existing lifecycle rules apply to two distinct resources, even if the symbolic name is unchanged.

For that subnet, `resourceInfo('subnet').name` returns `default`, matching `subnet.name` in Bicep. `resourceInfo('subnet').id` returns the full ID. Bicep no longer needs `last(split(..., '/'))` to recover the child's own name.

### Changes to Template JSON

#### `@scope`
`@scope` specifies where to deploy or look up a resource. ARM interprets the resolved ID as a tenant, management group, subscription, resource group or extension scope. For example, a symbolic reference to a storage account identifies an extension scope, whereas a reference to a resource group identifies resource group scope.

`tenant()`, `managementGroup()`, `subscription()` and `resourceGroup()` retain their existing return shapes. ARM treats the current tenant's `/tenants/<tenantId>` as `/`, not as a way to target another tenant. Parameterized overloads identify a scope without fetching its metadata. For example, `resourceGroup('rg')` and `resourceGroup()` can identify the same group, but only the latter supplies its `location`.

```jsonc
"managedEnv": {
  "type": "Microsoft.App/managedEnvironments",
  "apiVersion": "2022-03-01",
  "existing": true,
  "@scope": "[resourceGroup('otherRg')]",
  "name": "env"
}
```

* Omitting both structured and legacy scope properties and `@parent` keeps the current deployment's target scope.
* `@scope` cannot be combined with `@parent` or the legacy `scope`, `subscriptionId`, or `resourceGroup` properties. Legacy scope properties remain supported on resources that do not use `@scope` or `@parent`.
* The engine applies the same targeting restrictions as today, and Bicep validates them locally. The example above identifies an existing resource in another resource group. Deploying that environment to the other group still requires a module.
* This applies to `existing` resources as well, so an `existing` resource group declared with `@scope` can itself be used as a scope.
* Nested deployments expand as if the equivalent legacy properties had been specified. The inner template uses the target scope's metadata. Existing API version and `location` requirements apply. Deployments cannot target an extension scope.

#### `@parent`
`@parent` identifies a child resource's immediate parent. The child specifies only its own name segment in `name` and its full resource type in `type`:
```jsonc
"subnet": {
  "type": "Microsoft.Network/virtualNetworks/subnets",
  "apiVersion": "2024-01-01",
  "@parent": "[symbolicRef('vnet')]",
  "name": "subnet"
}
```

* For either target form, the engine derives the immediate parent's resource type from the resolved ID, not from a supplied `type` property. It must equal the child's `type` minus its last segment.
* An `id` can identify a parent outside the template. The engine applies the same targeting restrictions to the child's effective scope. For example, supplying a virtual network ID in another resource group does not permit deploying a subnet there directly.
* The child's evaluated `name` must be a single path segment (no `/`). Its resource ID is `<parent id>/<last type segment>/<name>`.
* `@parent` chains compose across multiple levels (`grandparent` -> `parent` -> `child`); cycles are rejected.
* The child derives its scope from its parent, so `@parent` cannot be combined with `@scope`, `scope`, `subscriptionId`, or `resourceGroup`.
* When `@parent` resolves to a template resource, that parent may be disabled (`condition: false`), because it may already exist. This matches Bicep's behavior today for children of conditional parents.

#### Evaluation

Like `name`, `@scope` and `@parent` must be resolvable at deployment start, without runtime calls such as `reference()`. The engine validates the selected value for each copy instance. An unselected `if()` branch does not need to resolve. If partial evaluation cannot determine a target, it must leave it unresolved rather than default to the current scope.

Resolving an identity is distinct from waiting for a resource to deploy. A disabled resource's identity is evaluated only when needed, for example by `resourceInfo()` or existing Complete mode rules. Circular references encountered while resolving identities are errors, independently of cycles in `dependsOn`.

#### Implicit dependencies
After expanding copies and evaluating conditions, ARM infers dependencies from the selected **symbol**, never by searching for a matching ID. This preserves the author's choice even when several declarations identify the same resource.

| Selected target | Implicit dependency |
| - | - |
| Symbol of a resource being deployed | That declaration or indexed copy instance |
| Symbol of an `existing` resource | Follow its symbolic `@parent` or `@scope` chain to the first resource being deployed, if any |
| Symbol of a disabled resource | None |
| Concrete ID, including a scope function or `resourceInfo()` result | None |

For example, a container whose parent is an `existing` blob service depends on the storage account being deployed if the service names that account as its symbolic parent. It does not wait for the blob service itself. ARM combines inferred and explicit dependencies, removes duplicates and checks the resulting graph for cycles.

### Bicep code generation
The target object shapes are an ARM JSON contract, not new Bicep types. Bicep accepts `scope: rg`, not `scope: { symbol: 'rg' }` or `scope: symbolicRef('rg')`. Neither `symbolicRef()` nor `resourceInfo()` is exposed as a Bicep function.

With the experimental feature enabled, Bicep uses symbolic names and emits:

| Bicep | ARM Template JSON |
| - | - |
| `parent: vnet` | `"@parent": "[symbolicRef('vnet')]"` |
| `parent: vnets[i]` (where `i` is the copy index) | `"@parent": "[symbolicRef(format('vnets[{0}]', copyIndex()))]"` |
| `scope: storageAccount` | `"@scope": "[symbolicRef('storageAccount')]"` |
| `scope: resourceGroup('other')` | `"@scope": "[resourceGroup('other')]"` |
| `subnet.id` | `"[resourceInfo('subnet').id]"` |

Nested resource declarations use the same `@parent` form. Bicep does not emit a separate `dependsOn` solely for a parent or scope relationship. It validates each conditional branch independently: parent branches must have the same resource type and scope branches must have the same scope kind.

### External tooling & schema impact
Because `@scope` and `@parent` replace legacy scope properties and allow child resources to use a single-segment `name`, downstream tools that inspect Template JSON directly (such as ARM TTK, PSRule, deployment template JSON schemas, the Azure Portal template viewer, Az CLI/PowerShell helpers, and Bicep's own local template evaluator) will need updates if they reconstruct resource IDs from `type` + `/`-separated `name` segments or read legacy `scope`/`subscriptionId`/`resourceGroup` properties directly.

## Examples

### Conditional module scope

Deploy a module to either a new resource group or an existing one:

```bicep
targetScope = 'subscription'

param createRg bool
param existingRgName string

resource rg 'Microsoft.Resources/resourceGroups@2024-03-01' = if (createRg) {
  name: 'newRg'
  location: 'eastus'
}

module mod 'mod.bicep' = {
  name: 'mod'
  scope: createRg ? rg : resourceGroup(existingRgName)
}
```

Instead of splitting the expression across legacy scope properties, Bicep emits a single `if()`. The module waits for `rg` only when `createRg` is true:

```jsonc
"mod": {
  "type": "Microsoft.Resources/deployments",
  "apiVersion": "2025-04-01",
  "@scope": "[if(parameters('createRg'), symbolicRef('rg'), resourceGroup(parameters('existingRgName')))]",
  "name": "mod"
  // other properties omitted
}
```

### Conditional parent

```bicep
param useA bool

resource vnetA 'Microsoft.Network/virtualNetworks@2024-01-01' = { name: 'vnetA', location: 'eastus' }
resource vnetB 'Microsoft.Network/virtualNetworks@2024-01-01' = { name: 'vnetB', location: 'eastus' }

resource subnet 'Microsoft.Network/virtualNetworks/subnets@2024-01-01' = {
  parent: useA ? vnetA : vnetB
  name: 'subnet'
}

output subnetId string = subnet.id
```
```jsonc
"subnet": {
  "type": "Microsoft.Network/virtualNetworks/subnets",
  "apiVersion": "2024-01-01",
  "@parent": "[if(parameters('useA'), symbolicRef('vnetA'), symbolicRef('vnetB'))]",
  "name": "subnet"
}
// outputs.subnetId: "[resourceInfo('subnet').id]"
```

## Prototype learnings

The prototype covers Bicep compilation and ARM template processing, not deployment execution. Both ARM evaluators accept symbolic targets and concrete IDs, including parents not declared in the template.

* **Local comparison:** all 225 user-submitted Bicep examples compiled and passed template validation with the feature enabled. For the 145 examples evaluated locally with placeholder parameters, the compared resource IDs, dependencies and string representations of outputs matched with and without the feature. The resource comparison excluded `existing` declarations and treated disabled resources as having no dependencies.
* **Code generation simplification:** across all 225 compiled examples, the feature eliminates all compiler-generated `resourceId()` / `extensionResourceId()` calls, fully-qualified `format('{0}/{1}', ...)` child names, `last(split(..., '/'))` name unqualification, and legacy `scope` / `subscriptionId` / `resourceGroup` properties. The only remaining instances are ones written explicitly by the author.
* **Dependencies:** tests confirmed that a concrete ID matching a deployed resource does not create a dependency, while a symbolic reference can carry a dependency through an `existing` parent.
* **Disabled resources:** the comparison caught two cases where looking up a disabled resource's ID lost its parent or scope. The evaluator now resolves those relationships on demand.
* **Tools that parse JSON:** any tool that reconstructs resource IDs from `type` plus a `/`-separated `name` needs updating to use the engine's resource IDs instead (this was required for Bicep's test template evaluator).

### Cases that don't need special handling
* An inlined `existing` resource (one whose name depends on runtime values) cannot be a parent or scope: Bicep already requires `parent` and `scope` to be known at deployment start (`BCP120`), and `existing` resources that depend on an inlined resource are inlined themselves.
* Resource-typed parameters and resource-typed module outputs cannot be a parent or scope: Bicep already rejects these (`BCP229`, `BCP120`).

### Remaining gap
References to inlined `existing` resources (e.g. `sa2.id` where `sa2`'s name depends on `sa.properties.x`) are still emitted as `resourceId(..., reference(...))` expressions, because the resource cannot be declared in the template. This is unrelated to `scope` and `parent`, and is unchanged by this proposal. Closing it would require "deferred" `existing` resources whose identifiers are evaluated on first use rather than at deployment start, which is out of scope for this REP.

## Unresolved questions

**Can this ship in language version `2.0`, or is a new version needed?** Existing functions keep their return shapes, so expressions such as `uniqueString(string(resourceGroup()))` are unaffected. We still need to ensure older readers and workers reject unsupported targets rather than silently deploying to the default scope.

### Resolved
- ~~Should this spec also cover a more formalized definition of "parent" (e.g. doing something similar for `@parent`)?~~ Yes — see `@parent` above.
- ~~Should scope functions return a new discriminator?~~ No — the existing `id` identifies the scope. Only `symbolicRef()` needs to be added.
- ~~Should the engine infer dependencies by matching IDs?~~ No — the selected symbol determines the dependency. Matching IDs alone do not establish ordering.
- ~~Should the deployment engine enforce targeting restrictions?~~ Yes — the existing restrictions apply to the resolved target, and Bicep's local validation continues to match them.
- ~~Should the legacy `scope` / `subscriptionId` / `resourceGroup` properties be deprecated in language versions that support `@scope`?~~ No — they continue to be accepted to avoid breaking changes (just not combined with `@scope` or `@parent` on the same resource).
- ~~Should conditional `scope` values with branches of different kinds (e.g. `cond ? resourceGroup() : subscription()`) be supported in Bicep?~~ No — keep Bicep's existing validation behavior (branches must have the same scope kind).
- ~~Should `@parent` accept values that aren't declared in the template (e.g. a resource ID of the correct type), to support resource-typed parameters?~~ Yes — `@parent` is duck-typed and accepts any object with a valid `id` whose resource type matches the expected parent type.
- ~~Should `resourceInfo()` or `symbolicRef()` be exposed as Bicep functions?~~ No — both are Template JSON functions emitted by the compiler.