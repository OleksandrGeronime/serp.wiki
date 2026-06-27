# Transports

SERP services are transport-agnostic. The same C++ service implementation compiles unchanged for any backend — in-process function calls, DBus IPC, or gRPC. The deployment spec (SerpIDL composition definition) selects which transport is used for each service-to-service connection. No `#ifdef` or conditional code is required in your service implementation.

---

## How It Works

The code generator produces transport adapter files under `gen/adapters/`. These files contain all the serialization, dispatch, and stub/proxy glue for the selected backend. When you switch transports, you switch which adapter is compiled — not which service code runs.

```
specs/serp.sidl (composition: select transport per connection)
         │
         ▼
     serpgen
         │
         ├──► gen/adapters/inprocess/   direct shared_ptr calls
         ├──► gen/adapters/dbus/        sdbus-c++ adapter + proxy
         └──► gen/adapters/grpc/        proto stubs + gRPC channel
```

---

## Transport Backends

### inprocess (monolith)

All services run in a single process. Method calls are direct `shared_ptr` function calls — no serialization, no IPC, no marshaling.

| Property | Value |
|---|---|
| **Latency** | Minimal (direct function call) |
| **Serialization** | None |
| **Process topology** | Single binary |
| **Debugging** | Simplest — single-process debugger, no IPC traces |
| **CMake target** | Part of generated wiring (no separate lib) |
| **Platform** | macOS, Linux, embedded |

**Use for:**
- Development and iteration (fast build-run cycle)
- Unit and component tests
- Single-process production deployments
- Systems where IPC overhead is unacceptable

---

### DBus (Linux multiprocess)

Services run in separate processes and communicate over the DBus session or system bus. SERP uses the `sdbus-c++` library to generate typed adapter and proxy classes.

| Property | Value |
|---|---|
| **Latency** | IPC overhead (kernel round-trip) |
| **Serialization** | DBus wire format |
| **Process topology** | One or more processes, any layout |
| **Debugging** | `dbus-monitor`, `gdbus`, `d-feet` |
| **CMake target** | `Serp::transport_dbus` |
| **CMake flag** | `SERP_BUILD_TRANSPORT_DBUS=ON` (default ON on Linux) |
| **Platform** | Linux only |
| **Requires** | `libsdbus-c++`, running dbus daemon |

**Use for:**
- Linux embedded targets (automotive, industrial)
- Android Automotive OS (AAOS) style architectures
- Production multiprocess deployments on Linux

---

### gRPC (portable multiprocess)

Services run in separate processes and communicate over gRPC channels. SERP generates proto definitions and stub/channel wiring from the SerpIDL spec.

| Property | Value |
|---|---|
| **Latency** | Network IPC overhead |
| **Serialization** | Protocol Buffers |
| **Process topology** | One or more processes, any layout |
| **Debugging** | `grpcurl`, Wireshark, gRPC interceptors |
| **CMake target** | `Serp::transport_grpc` |
| **CMake flag** | `SERP_BUILD_TRANSPORT_GRPC=ON` |
| **Platform** | macOS, Linux, embedded with gRPC support |
| **Requires** | gRPC library, Protobuf |

**Use for:**
- macOS development with multiprocess topology (DBus not available on macOS)
- Cross-platform multiprocess deployments
- Systems that need gRPC's streaming or language interoperability features

---

## Choosing a Transport

| Scenario | Transport |
|---|---|
| Single binary, all services co-located | inprocess |
| Linux embedded / production multiprocess | DBus |
| macOS development with multiprocess topology | gRPC |
| Cross-platform portable deployment | gRPC |
| Development / testing (fastest iteration) | inprocess |
| Mixed: some co-located, some across processes | Per-connection in deployment spec |

---

## Switching Transport Without Code Changes

Because transport selection is in the spec, switching from `inprocess` to `DBus` or `gRPC` requires only:

1. Updating the composition spec in `specs/serp.sidl` to change the transport declaration.
2. Running `serpgen generate-workspace -w specs/serp.sidl`.
3. Rebuilding.

No changes to service implementation files in `src/`.

---

## Mixed Deployments

A single deployment can use different transports for different service connections. For example:

- A `SettingsService` and `UIService` run in the same process → `inprocess`
- A `HardwareAbstractionService` runs in a separate privileged process → `DBus`

This is declared per-connection in the SerpIDL composition block and reflected in the generated adapter files.

---

## CMake Configuration

Enable or disable transport backends at configure time:

```cmake
cmake -S . -B build \
    -DSERP_BUILD_TRANSPORT_DBUS=ON \
    -DSERP_BUILD_TRANSPORT_GRPC=OFF
```

Link the transport target in service CMakeLists where needed:

```cmake
# DBus transport
target_link_libraries(my_service PRIVATE Serp::transport_dbus)

# gRPC transport
target_link_libraries(my_service PRIVATE Serp::transport_grpc)
```

The inprocess transport requires no additional link targets — it is part of the generated wiring compiled directly into the monolith.

---

## Custom Transport Backends

The three built-in backends (inprocess, DBus, gRPC) are implemented as serpgen **IPC plugins**. You can add your own transport by writing a plugin that registers under a custom name:

```python
# my_transport_plugin.py
PLUGIN_NAME = "my_transport"
PLUGIN_API_VERSION = 1

def register(registry):
    registry.register_ipc("my_transport", generate)

def generate(ir, output_dir):
    # generate adapter/proxy C++ from IR
    ...
```

Once registered, the plugin name can be used as a transport value in deployment specs just like `inprocess`, `dbus`, or `grpc`. See [Generator Overview](Generator-Overview) for details on the plugin system.

---

## See Also

- [Quick Start](Quick-Start) — getting inprocess transport running
- [SerpIDL](SerpIDL) — composition declarations where transport is specified
- [Runtime and Debug Tools](Runtime-and-Debug-Tools) — debug adapters that use gRPC or DBus independently of the service transport
