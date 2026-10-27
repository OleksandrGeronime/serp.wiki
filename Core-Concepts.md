# Core Concepts

SERP separates decisions from mechanics. Specs describe the system; the framework owns reusable runtime behavior; the generator owns deterministic glue; product repositories own business behavior and platform-specific extensions.

## One source of architectural truth

`specs/serp.sidl` composes the workspace:

- interface contracts and shared types;
- service implementations and their `uses` dependencies;
- deployment topology and transport selection;
- HMI components and renderer templates;
- native product targets and their external paths.

Related `.sidl`, `.suml`, HMI, target, and PAL files refine those declarations. `serpgen validate` builds one IR and rejects inconsistent names, dependencies, transports, ownership, layouts, and providers before code generation.

## Ownership boundaries

| Location | Owner | Rule |
|---|---|---|
| `specs/**` | architecture/product | Source of truth; change structure here. |
| `<gen_dir>/**` | generator | Disposable core/deployment/HMI output. Never hand-edit. |
| `<target>/build/gen/**` | target generator | Disposable Swift/Kotlin/JNI/C ABI/project output. |
| `src/**` | product implementation | Hand-written services, adapters, HMI extensions, and native hooks. |
| `tests/**` | product + generated test scaffolding | Product evidence is preserved; bounded generated suites use dedicated subtrees. |
| `scripts/**` | generator operation boundary | In generated product targets these are replaced deliberately. |

For current flat SerpIDL workspaces, a concrete service is `src/services/<group>/<Service>/<Service>.hpp/.cpp` and directly derives the generated `<Service>Base`. There is no generated default-concrete or `Impl` tier.

## Service and event model

Every service owns an event loop. Calls cross loop or process boundaries through the same typed contract. A service exposes methods, properties, notifications, client/server streams, lifecycle hooks, timers, watchdogs, promises, and commands.

Service implementation code does not know whether its peer is in the same process, on DBus, on a POSIX socket, or over gRPC. Deployment specs choose that topology.

## Deployments versus product targets

A **deployment** groups services into processes and chooses connections/transports. A **product target** projects one deployment into an external platform application such as iOS, Android, or AAOS.

```text
services + deployment ──► host process binaries
          │
          └─────────────► iOS / Android / AAOS product target
                           (native bridge, UI, scripts, platform project)
```

Toolchains answer “how is C++ compiled?” Product targets answer “what external application consumes this deployment?” They are separate concepts.

## External adapters

An adapter contract separates a portable interface from platform-owned providers. Resolution is explicit through adjacent `.pal.yaml` metadata and target inheritance; SERP never guesses that a desktop implementation is valid on mobile. See [External Adapters](External-Adapters).

## HMI as a semantic contract

HMI 4 composes screens, presentations, profiles, navigation, actions, and state into one backend-neutral model. LVGL, SwiftUI, Compose, and console renderers consume the same semantics and layout engine. Target overlays adapt a core HMI without forking its source contract.

## Restartable service groups

A `<<host>>` service may own groups of services and recreate them as one generation. Callers see explicit `GROUP_STOPPED` errors while a group is unavailable and observe `serp.group.changed` transitions. This models switchable/recoverable subsystems without process-global singletons or product-specific restart glue.

## Runtime observability

Debug builds can expose generated methods through runtime adapters and the target debug bridge. The VS Code Inspector and AI tools use the same API to list and invoke methods and observe results. Release product builds gate the debug bridge behind `NDEBUG`.

## Durable AI work

SERP AI does not treat completion as a chat outcome. Approved design/state entries materialize explicit work units. A task executes numbered agent and system steps, stores evidence, checkpoints progress, and reaches `validated` only after deterministic validation. Sessions remain bounded by the same ownership map used by the generator.

## See also

- [Generated Code Layout](Generated-Code-Layout)
- [Product Targets](Product-Targets)
- [HMI](HMI)
- [Service Ownership](Service-Ownership)
- [AI-Driven Development](AI-Driven-Development)
