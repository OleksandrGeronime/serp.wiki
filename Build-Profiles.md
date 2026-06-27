# Build Profiles

Build profiles control which runtime debug backend is compiled into the process and which transport the plugin uses to connect to it. Selecting the right profile is essential for using the [Runtime Inspector](Runtime-Inspector).

---

## Profiles

| Profile | Runtime Mode | Description |
|---|---|---|
| **Auto** (default) | auto | Uses the runtime backend if it is available in the installed SDK. Currently falls back to `none` in most configurations — switch to a Dev profile if you need the inspector. |
| **Dev (gRPC)** | grpc | Enables the gRPC runtime backend on port `50060`. Works on macOS and Linux. Requires `grpcurl`. |
| **Dev (DBus)** | dbus | Enables the DBus runtime backend on the session bus. Linux only. |
| **Release** | none | Runtime backend disabled. No inspector. Use for CI builds and production deployments. |

---

## Changing the Profile

Click the **build profile item** in the VS Code status bar (bottom left, shows the current profile name). A quick-pick list appears — select the desired profile.

The status bar item updates immediately. The new profile takes effect on the next build.

---

## What the Profile Affects

Selecting a profile changes three things:

1. **Build flag** — the `--runtime-mode` flag passed to `scripts/build.sh` when the **Build** action is triggered.
2. **Inspector transport** — which backend the Runtime Inspector uses to connect (gRPC or DBus).
3. **Inspector UI state** — whether the Runtime section in the service detail panel is shown as active or disabled.

---

## Build Script Integration

The extension passes the selected profile to the project's build script as a `--runtime-mode` argument:

```bash
# Dev (gRPC)
scripts/build.sh --runtime-mode grpc

# Dev (DBus)
scripts/build.sh --runtime-mode dbus

# Release
scripts/build.sh --runtime-mode none
```

Your `build.sh` is responsible for translating this argument into the corresponding CMake flag:

| `--runtime-mode` | CMake flag |
|---|---|
| `grpc` | `-DSERP_BUILD_RUNTIME_GRPC=ON` |
| `dbus` | `-DSERP_BUILD_RUNTIME_DBUS=ON` |
| `none` | (both flags off) |

---

## When to Use Each Profile

| Situation | Recommended profile |
|---|---|
| Development on macOS | **Dev (gRPC)** |
| Development on Linux | **Dev (DBus)** |
| CI builds | **Release** |
| Production deployments | **Release** |
| Default / exploratory (inspector not needed) | **Auto** |
| Auto isn't enabling the inspector | Switch to the appropriate **Dev** profile |

---

## Related Pages

- [Runtime Inspector](Runtime-Inspector) — Using the inspector once a Dev profile is active
- [Architecture Dashboard](Architecture-Dashboard) — Building and running deployments from the dashboard
- [Plugin Overview](Plugin-Overview) — Status bar items and keyboard shortcuts
