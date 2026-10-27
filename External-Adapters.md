# External Adapters

External/PAL adapters isolate a SERP contract from the platform implementation that satisfies it. The contract is part of the core architecture; providers live in core or target-owned source trees and declare exactly which platforms and dependencies they support.

## Deterministic provider resolution

Provider metadata lives in an adjacent `<adapter>.pal.yaml`. For every adapter active in a target deployment, resolution checks:

1. a compatible target-local provider;
2. compatible providers from declared `external.inherits` parents, in order;
3. a compatible core provider.

Missing source, unsupported platform, unavailable dependency, ambiguity, or an inheritance cycle is an error. SERP never treats desktop/Linux code as an implicit mobile fallback.

Inspect the result before building:

```bash
serpgen resolve-external -w specs/serp.sidl
```

The report includes provider/native roots, inheritance chain, shared `common/` code, bridge choice, dependencies, resources, and diagnostics.

## Source ownership

```text
src/external/<adapter>/common/       # portable shared implementation
src/external/<adapter>/<provider>/   # core provider

<target>/src/external/<adapter>/     # target-local provider
```

The generated `<adapter>_real` target compiles exactly one provider plus shared common code once. Source is linked from its owning repository; it is not copied between targets.

## Provider-specific build wiring

A target-local provider may add `serp-adapter.cmake`. It receives the generated adapter target and may add provider-only include paths, libraries, frameworks, or compile definitions. It must not compile another provider or add common sources again.

## Native bridges

A compatible portable C++ provider can run unchanged inside iOS/Android without an empty Swift/Kotlin bridge. A native bridge is generated only where the provider contract requires one. Platform-specific policy remains product-owned.

## SERP AI provenance

Adapter-port work units carry the reference provider and target as read-only provenance. Sessions may reuse compatible helpers, but cannot silently transplant product policy or edit reference sources outside their scope.

## Related pages

- [Product Targets](Product-Targets)
- [Workspace Root](Workspace-Root)
- [AI-Driven Development](AI-Driven-Development)
