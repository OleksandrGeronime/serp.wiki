# Quick Start

This path creates, generates, builds, tests, and runs a small SERP workspace.

## Prerequisites

- macOS or Ubuntu/Debian;
- CMake 3.22+, a C++17 compiler, and Python 3;
- the `serp-dev` package, which includes `serpgen`, headers, CMake packages, the test engine, and `serpai`.

Install it using [Installation](Installation), then verify:

```bash
serpgen --version
serpai --version
```

## Create a project

```bash
serpgen template ./calculator --kind calculator
cd calculator
```

Use `serpgen template --list-templates` to see installed templates. `--no-generate` creates only the scaffold.

The important ownership split is:

```text
specs/                              architecture and behavior contracts
src/services/<group>/<Service>/     product-owned C++ implementation
tests/                              product-owned tests
<gen_dir>/                          disposable generated code
scripts/                            generated operation entry points
build/                              build and generation state
```

`<gen_dir>` comes from `paths.gen` in `specs/serp.sidl`; modern product workspaces commonly choose `build/gen`.

## Validate and generate

```bash
serpgen validate -w specs/serp.sidl
serpgen generate-workspace -w specs/serp.sidl
```

Current flat SerpIDL generation produces, among other files:

```text
<gen_dir>/services/<group>/<Service>/I<Service>.hpp
<gen_dir>/services/<group>/<Service>/<Service>Base.hpp/.cpp
<gen_dir>/deployments/<deployment>/...
src/services/<group>/<Service>/<Service>.hpp/.cpp
```

The concrete source file is created as a product scaffold and is preserved afterward. Change generated signatures through specs, not by editing the base class.

## Build and test

Generated projects include operation scripts. Prefer them because they know the selected deployment and generation state:

```bash
./scripts/build.sh
./scripts/test.sh
```

For a direct CMake build when a template documents it:

```bash
cmake -S . -B build/dev -DCMAKE_BUILD_TYPE=Debug
cmake --build build/dev --parallel
ctest --test-dir build/dev --output-on-failure
```

## Run

```bash
./scripts/run.sh
./scripts/status.sh
./scripts/logs.sh
./scripts/stop.sh
```

Available scripts depend on the deployment/template. The VS Code Explorer invokes the same scripts rather than duplicating platform logic.

## Edit loop

1. Change `specs/` for contracts or topology.
2. Run `serpgen validate`.
3. Regenerate.
4. Implement behavior under `src/` and tests under `tests/`.
5. Build and run tests.
6. Use runtime tools/logs against a Debug deployment.

Never edit `<gen_dir>`. Regeneration may replace it completely. See [Generated Code Layout](Generated-Code-Layout).

## Next steps

- [SerpIDL Overview](SerpIDL-Overview)
- [Product Targets](Product-Targets)
- [HMI](HMI)
- [VS Code Plugin](Plugin-Overview)
- [AI-Driven Development](AI-Driven-Development)
