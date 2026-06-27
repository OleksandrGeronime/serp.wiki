# serp-mini-ivi

[serp-mini-ivi](https://github.com/OleksandrGeronime/serp-mini-ivi) — a complete automotive IVI (In-Vehicle Infotainment) middleware stack built on SERP.

Demonstrates SERP at production scale: 15+ services, 3 deployment topologies, 2 HMI frontends, all generated from declarative specs.

---

## What's Included

| Domain | Services |
|---|---|
| Platform HALs | VehicleHal, ClimateHal, AudioHal, RadioHal, LocationHal, BtGateway, PersistenceHal |
| System Services | CarPropertyService, CarPowerManager, PersistenceService, CarNotificationManager |
| High-Level Services | CarClimateManager, CarMediaManager, CarAudioManager, CarRadioManager, CarNavigationManager, CarCallManager, CarContactsManager, CarUserManager |
| HMI | Console frontend, Qt Quick 6 graphical frontend |

---

## Deployment Variants

| Variant | Mode | Transport | HMI |
|---|---|---|---|
| `monolith` | Single process | inprocess | Console |
| `multiprocess_dbus_console` | Multiprocess | DBus | Terminal (mouse + keyboard) |
| `multiprocess_dbus_qtquick` | Multiprocess | DBus | Qt Quick 6 graphical |
| `multiprocess_grpc_qtquick` | Multiprocess | gRPC | Qt Quick 6 graphical |

---

## Build and Run

```bash
git clone https://github.com/OleksandrGeronime/serp-mini-ivi
cd serp-mini-ivi

# Generate code from specs:
./scripts/generate.sh

# Build a deployment:
./scripts/build.sh -d multiprocess_dbus_console

# Run:
./scripts/run.sh -d multiprocess_dbus_console

# Stop:
./scripts/stop.sh
```

---

## Console HMI Controls

| Input | Action |
|---|---|
| `1`–`8` | Switch screens: Home, Media, Radio, Navigation, Phone, Climate, Settings, Vehicle |
| `H` / `L` or arrow keys | Navigate within screens |
| Mouse | Click interactive elements |
| `Q` | Quit |

---

## Architecture Highlights

- **HAL layer → Manager layer → HMI layer**: clean separation; each layer only talks to the one below via generated interfaces
- **Two HMI frontends** share the exact same backend services via `IHmiGateway`, demonstrating a truly transport-agnostic architecture
- **Spec-first**: all 15+ services are defined in `specs/`, generated code lives in `gen/`, hand-written logic lives in `src/`
- **Four deployments** from the same service codebase — only the deployment specs differ

---

## Exploring the Code

| Path | Contents |
|---|---|
| `specs/serp.sidl` | Project workspace root |
| `specs/interfaces/` | All service interface contracts |
| `specs/deployments/` | Four deployment configurations |
| `src/services/` | Business logic implementations |
| `gen/` | Generated code (after running `generate.sh`) |

---

## What This Project Is Good For

- Understanding how to structure a multi-service SERP project
- SerpIDL interface design at scale
- Deployment spec configuration for different topologies
- Multiprocess architecture with DBus and gRPC transport
- Comparing two HMI implementations over the same service boundary
