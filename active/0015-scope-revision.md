---
REP Number: 0015
Author: anthony-c-martin (Anthony Martin)
Start Date: 2025-01-23
Feature Status: Public
---

# Formalize handling of "scope"

## Summary

Introduce structured `@scope` and `@parent` resource properties, together with duck-typed scope values and `resourceInfo()` resource references, into the ARM Template language. This simplifies Bicep code generation and enables previously difficult scenarios such as conditional scopes and parents.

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

Instead of statically analyzing scope and parent expressions in the Bicep compiler and rewriting them into `resourceId()`, `format()`, and legacy scope properties, the deployment engine accepts ordinary expressions that evaluate to objects with an expected shape ([duck typing](https://en.wikipedia.org/wiki/Duck_typing)).

In the prototype, everything below is gated behind the experimental template language versions (`2.1-experimental` and `2.2-experimental`), and requires symbolic names. For GA, this will ship in template language version `2.0` (which already requires symbolic names). Legacy `scope`, `subscriptionId`, and `resourceGroup` properties continue to be accepted for backward compatibility.

### Scope type

A scope value has the following shape, represented in Bicep:
```bicep
@discriminator('scopeType')
type ResourceScope = {
  scopeType: 'tenant'
} | {
  scopeType: 'managementGroup'
  managementGroupId: string // short management group name (not full ARM ID)
} | {
  scopeType: 'subscription'
  subscriptionId: string // subscription GUID
} | {
  scopeType: 'resourceGroup'
  subscriptionId: string // subscription GUID
  resourceGroup: string // resource group name (not full ARM ID)
} | {
  scopeType: 'extension'
  resourceId: string // full ARM resource ID
}
```

* The discriminator is `scopeType` rather than `type`, because `resourceGroup()` and `managementGroup()` already return a `type` property containing the ARM resource type.
* Property names follow standard ARM case-insensitivity, while the `scopeType` value (`'tenant'`, `'managementGroup'`, `'subscription'`, `'resourceGroup'`, `'extension'`) is matched case-sensitively.
* Required properties must be non-empty strings. Additional properties are permitted so values returned by functions can be passed directly.

### Resource references (`resourceInfo()`)

`resourceInfo('symbolicName')` is a Template JSON function (not exposed as a Bicep language function) that serves as the canonical representation of a resource reference. It already includes `id`, `name`, `type`, and `apiVersion`. With this proposal it also includes the scope properties for that resource (see below), so `resourceInfo()` can be passed directly to either `@scope` or `@parent`:

```bicep
resource roleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  scope: storageAccount
  name: 'ra'
}
```
```jsonc
"roleAssignment": {
  "type": "Microsoft.Authorization/roleAssignments",
  "apiVersion": "2022-04-01",
  "@scope": "[resourceInfo('storageAccount')]",
  "name": "ra"
}
```

* For resources declared with `@parent`, `resourceInfo('child').name` returns the child's own name segment (matching `child.name` in Bicep), and `resourceInfo('child').id` returns the full ID derived from the parent. This removes the need for Bicep to emit `last(split(..., '/'))` to unqualify names.
* Copy loop elements are referenced with `resourceInfo('symbolicName[0]')` or `resourceInfo(format('symbolicName[{0}]', index))`.

### Scope functions

In the new language versions, all overloads of the following functions return values compatible with `ResourceScope` (including parameterized overloads such as `subscription(subId)`, `resourceGroup(rgName)`, `resourceGroup(subId, rgName)`, and `managementGroup(mgName)`). Properties are only added if missing, so existing properties keep their current values:

| Function | Added properties |
| - | - |
| `tenant()` | `scopeType: 'tenant'` |
| `managementGroup(...)` | `scopeType: 'managementGroup'`, `managementGroupId` |
| `subscription(...)` | `scopeType: 'subscription'` (`subscriptionId` already exists) |
| `resourceGroup(...)` | `scopeType: 'resourceGroup'`, `subscriptionId`, `resourceGroup` |
| `resourceInfo(...)` | `Microsoft.Resources/resourceGroups` and `Microsoft.Management/managementGroups`: as for `resourceGroup()` / `managementGroup()` above. All other resources: `scopeType: 'extension'`, `resourceId` |

`deployment()` does not describe a scope, so it is unchanged.

### Changes to Template JSON

#### `@scope`
A new resource property `@scope` taking a `ResourceScope` object or a language expression that evaluates to one:
```jsonc
"managedEnv": {
  "type": "Microsoft.App/managedEnvironments",
  "apiVersion": "2022-03-01",
  "@scope": "[resourceGroup('otherRg')]",
  "name": "env"
  // other properties omitted
}
```

* Omitting `@scope` (and `@parent`) keeps the current deployment's target scope.
* `@scope` cannot be combined with `@parent` or the legacy `scope`, `subscriptionId`, or `resourceGroup` properties. Legacy scope properties remain supported on resources that do not use `@scope` or `@parent`.
* The deployment engine enforces the same scope-targeting restrictions as today (matching Bicep's local validation).
* The value is evaluated at the start of the deployment (the same constraints as a resource's `name`, so runtime functions such as `reference()` are not permitted) and validated strictly against `ResourceScope`. Disabled resources (`condition: false`) skip `@scope` evaluation unless referenced via `resourceInfo()`.
* The resource ID (and `resourceInfo()` output) is derived from the resolved scope:
  * `tenant`: `/providers/<type>/<name>`
  * `managementGroup`: `/providers/Microsoft.Management/managementGroups/<managementGroupId>/providers/<type>/<name>`
  * `subscription`: `/subscriptions/<subscriptionId>/providers/<type>/<name>`
  * `resourceGroup`: `/subscriptions/<subscriptionId>/resourceGroups/<resourceGroup>/providers/<type>/<name>`
  * `extension`: `<resourceId>/providers/<type>/<name>`
* This applies to `existing` resources as well, so an `existing` resource group declared with `@scope` can itself be used as a scope.
* For deployments (modules), `scopeType: 'extension'` is invalid, and `location` is required for any scope other than `resourceGroup` — matching the legacy rules.

#### `@parent`
A new resource property `@parent` for child resources. Its value is a resource reference (typically `resourceInfo(...)`) or an expression that evaluates to one. A child declared with `@parent` specifies only its own single-segment name in `name`, and its full resource type in `type`:
```jsonc
"subnet": {
  "type": "Microsoft.Network/virtualNetworks/subnets",
  "apiVersion": "2024-01-01",
  "@parent": "[resourceInfo('vnet')]",
  "name": "subnet"
}
```

* The value is evaluated at the start of the deployment (same constraints as `@scope`). It must evaluate to an object with a string `id` property whose ARM resource type equals the child's `type` minus its last segment.
* Because `@parent` is duck-typed, the parent does not need to be declared in the same template — any valid object with a matching `id` (such as a resource-typed parameter) is accepted. When `id` matches a resource declared in the template (compared case-insensitively), that template resource is used for implicit dependency inference.
* The child's `name` must be a single path segment (no `/`). Its resource ID is `<parent id>/<last type segment>/<name>`.
* `@parent` chains compose across multiple levels (`grandparent` -> `parent` -> `child`); cycles are rejected.
* The child derives its scope from its parent, so `@parent` cannot be combined with `@scope`, `scope`, `subscriptionId`, or `resourceGroup`.
* When `@parent` resolves to a template resource, that parent may be disabled (`condition: false`), because it may already exist. This matches Bicep's behavior today for children of conditional parents.
* If both a deployed resource and an `existing` resource in the template share the same ID, the deployed (non-disabled, non-`existing`) resource is preferred.

#### Implicit dependencies
When a resource is active (`condition` is true), the deployment engine automatically adds an implicit dependency on:
* the template resource that `@parent` resolves to, and
* any template resource whose represented scope matches the resolved `@scope` (by scope identity, case-insensitively — whether `@scope` was written using `resourceInfo()` or a scope function such as `resourceGroup(...)`).

As in Bicep today, `existing` and disabled (`condition: false`) resources are never added as implicit dependencies. Because dependencies are added after expression evaluation, a conditional `@parent` or `@scope` only depends on the branch that was actually selected, so Bicep no longer needs to emit `dependsOn` for every branch.

### Bicep code generation
Behind an experimental feature (which enables symbolic names), Bicep emits:
* `parent: x` as `"@parent": "[resourceInfo('x')]"` (or `resourceInfo(format('x[{0}]', i))` in loops), with only the child's own name segment in `name`. Nested resources are handled the same way.
* `scope: x` (a resource) as `"@scope": "[resourceInfo('x')]"`, and scope functions as written, e.g. `"@scope": "[resourceGroup('sub', 'rg')]"`.
* References to resources (`x.id`, `x.name`, ...) as `resourceInfo('x')` properties.
* No `dependsOn` for the parent or scope target.
* Conditional and looped values, e.g. `parent: cond ? a : b` as `"@parent": "[if(parameters('cond'), resourceInfo('a'), resourceInfo('b'))]"`, as long as the values can be resolved at deployment start. Conditional `scope` branches keep Bicep's existing same-scope-kind validation.

### External tooling & schema impact
Because `@scope` and `@parent` replace legacy scope properties and allow child resources to use a single-segment `name`, downstream tools that inspect Template JSON directly (such as ARM TTK, PSRule, deployment template JSON schemas, the Azure Portal template viewer, Az CLI/PowerShell helpers, and Bicep's own local template evaluator) will need updates if they reconstruct resource IDs from `type` + `/`-separated `name` segments or read legacy `scope`/`subscriptionId`/`resourceGroup` properties directly.

## Examples

### Conditional module scope

This pattern is difficult to compile with legacy scope properties because the compiler has to split or rewrite the scope expression into separate `subscriptionId`/`resourceGroup` properties:
```bicep
module mod 'mod.bicep' = if (!empty(otherResourceGroup)) {
  name: '${_deployment}-mod'
  scope: !empty(otherResourceGroup) ? resourceGroup(otherResourceGroup) : resourceGroup()
}
```

With `@scope`, it compiles directly to a standard `if()` expression:
```jsonc
"mod": {
  "condition": "[not(empty(parameters('otherResourceGroup')))]",
  "type": "Microsoft.Resources/deployments",
  "apiVersion": "2025-04-01",
  "@scope": "[if(not(empty(parameters('otherResourceGroup'))), resourceGroup(parameters('otherResourceGroup')), resourceGroup())]",
  "name": "[format('{0}-mod', variables('_deployment'))]"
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
  "@parent": "[if(parameters('useA'), resourceInfo('vnetA'), resourceInfo('vnetB'))]",
  "name": "subnet"
}
// outputs.subnetId: "[resourceInfo('subnet').id]"
```

### Module scoped to a resource group declared in the same template

```bicep
targetScope = 'subscription'

resource rg 'Microsoft.Resources/resourceGroups@2024-03-01' = { name: 'rg', location: 'eastus' }

module mod 'rg.bicep' = {
  name: 'mod'
  scope: rg
}
```
```jsonc
"mod": {
  "type": "Microsoft.Resources/deployments",
  "apiVersion": "2025-04-01",
  "@scope": "[resourceInfo('rg')]",
  "name": "mod"
  // no dependsOn needed - "rg" is an implicit dependency
}
```

## Prototype learnings

A prototype has been built in both the deployment engine and the Bicep compiler (behind an experimental feature).

* **Equivalence:** all 225 user-submitted Bicep examples in the Bicep repo compile and pass template validation with the feature enabled. For all 145 examples that can be evaluated locally, the resulting resource IDs, dependencies, and outputs are identical with and without the feature. This comparison uncovered two subtle behaviors now reflected in the design above: `existing` targets must not become implicit dependencies, and children of disabled parents must be allowed.
* **Code generation simplification:** across all 225 compiled examples, the feature eliminates all compiler-generated `resourceId()` / `extensionResourceId()` calls, fully-qualified `format('{0}/{1}', ...)` child names, `last(split(..., '/'))` name unqualification, and legacy `scope` / `subscriptionId` / `resourceGroup` properties. The only remaining instances are ones written explicitly by the author.
* **Conditional parent and scope:** supporting `parent: cond ? a : b` and `scope: cond ? a : b` required no deployment engine changes beyond what is described above. In Bicep, each branch is validated as if it were the value; branches of `parent` must have the same resource type, and branches of `scope` must have the same `scopeType`.
* **Evaluation order:** template processing resolves and validates `@scope` and `@parent`, so tools such as Bicep's local template evaluator can evaluate these templates even before deployment execution support is complete.
* **Tools that parse JSON:** any tool that reconstructs resource IDs from `type` plus a `/`-separated `name` needs updating to use the engine's resource IDs instead (this was required for Bicep's test template evaluator).

### Cases that don't need special handling
* An inlined `existing` resource (one whose name depends on runtime values) cannot be a parent or scope: Bicep already requires `parent` and `scope` to be known at deployment start (`BCP120`), and `existing` resources that depend on an inlined resource are inlined themselves.
* Resource-typed parameters and resource-typed module outputs cannot be a parent or scope: Bicep already rejects these (`BCP229`, `BCP120`).

### Remaining gap
References to inlined `existing` resources (e.g. `sa2.id` where `sa2`'s name depends on `sa.properties.x`) are still emitted as `resourceId(..., reference(...))` expressions, because the resource cannot be declared in the template. This is unrelated to `scope` and `parent`, and is unchanged by this proposal. Closing it would require "deferred" `existing` resources whose identifiers are evaluated on first use rather than at deployment start, which is out of scope for this REP.

## Unresolved questions

None currently open.

### Resolved
- ~~Should this spec also cover a more formalized definition of "parent" (e.g. doing something similar for `@parent`)?~~ Yes — see `@parent` above.
- ~~Should this be gated behind a new template language version?~~ Ships in template language version `2.0` (which already requires symbolic names); gated behind experimental language versions in the prototype.
- ~~Should Bicep's rules for which `scopeType` is valid for which resource type be enforced by the deployment engine?~~ Yes — the deployment engine implements the exact same scope-targeting restrictions as today, and Bicep's local validation continues to match it.
- ~~Should the legacy `scope` / `subscriptionId` / `resourceGroup` properties be deprecated in language versions that support `@scope`?~~ No — they continue to be accepted to avoid breaking changes (just not combined with `@scope` or `@parent` on the same resource).
- ~~Should conditional `scope` values with branches of different kinds (e.g. `cond ? resourceGroup() : subscription()`) be supported in Bicep?~~ No — keep Bicep's existing validation behavior (branches must have the same scope kind).
- ~~Should `@parent` accept values that aren't declared in the template (e.g. a resource ID of the correct type), to support resource-typed parameters?~~ Yes — `@parent` is duck-typed and accepts any object with a valid `id` whose resource type matches the expected parent type.
- ~~Should `resourceInfo()` be exposed as a Bicep function?~~ No — it remains a Template JSON function emitted by the compiler.