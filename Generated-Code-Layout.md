# Generated Code Layout

SERP uses file-level ownership: generated infrastructure and product implementation live in different trees. There are no protected user-code regions inside generated files.

## Core workspace

```text
specs/
  serp.sidl
  services/<group>/<Service>/...

<gen_dir>/                              # generator-owned, disposable
  services/<group>/<Service>/
    I<Service>.hpp
    I<Service>Types.hpp                 # when shared types exist
    <Service>Base.hpp/.cpp
    adapters/
    mocks/
  deployments/<deployment>/
    ... generated process/CMake/lifecycle files
  hmi/<component>/
    ... normalized semantics and runtime mechanics

src/                                   # product-owned
  services/<group>/<Service>/
    <Service>.hpp/.cpp
    commands/
  external/<adapter>/...
  hmi/...

tests/                                 # product-owned + bounded generated suites
build/
  .serp_manifest.json
  .serp_generation.json
scripts/
```

`paths.gen` selects `<gen_dir>`; it defaults to `gen`, while larger products commonly use `build/gen` so all disposable output is under `build/`.

## Service inheritance

```text
<Product>::IService                         generated public contract
             ↑
<Product>::Service::ServiceBase             generated dispatch/dependency/lifecycle wiring
             ↑
<Product>::Service::Service                 product-owned implementation
```

The product class is named exactly like the service and directly derives the base. Legacy `components/`, generated concrete stub, and `ServiceImpl` layouts belong to the old workspace format and are not authority for flat `serp.sidl` projects.

## Native product targets

Every external target uses a fixed ownership boundary:

```text
<target>/build/gen/      disposable bridge/UI/project output
<target>/scripts/        generated operations, replaced on generation
<target>/src/            product-owned native code and extension hooks
<target>/tests/          product-owned tests
```

A legacy target-level `<gen_dir>/` is removed during generation. The target generator may create a documented extension scaffold once, but never overwrites an existing product file.

## Generation state

`generate-workspace` records generated files and spec mtimes under `build/`. Generated scripts regenerate when output/state is missing or a spec is newer. Content-aware writers keep unchanged mtimes to avoid unnecessary recompilation.

Product build identity is written separately and remains stable while product version, core/SERP revisions, and dirty state are unchanged. `SERP_BUILD_STAMP=refresh` forces a new release/store build number.

## Rules

| Change | Correct location |
|---|---|
| Add/rename a method, type, service, deployment, target | `specs/**`, then regenerate |
| Implement business behavior | `src/services/**` |
| Add a platform provider | `src/external/**` in its owning core/target repo |
| Add a bounded native HMI extension | documented `src/hmi/**` leaf |
| Change generated wiring | generator source/plugin, not generated output |

Commit specs, product source, and tests. Ignore generated/build output according to the project template.

## Related pages

- [Generator Overview](Generator-Overview)
- [Product Targets](Product-Targets)
- [External Adapters](External-Adapters)
