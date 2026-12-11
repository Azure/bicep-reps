---
REP Number: 0015
Author: anthony-c-martin (Anthony Martin)
Start Date: 2025-01-23
Feature Status: Public
---

# Formalize handling of "scope" 

## Summary

Introduce a more well-defined concept of scope into the ARM Template language to simplify Bicep code generation, and allow us to tackle complex edge cases.

## Motivation

Bicep improved upon ARM Templates by offering a stronger concept of "scope", by validating many of the restrictions imposed by the deployment engine, and generating correct syntax in places where it was previously difficult. In the early days of Bicep, it was very difficult to evolve the underlying JSON language, and so much of this functionality had to be implemented in the compiler. This works well enough for simple cases, but breaks down when we have to do more complex analysis and transformation of values at compile time (see https://github.com/Azure/bicep/issues/1876 for example of an issue which is complex to fix). In addition, the complexity and number of edge cases becomes exponentially worse when layered with other similar features, and so this reduces our velocity for adding new features (for example, loops are in a very similar position, where bug fixes and feature work are extremely complex).

Now that we have a much more well-defined mechanism for evolving the Template language using language versions, I am proposing we revisit this, and introduce a more standardized "scope" capability, to simplify the code generation that Bicep has to do.

This also may simplify some of the work needed to implement https://github.com/Azure/bicep/issues/2246, because the handling of scope added complexity to this feature.

A non-exhaustive list of other issues this MAY allow us to address or make progress on:
* https://github.com/Azure/bicep/issues/2246
* https://github.com/Azure/bicep/issues/1876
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

The design centers on avoiding "magic" in the compiler, and instead depend on [duck typing](https://en.wikipedia.org/wiki/Duck_typing): the deployment engine resolves `@scope` and `@parent` from ordinary expressions, so Bicep can emit the user's expression rather than reconstructing resource IDs and names at compile time.

Everything below is gated behind experimental template language versions (`2.1-experimental` and `2.2-experimental`), and is only supported for templates using symbolic names. Templates using other language versions behave exactly as before.

### Scope type

We define a "scope" as having the following type signature, represented in Bicep:
```bicep
@discriminator('scopeType')
type ResourceScope = {
  scopeType: 'tenant'
} | {
  scopeType: 'managementGroup'
  managementGroupId: string
} | {
  scopeType: 'subscription'
  subscriptionId: string
} | {
  scopeType: 'resourceGroup'
  subscriptionId: string
  resourceGroup: string
} | {
  scopeType: 'extension'
  resourceId: string
}
```

The discriminator is `scopeType` rather than `type`, because `resourceGroup()` and `managementGroup()` already return a `type` property containing the ARM resource type. It is matched case-sensitively. Required properties must be non-empty strings; additional properties are permitted, so values returned by functions can be used directly.

### Changes to Template JSON

#### `@scope`
A new resource property `@scope`, which takes a value of the type above, or a language expression that evaluates to one:
```jsonc
"managedEnv": {
  "type": "Microsoft.App/managedEnvironments",
  "apiVersion": "2022-03-01",
  "@scope": "[resourceGroup('otherRg')]",
  "name": "env"
  // other properties omitted
}
```

* `@scope` cannot be combined with the legacy `scope`, `subscriptionId` or `resourceGroup` properties.
* The value is evaluated at the start of the deployment (the same constraints as a resource's `name`, so runtime functions such as `reference()` are not permitted), and is then validated strictly against the type above.
* The resource ID (and `resourceInfo()` output) is derived from the resolved scope. This also applies to `existing` resources, so an `existing` resource group declared with `@scope` can itself be used as a scope.
* For deployments (modules), an `extension` scope is invalid, and `location` is required outside of resource group scope - the same rules as the legacy properties.

#### `@parent`
A new resource property `@parent` for child resources. Its value is a reference to the parent resource (see below), or an expression that evaluates to one. A child declared with `@parent` declares only its own name segment in `name`, and its full type in `type`:
```jsonc
"subnet": {
  "type": "Microsoft.Network/virtualNetworks/subnets",
  "apiVersion": "2024-01-01",
  "@parent": "[resourceInfo('vnet')]",
  "name": "subnet"
}
```

* The value is evaluated at the start of the deployment, and must evaluate to an object whose `id` matches a resource declared in the template (compared case-insensitively). The parent's type must be the child's type minus its last segment.
* The child derives its scope from its parent, so `@parent` cannot be combined with `@scope`, `scope`, `subscriptionId` or `resourceGroup`.
* The child's resource ID is `<parent id>/<last type segment>/<name>`.
* The parent may be a disabled (`condition: false`) resource, because it may already exist. This matches Bicep's behavior today for children of conditional parents.

#### Implicit dependencies
The resource that `@parent` resolves to, and the template resource that `@scope` resolves to (a declared resource group, management group, or extended resource), are added as implicit dependencies. As in Bicep today, `existing` and disabled resources are never implicit dependencies. Because dependencies are added after resolution, a conditional parent or scope only depends on the branch that was selected, so Bicep no longer needs to emit `dependsOn` for every branch.

### Formalized definition of how to represent a symbolic reference
The output of `resourceInfo('symbolicName')` is the representation of a "reference to a resource". It already includes `id`, `name`, `type` and `apiVersion`, and with this proposal it additionally includes the scope properties described below, so it can be used directly as a value for either `@scope` or `@parent`:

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

For resources declared with `@parent`, `resourceInfo('child').name` returns the child's own name segment (matching `child.name` in Bicep), and `resourceInfo('child').id` returns the ID derived from the parent. This removes the need for Bicep to emit `last(split(..., '/'))` to unqualify names.

Copy loop elements are referenced with `resourceInfo('symbolicName[0]')` or `resourceInfo(format('symbolicName[{0}]', index))`.

### Changes to functions
With the language versions above, the following functions return values compatible with `@scope`. Properties are only added if missing, so existing properties keep their current values:

| Function | Added properties |
| - | - |
| `tenant()` | `scopeType: 'tenant'` |
| `managementGroup()` | `scopeType: 'managementGroup'`, `managementGroupId` |
| `subscription()` | `scopeType: 'subscription'` (`subscriptionId` already exists) |
| `resourceGroup()` | `scopeType: 'resourceGroup'`, `subscriptionId`, `resourceGroup` |
| `resourceInfo()` | `resourceGroup` / `managementGroup` resources: as for the functions above. All other resources: `scopeType: 'extension'`, `resourceId` |

`deployment()` does not describe a scope, so is unchanged.

### Bicep code generation
Behind an experimental feature, Bicep emits:
* `parent: x` as `"@parent": "[resourceInfo('x')]"` (or `resourceInfo(format('x[{0}]', i))` in loops), with only the child's own name segment in `name`. Nested resources are handled the same way.
* `scope: x` (a resource) as `"@scope": "[resourceInfo('x')]"`, and scope functions as written, e.g. `"@scope": "[resourceGroup('sub', 'rg')]"`.
* References to resources (`x.id`, `x.name`, ...) as `resourceInfo('x')` properties.
* No `dependsOn` for the parent or scope target.
* Conditional values, e.g. `parent: cond ? a : b` as `"@parent": "[if(parameters('cond'), resourceInfo('a'), resourceInfo('b'))]"`.

### Why does this solve the problem?

Depending on duck-typing means that we can just emit standard expressions to handle some more complex code-generation tasks.

The following example is extremely difficult to solve with today's code generation that depends on "magic compiler stuff":
```bicep
module mod 'mod.bicep' = if (!empty(otherResourceGroup)) {
  name: '${_deployment}-mod'
  scope: !empty(otherResourceGroup) ? resourceGroup(otherResourceGroup) : resourceGroup()
}
```

With this proposal it compiles to:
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

## Examples

Conditional parent:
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

Module scoped to a resource group declared in the same template (subscription scope):
```bicep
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

* **Equivalence:** every Bicep sample in the Bicep repo compiles and passes template validation with the feature enabled. For every sample that can be evaluated locally, the resource IDs, dependencies and outputs are identical with and without the feature. This comparison found two differences, both now addressed in the design above: implicit dependencies on `existing` resources, and children of disabled parents.
* **Code generation simplification:** with the feature enabled, the compiled samples contain no compiler-generated `resourceId()` / `extensionResourceId()` calls, fully-qualified `format('{0}/{1}', ...)` child names, `last(split(..., '/'))` name unqualification or legacy `scope` / `subscriptionId` / `resourceGroup` properties. The remaining instances are ones the user wrote explicitly.
* **Conditional parent and scope** (e.g. `parent: cond ? a : b`) required no deployment engine changes beyond what's described above. In Bicep, each branch is validated as if it were the value; branches of `parent` must be the same resource type, and branches of `scope` must be the same kind of scope.
* **Evaluation order:** template processing resolves and validates `@scope` and `@parent`, so tools such as Bicep's local template evaluator can process these templates even before deployment support exists.
* **Tools that parse JSON:** any tool that derives resource IDs from `type` plus a `/`-separated `name` needs updating to use the engine's resource IDs instead (this was the case for Bicep's test template evaluator).

### Cases that don't need special handling
* An inlined `existing` resource (one whose name depends on runtime values) can never be a parent or scope: Bicep already rejects these (BCP120), and `existing` resources that depend on one are inlined themselves.
* Resource-typed parameters and resource-typed module outputs can never be a parent or scope: Bicep already rejects these (BCP229, BCP120).

### Remaining gap
References to inlined `existing` resources (e.g. `sa2.id` where `sa2`'s name depends on `sa.properties.x`) are still emitted as `resourceId(..., reference(...))` expressions, because the resource can't be declared in the template. This is unrelated to `scope` and `parent`, and is unchanged by this proposal. Closing it would require "deferred" `existing` resources whose identifiers are evaluated on first use rather than at the start of the deployment, which is out of scope for this REP.

## Unresolved questions

- Should Bicep's rules for which `scopeType` is valid for which resource type be enforced by the deployment engine?
- Should the legacy `scope` / `subscriptionId` / `resourceGroup` properties be deprecated in language versions that support `@scope`?
- Should conditional `scope` values with branches of different kinds (e.g. `cond ? resourceGroup() : subscription()`) be supported in Bicep? The deployment engine supports them, but Bicep's validation would need to consider every possible kind (e.g. modules require `location` if any branch is outside of a resource group).
- Should `@parent` accept values that aren't declared in the template (e.g. a resource ID of the correct type), to support resource-typed parameters?

### Resolved
- ~~Should this spec also cover a more formalized definition of "parent" (e.g. doing something similar for `@parent`)?~~ Yes - see `@parent` above.
- ~~Should this be gated behind a new template language version?~~ Yes - it is gated behind the experimental language versions until deployment support is complete.