---
REP Number: "Unassigned"
Author: guimatheus92
Start Date: 2026-12-14
Feature Status: "Proposed; not shipped"
---

# Resource and module execution timeout

## Summary

Introduce an opt-in `@timeout(duration)` decorator for deployed Azure resources and ARM-backed Bicep modules. It lets an author request an earlier execution deadline, enforced by Azure Resource Manager (ARM), rather than merely stop waiting in a deployment client.

An expired target fails with a timeout-specific error. Independent resources continue, and normal deployment failure aggregation still applies. Cancellation is best effort, not rollback or a guarantee that a resource provider stops work.

This REP proposes a Bicep and ARM contract for review. The feature is not available in Azure. The existing [compiler prototype](https://github.com/Azure/bicep/pull/20708) is a draft implementation, not evidence of an approved design or deployed backend support.

## Terms and definitions

- **Target**: one deployed Azure resource or one ARM-backed module instance.
- **Budget**: the positive duration supplied to `@timeout`.
- **Deadline**: the absolute time after which ARM must not continue the target's deployment work or accept a new success result.
- **Execution**: the target's orchestration after its dependencies are satisfied, including its requests, polling, retries, retry delays, and readiness checks.
- **Enclosing deadline**: a deadline inherited from a decorated module containing the target.
- **Resource provider**: the Azure service responsible for the requested resource operation. Its work can continue after ARM stops orchestrating that operation.

## Motivation

A deployment author may be willing to wait 30 minutes for a resource even when the underlying operation permits a longer wait. A provider can legitimately continue reporting a nonterminal status while this deployment is no longer useful to the author.

For example:

1. A deployment starts a database module and an independent storage resource.
2. The storage resource succeeds, but a database operation continues reporting an in-progress state.
3. The author wants the database module to fail after its declared budget, without canceling the independent storage operation or depending on a particular deployment client.

The public [asynchronous-operation contract](https://learn.microsoft.com/azure/azure-resource-manager/management/async-operations) distinguishes an accepted request from a completed operation. A timeout must therefore cover the execution lifecycle, not just the initial HTTP request.

[Azure/bicep#14813](https://github.com/Azure/bicep/issues/14813) contains related timeout feedback and a [historical backend-support response](https://github.com/Azure/bicep/issues/14813#issuecomment-2289793133). That discussion also concerns application-deployment status tracking; this REP does not propose changing `azd` application deployment or treat the historical response as a current ARM roadmap commitment.

## Detailed design

### Client side changes

The proposed signature is `@timeout(duration: string)`. The argument is required and must resolve to a positive ISO 8601 duration, such as `PT30M` or `PT1H30M`.

| Area | Proposed change |
| --- | --- |
| Authoring | Allow the decorator on deployed Azure resource declarations and ARM-backed module declarations, including looped declarations. |
| Arguments | Accept string literals and deployment-time expressions, including parameters. Reject expressions that require the target's execution or resource outputs. |
| Validation | Diagnose malformed, zero, negative, or unrepresentable literal durations at compile time. ARM also validates every resolved value before affected provisioning begins. |
| Unsupported targets | Reject existing resources, non-Azure extension resources, local deployments, and other declaration kinds. |
| Emission | Emit a deployment-engine directive on the resource envelope, or the generated nested-deployment envelope for a module. |
| Editor and documentation | Provide feature-aware completion, diagnostics, examples, experimental configuration, and explicit cancellation limitations. |

Use the existing decorator syntax and deployment-time-constant validation rather than introduce new syntax. The prototype configuration is:

```json
{
  "experimentalFeaturesEnabled": {
    "timeout": true
  }
}
```

Following [REP 0013](../final/0013-decorator-transformations.md), the proposed template representation preserves the argument list:

```json
{
  "@options": {
    "timeout": ["[parameters('executionTimeout')]"]
  }
}
```

For a literal, the corresponding value is `"timeout": ["PT30M"]`. This is deployment-engine metadata, not a property added to an individual provider's resource schema or request body.

Module support requires carrying the directive through module intermediate representation, traversal, rewriting, and nested-deployment emission. It must not be silently omitted or applied only to resources inside the module.

### Server side changes (if applicable)

ARM must recognize, evaluate, validate, and enforce the directive. Compiler emission alone does not implement this feature.

#### Execution contract

| Case | Proposed behavior |
| --- | --- |
| No decorator and no enclosing deadline | Preserve current behavior and existing limits. |
| Dependency waiting | Do not spend the target's own budget before execution starts. An already-running enclosing module's budget continues to run. |
| Start | Establish the target's deadline after dependencies are satisfied and before its first execution action. |
| Scope of budget | Include provider requests, asynchronous polling, retries, backoff, readiness checks, and subsequent orchestration waits. |
| Retry or worker restart | Keep the original deadline. Do not start a fresh budget. |
| Existing limits | Use the earliest applicable deadline. The decorator cannot extend an ARM or provider limit. |
| Resource or module loop | Give each instance its own budget when it starts. Waiting for its batch slot does not spend that instance's own budget. |
| Enclosing module | Apply the module's deadline to all work in its subtree, including descendants without their own decorator. A child's longer budget cannot extend the enclosing deadline. |
| Conditional declaration not executed | Do not start a target execution or a timeout for that declaration. |
| Success before deadline | Preserve normal success. |
| Deadline reached | Persist a timeout failure, stop further target work, and reject subsequent success results. |
| Dependent and independent work | Preserve ordinary dependency-failure propagation. Do not cancel independent siblings. |
| Parent deployment | Aggregate the failed target through normal deployment semantics. Independent work may keep the parent running beyond the expired target's deadline before it finally reports `Failed`. |

For example, a resource with a 30-minute budget that waits 10 minutes for dependencies gets its own deadline 40 minutes after deployment start. If its enclosing module instead has a deadline at minute 20, the resource cannot run past minute 20.

A module around a collection provides an enclosing budget; decorating each element separately does not create one shared collection budget.

#### Enforcement and completion races

The runtime must persist deadlines with execution identity so retries, worker restarts, duplicate callbacks, and concurrent workers cannot renew a budget. A shorter applicable ceiling may shorten the effective deadline; it must never move later.

Expiry must be observable while a provider request or poll is pending, rather than only when that request returns. Check the deadline again before dispatching queued or retried work and before committing completion. Expired module descendants must not be launched later.

The timeout failure must remain the causal outcome if a late provider response reports success or a cancellation attempt produces another status. Error reporting should identify the timed-out target and requested budget, without mislabeling a provider-originated failure as a decorator timeout.

This is not a hard real-time guarantee during service unavailability. Recovery must honor the original deadline and must not resume expired work as if a new budget had been granted.

#### Cancellation and partial state

Attempt cancellation only where the runtime can safely identify the expired execution and the downstream operation supports it. A request to cancel a deployment by name alone must not affect a later deployment that reused that name. If execution identity cannot be established, omit the unsafe cancellation rather than risk canceling different work.

Timeout does not delete resources, undo completed work, or guarantee that provider-side activity stops. The [deployment cancellation API](https://learn.microsoft.com/rest/api/resources/deployments/cancel?view=rest-resources-2025-04-01) already documents partial deployment state and a `Canceled` outcome. Calling it alone would not satisfy this REP's target-local `Failed` contract.

Existing explicit user-cancellation behavior remains unchanged; the decorator is not a reason to reinterpret an earlier cancellation as a timeout.

### Microsoft.Resources/deployments API changes (if applicable)

Propose no new deployment request property such as `properties.timeout`. A module's directive belongs on its synthesized `Microsoft.Resources/deployments` resource envelope, using the same directive mechanism as other decorated resources.

ARM must validate supported targets and resolved arguments, preserve the enclosing deadline across nested deployment boundaries, and expose an actionable timeout error through deployment operations.

Backend capability admission is required: an unsupported deployment path must reject the feature before affected resource writes, not silently ignore the directive. The exact error code, capability/version signaling, and any required public API or schema updates need ARM-owner agreement before acceptance.

### Examples

The examples below show proposed syntax and assume the experimental feature is enabled. They do not describe currently available Azure functionality.

#### A resource with a literal budget

```bicep
@timeout('PT30M')
resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
}
```

#### An environment-specific module budget

```bicep
param executionTimeout string = 'PT30M'

@timeout(executionTimeout)
module database './database.bicep' = {
  name: 'database'
}
```

The referenced module is assumed to have no required parameters. This budget covers the nested deployment's execution, not just its initial submission.

#### Separate budgets for a module collection

```bicep
param names array = [
  'east'
  'west'
]

@batchSize(1)
@timeout('PT30M')
module databases './database.bicep' = [for name in names: {
  name: 'database-${name}'
}]
```

Each instance gets 30 minutes from its own execution start. To bound the entire collection with one budget, place the collection in a module and decorate the module invocation.

## Tradeoffs

- **Failure is not cessation of provider work.** Resources may still change after a timeout. Documentation and errors must make partial state and best-effort cancellation explicit.
- **Local deadlines are not a deployment-wide stopwatch.** Excluding dependency waiting and allowing independent siblings to continue improves isolation, but a failed target does not bound the parent's total elapsed time.
- **Persistent cross-module coordination adds complexity.** Durable deadlines, execution identity, and conditional completion are necessary to prevent renewed budgets and late success overwrites.
- **Backend dependency limits availability.** Bicep authoring can precede service support, but usable preview requires explicit admission and enforcement on every participating deployment path.
- **No intended breaking change for existing deployments.** Adoption is opt-in. An undecorated descendant of a decorated module is intentionally constrained by that enclosing module.

## Alternatives

| Alternative | Why it does not provide this contract |
| --- | --- |
| Client, pipeline, or rollout timeout | Can stop waiting or cancel a broader operation, but is not a portable target-level server-side failure policy shared by all clients. |
| Provider-specific timeout property | Useful where offered, but semantics and availability vary. It cannot provide one generic resource/module orchestration budget. |
| A readiness-only decorator such as `@waitUntil` | Bounds checking a predicate, not necessarily a pending provisioning request. It can coexist with a total execution budget. |
| Independent timeout per retry or phase | Can repeatedly renew the wait and exceed the author's intended total budget. |
| A single deployment-wide timeout | A separate useful policy, but loses target-level control and isolation of independent siblings. |
| Add a property to every provider schema | Makes an orchestration policy provider-specific and requires unrelated API changes. Deployment-engine directives are the existing language-level precedent. |

## Rollout plan

Keep the Bicep feature experimental and disabled by default, with a separate default-off ARM capability gate. Merging this REP or the compiler prototype does not make the feature available in Azure.

| Step | Exit condition |
| --- | --- |
| 1. Design alignment | Bicep and ARM owners agree on the execution contract, including the pre-acceptance questions below. Assign the REP number only after approval and before merge, following the repository process. |
| 2. Coordinated implementation | Compiler emission, module support, runtime validation, durable enforcement, and error reporting implement the agreed contract behind their gates. |
| 3. Local validation | Compiler and engine tests cover the matrix below, and emitted Bicep JSON is consumed unchanged in a native runtime test. |
| 4. Service integration | Verify actual nested routing, durable stores, outstanding requests, restart recovery, execution-identity fencing, and mixed-version deployments in an approved test environment. |
| 5. Restricted preview | Enable only deployment paths whose participating components enforce the contract; unsupported paths reject before affected writes. Publish support boundaries and partial-state guidance. |
| 6. Stabilization | Resolve remaining questions, validate preview feedback, document the public support matrix, and remove gates only through the normal owner-approved release process. |

Required validation includes:

| Surface | Scenarios |
| --- | --- |
| Compiler and editor | Feature gates, literal/parameter emission, invalid arguments, deployment-time expression restrictions, unsupported targets, module/loop emission, and completion. |
| Budget lifecycle | Early success, pending request/poll expiry, retry/backoff/readiness accounting, restored execution after restart, and competing callbacks/workers. |
| Composition | Earlier enclosing/platform deadlines, module descendants, independent siblings, dependency failure, and sequential/parallel loop instances. |
| Races and compatibility | Late success/cancellation responses, explicit user cancellation, reused deployment names, unsupported hosts, and unchanged undecorated behavior. |
| End to end | Actual compiler output through runtime enforcement, followed by real-host integration before preview; a compile-only test is insufficient. |

The [draft compiler prototype](https://github.com/Azure/bicep/pull/20708) provides an implementation reference and reports local validation. Its existence does not settle this REP's open questions or replace service-integration and release evidence.

## Unresolved questions

Before accepting the REP:

- Do Bicep and ARM owners agree to support resources and ARM-backed modules together, including enclosing subtree deadlines, or require a different initial support boundary?
- What exact duration grammar, precision, minimum, maximum, and overflow rules are supported? Resolve calendar-based duration components explicitly rather than let parsers disagree.
- What are the stable timeout and unsupported-capability errors, and what target/budget information can deployment operations expose consistently?
- How is capability/version admission represented so every supported scope and nested deployment path rejects unsupported execution before affected writes?
- Is the proposed `@options.timeout` representation sufficient for the agreed template/API versions and deployment scopes?

Before stabilization:

- Which provider cancellation paths can safely identify a particular execution, and which remain unsupported best-effort paths?
- What support matrix and observable enforcement-delay expectations can the service commit to during throttling, failover, and recovery?
- Does preview feedback justify an additional deployment-wide policy? Such a policy would need its own contract rather than change the meaning of this decorator.

## Out of scope

- Diagnosing or repairing an individual provider's stalled operation, manifest configuration, authentication failure, or gateway error.
- Changing `azd` application-deployment status tracking, deployment pipelines, or client polling behavior.
- Extending existing provider/platform limits, suppressing failures, or automatically starting a new deployment.
- Rollback, deleting partially deployed resources, guaranteeing provider work stops, or making non-idempotent provider operations safe to retry.
- Timeouts for existing-resource references, non-Azure extension resources, local deployments, or implicit deletion operations.
