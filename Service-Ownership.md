# Service Ownership

Service ownership models a subsystem whose services must start, stop, fail, and be recreated together while a stable host remains available. It is a runtime relationship, not just deployment grouping.

## Model

A service marked `<<host>>` owns one or more nested groups in the deployment. Its service spec declares `host: true`. The generated entry creates the host and gives it factories for the groups; services inside a group are created in dependency order only when the host starts that group.

The owner must not depend on services it can destroy. Group services may depend on the host or other enclosing-scope services. Sibling groups may not depend on one another.

## Runtime API

The generated host attaches `serp::ServiceGroup` instances. Product code starts/stops/restarts them asynchronously and may wait for an idle/running result where the process entry needs a startup gate.

Every start creates a new **generation**. While a group is stopped, restarting, or failed:

- calls fail with `GROUP_STOPPED:<group>:<generation>:<state>`;
- Swift maps this to `SerpRuntimeError.groupStopped`;
- Kotlin maps it to `SerpGroupStoppedException`;
- `serp.group.changed` publishes group, state, and generation.

Observers first receive current state. Native/HMI bindings rehydrate properties only when a later generation reaches `running`.

## Startup rule

A host commonly starts its group from `onInit` but replies to `Init` immediately. Blocking a platform main thread until its group starts can deadlock a platform adapter that must synchronously use that thread. Host process entries may wait after initialization; embedded native targets remain responsive and follow group-state events.

## Validation

The generator rejects malformed ownership, missing host markers, multiple owners, cycles, cross-process groups, reverse owner dependencies, sibling-group dependencies, and unsupported in-process HMI/group combinations. Treat these diagnostics as architecture errors, not generator limitations to work around.

## When to use it

Use ownership for profile-switchable stacks, reconnectable hardware/session subsystems, or any set that must be rebuilt as a coherent generation. Do not use a global singleton, constructor parameters, or ad hoc process restart logic to imitate the same lifecycle.

## Related pages

- [Services & Lifecycle](Services-and-Lifecycle)
- [Deployment Specs](Deployment-Specs)
- [Product Targets](Product-Targets)
