# Generator Overview

`serpgen` parses all referenced contracts into one validated IR, then dispatches to runtime-loaded generators for services, deployments, transports, HMI backends, external adapters, tests, and native product targets.

## Pipeline

```text
SerpIDL / SUMUL / HMI / PAL / target config
                    │
              parse + compose
                    │
            deterministic IR
                    │
                validate
                    │
     core/deployment/HMI/target renderers
```

Validation and rendering share the same model. `generate-target --dry-run` performs the real validation/render path and differs only by not writing files.

## Main commands

```bash
serpgen validate -w specs/serp.sidl
serpgen generate-workspace -w specs/serp.sidl
serpgen generate-target -w specs/serp.sidl
serpgen generate-target -w specs/serp.sidl -t ios --dry-run
serpgen generate-core-services -w specs/serp.sidl --output build/core-gen
serpgen resolve-external -w specs/serp.sidl
serpgen template --list-templates
serpgen template ./demo --kind calculator
serpgen --list-backends
```

Use `serpgen --help` and the subcommand help for the installed version's complete options.

## Generated areas

- typed service interfaces/types and base classes;
- deployment process composition, CMake, launch/lifecycle scripts;
- transport adapters/proxies and runtime bindings;
- sequence-backed GTest scaffolding;
- HMI normalized semantics, bindings, structural tests, and renderer output;
- target-local Swift/Kotlin models, native bridges, project files, UI, and scripts;
- product build identity and diagnostics metadata.

## Plugin model

The packaged generator is a core executable plus runtime plugins. IPC, IDL, HMI, and product-platform implementations register with the plugin registry at startup. This keeps the parser/validator independent of a hard-coded backend list. `serpgen --list-backends` shows the effective installation.

## Regeneration contract

Generated code is replaceable, but product code is not. Core generation uses the configured `<gen_dir>` and separate `src/`; product-target generation replaces only `build/gen/` and `scripts/` while preserving `src/` and `tests/`.

The generator performs no Git operations and installs no SDKs. Environment checks belong to generated `doctor` and operation scripts.

## Related pages

- [Generated Code Layout](Generated-Code-Layout)
- [Product Targets](Product-Targets)
- [HMI](HMI)
- [External Adapters](External-Adapters)
