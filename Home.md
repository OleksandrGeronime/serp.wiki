# SERP Framework

**Service · Event · Runtime · Platform**

SERP is a spec-first platform for building distributed C++ systems and native products with bounded AI assistance. Architecture lives in SerpIDL; `serpgen` turns it into typed C++ contracts, process wiring, transport adapters, tests, HMIs, and iOS/Android/AAOS projects; product code stays in explicit owner-controlled directories.

The same model drives the runtime and the tools:

| Layer | Responsibility |
|---|---|
| **Specs** | Interfaces, services, deployments, HMI, product targets, external adapters, and executable scenarios. |
| **Generator** | Deterministic infrastructure under the configured generated directory plus target-local `build/gen/`. |
| **Product code** | Business behavior under `src/` and product tests under `tests/`; regeneration preserves both. |
| **Runtime** | Typed methods, properties, notifications, streams, lifecycle, transports, logging, and live debug APIs. |
| **SERP AI** | Scoped sessions and durable work-unit runs with numbered steps, validation evidence, recovery, and provenance. |

## The development loop

```text
requirements and approved design
              │
              ▼
       specs/serp.sidl
              │
       validate + generate
              │
      ┌───────┴─────────┐
      ▼                 ▼
<gen_dir>/          native targets/
services/           build/gen/
deployments/        Swift/Kotlin/JNI/C ABI
hmi/                SwiftUI/Compose + scripts
      │                 │
      └───────┬─────────┘
              ▼
       src/ + tests/
      (product-owned)
              │
       build + validate
              │
      runtime/debug/logs
```

`<gen_dir>` is configured by `paths.gen` and is commonly `build/gen`. Native product targets always use their own gitignored `build/gen/`. Generated files are disposable; `src/`, `tests/`, and specs are authoritative.

## What 0.12 adds

- Generated iOS, Android, and AAOS product targets with target-scoped build/run/device tooling.
- Shared HMI 4 semantic model rendered by LVGL, SwiftUI, Compose, or console, with responsive layouts and target overlays.
- Deterministic External/PAL provider resolution and target inheritance.
- Host-owned restartable service groups with typed generation/state events.
- One logging system from C++ through Swift and Kotlin, including rotating files and runtime level/size control.
- Durable SERP AI task instances: explicit work units, immutable step timelines, checkpointing, recovery, focused and final validation.
- Stable build identity and content-aware generation for fast incremental native builds.

## Start here

| Goal | Page |
|---|---|
| Install and build a first workspace | [Installation](Installation), [Quick Start](Quick-Start) |
| Understand the architecture | [Core Concepts](Core-Concepts), [Spec-First Workflow](Spec-First-Workflow) |
| Generate native applications | [Product Targets](Product-Targets), [HMI](HMI) |
| Integrate platform code | [External Adapters](External-Adapters) |
| Model restartable subsystems | [Service Ownership](Service-Ownership) |
| Work with generated files | [Generator Overview](Generator-Overview), [Generated Code Layout](Generated-Code-Layout) |
| Use AI orchestration | [AI-Driven Development](AI-Driven-Development), [SERP AI Sessions](SERP-AI-Sessions), [Implementation Runs](Implementation-Runs) |
| Inspect a running system | [Runtime & Debug Tools](Runtime-and-Debug-Tools), [Logging](Logging) |
| Use the editor | [VS Code Plugin](Plugin-Overview), [Explorer](Explorer), [Architecture Dashboard](Architecture-Dashboard) |

## Example projects

- **[serp-demo](https://github.com/OleksandrGeronime/serp-demo)** — small hand-written examples of individual runtime primitives.
- **[serp-mini-ivi](https://github.com/OleksandrGeronime/serp-mini-ivi)** — canonical generated IVI workspace and product-target reference.
- **[serp-vhal](https://github.com/OleksandrGeronime/serp-vhal)** — AAOS VHAL integration built on SERP contracts and generated adapters.

## License

SERP uses the [Polyform Noncommercial 1.0.0 license](https://github.com/OleksandrGeronime/serp/blob/main/LICENSE). Commercial use requires a separate license.
