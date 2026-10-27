# Services and Lifecycle

A SERP service is a bounded implementation object with its own event loop, typed dependencies, and asynchronous lifecycle. Generated entries create services in dependency order; product code implements only the service hooks and behavior.

## Event-loop ownership

Service-owned state is accessed on the service's event loop. Generated method handlers, property/notification delivery, promise continuations, and timers dispatch through the appropriate loop. Do not block a service loop with `getValue()` or long synchronous I/O; blocking waits belong in external test/console/process orchestration code.

`App::adoptCurrentThreadAsEventLoop` supports runtimes whose UI/platform loop must stay on the caller thread.

## Lifecycle hooks

Current generated services override asynchronous hooks:

```cpp
void MyService::onInit(const std::function<void(serp::Service::Status)> reply)
{
    // acquire resources and subscribe to dependencies
    reply(serp::Service::Status::SUCCESSFUL);
}

void MyService::onDeinit(const std::function<void(serp::Service::Status)> reply)
{
    // stop timers and release resources
    reply(serp::Service::Status::SUCCESSFUL);
}
```

Always call the reply exactly once, including after successful cleanup. Generated base defaults log and reply successfully, so a service only overrides the hooks it needs.

## Generated composition

The deployment entry constructs each concrete `src/services/<group>/<Service>/<Service>` class with the generated typed dependencies, initializes it, and wires transports/runtime exposure. Do not manually register services or edit generated `main.cpp` files.

## Dependencies

`uses:` in the service spec becomes constructor-injected typed interface references. Dependencies determine creation order but do not permit a service to synchronously wait on another service's event loop.

## Restartable groups

Ordinary process lifetime initializes/deinitializes all top-level services. For a subsystem that must be recreated while its host stays alive, use [Service Ownership](Service-Ownership). A host owns `ServiceGroup` factories and each start creates a new observable generation.

## Related pages

- [Service Specs](Service-Specs)
- [Methods](Methods)
- [Properties](Properties)
- [Promises & Async](Promises-and-Async)
- [Service Ownership](Service-Ownership)
