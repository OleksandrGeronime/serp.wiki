# Workspace Root

`specs/serp.sidl` is the composition root for a current SERP workspace. It names the product, imports interface/service/deployment trees, defines generator paths, and declares optional native product targets.

## Representative structure

```yaml
root:
  name: Radio
  version: 1.4.0

interface_dirs:
  - interfaces
service_dirs:
  - services
deployments:
  - deployments/host.sidl
  - deployments/app.sidl

paths:
  gen: ../build/gen

targets:
  ios:
    platform: ios
    deployment: app
    path: ../../radio-ios
  android:
    platform: android
    deployment: app
    path: ../../radio-android
```

Paths are resolved relative to the spec file that declares them. Use project-relative locations and keep the root portable; the validator rejects generated or persisted host-specific absolute paths.

## Important fields

| Field | Purpose |
|---|---|
| `root.name` | Product name and generated C++ namespace. |
| `root.version` | Product/native package version; required when targets are declared. |
| `interface_dirs` | Directories containing interface contracts. |
| `service_dirs` | Directories containing service/HMI/external specs. |
| `deployments` | Deployment specifications included in the workspace. |
| `paths.gen` | Core generated output directory; defaults to `gen`. |
| `targets` | External iOS/Android/AAOS applications generated from deployments. |

The root does not contain target-side duplicate specs. Platform ambiguity belongs under `specs/targets/<id>/`; the service/HMI contract stays in the core workspace.

## Commands

```bash
serpgen validate -w specs/serp.sidl
serpgen generate-workspace -w specs/serp.sidl
serpgen generate-target -w specs/serp.sidl --dry-run
serpgen resolve-external -w specs/serp.sidl
```

## Related pages

- [SerpIDL Overview](SerpIDL-Overview)
- [Deployment Specs](Deployment-Specs)
- [Product Targets](Product-Targets)
- [Generated Code Layout](Generated-Code-Layout)
