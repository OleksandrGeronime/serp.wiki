# SERP Framework

**Service · Event · Runtime · Platform** — a C++ framework for building distributed, multiprocess systems.

SERP takes a spec-first approach: you write typed interface contracts in SerpIDL, run the code generator, and get a complete C++ skeleton — interfaces, base classes, service entry points, and transport adapters. You fill in the business logic. The framework handles inter-service communication, event dispatch, and deployment topology.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                        SERP Pipeline                            │
└─────────────────────────────────────────────────────────────────┘

  specs/serp.sidl          (SerpIDL specification)
         │
         ▼
     serpgen                (code generator)
         │
         ├──► gen/interfaces/     IFoo.h, IBar.h …
         │                        (pure virtual interface classes)
         │
         ├──► gen/base/           FooBase.h, BarBase.h …
         │                        (generated wiring, serialization, dispatch)
         │
         ├──► gen/services/       Foo.h/.cpp, Bar.h/.cpp …
         │                        (default stub implementations, generated once)
         │
         ├──► gen/mains/          main_monolith.cpp, main_foo.cpp …
         │                        (process entry points per deployment target)
         │
         └──► gen/adapters/       transport glue (inprocess / DBus / gRPC)
                  │
                  ▼
         CMake build
                  │
                  ▼
         compiled processes
         (monolith binary or distributed set of per-service binaries)
```

---

## Key Value Propositions

| Property | What it means |
|---|---|
| **Spec-first development** | Contracts are defined once in SerpIDL. C++ types, method signatures, and dispatch tables are all generated — no hand-written boilerplate. |
| **Transport-agnostic** | The same service code runs in-process (monolith), over DBus (Linux multiprocess), or over gRPC (portable multiprocess). The deployment spec selects the backend. |
| **Generated code is disposable** | Files in `gen/` are regenerated freely. User code lives in `src/` and is never overwritten. |
| **IDE tooling** | The VS Code extension surfaces spec validation, code generation, and service navigation directly in the editor. |

---

## Documentation

| Section | Contents |
|---|---|
| [Quick Start](Quick-Start) | From zero to running generated service in ~15 minutes |
| [Installation](Installation) | Homebrew (macOS) and `.deb` (Ubuntu/Debian) install instructions |
| [Core Concepts](Core-Concepts) | Mental models: spec-first, SOA, transport abstraction, code generation guarantees |
| [Framework Primitives](Framework-Primitives) | Service, EventLoop, typed interfaces, signals, properties |
| [SerpIDL](SerpIDL) | Language reference for the interface definition language |
| [Code Generator](Code-Generator) | `serpgen` commands, workspace layout, regeneration workflow |
| [VS Code Plugin](VS-Code-Plugin) | Extension features, commands, settings |
| [Examples](Examples) | Annotated walkthroughs of demo projects |

---

## Example Projects

- **[serp-demo](https://github.com/OleksandrGeronime/serp-demo)** — standalone example project demonstrating a multi-service workspace with generated code, CMake integration, and the full generate → build → run cycle.
- **[serp-mini-ivi](https://github.com/OleksandrGeronime/serp-mini-ivi)** — a minimal in-vehicle infotainment (IVI) system built on SERP, showing realistic multi-process deployment with DBus transport.

---

## License

SERP is licensed under the **Polyform Noncommercial 1.0.0** license. It is free to use for noncommercial purposes. See [LICENSE](https://github.com/OleksandrGeronime/serp/blob/main/LICENSE) for the full terms.
