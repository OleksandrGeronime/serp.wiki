# Product Targets

A product target is an external native application generated from an existing SERP deployment. SERP 0.12 supports iOS, Android, and AAOS targets. A deployment defines services/processes/transports; a target adds native project structure, bridge code, UI renderer, platform configuration, and operation scripts.

## Declaration

```yaml
root:
  name: Radio
  version: 1.4.0

targets:
  ios:
    platform: ios
    deployment: app
    path: ../radio-ios
    surfaces: [carplay]
  android:
    platform: android
    deployment: app
    path: ../radio-android
    surfaces: [android_auto]
  aaos:
    platform: aaos
    deployment: automotive
    path: ../radio-aaos
    external:
      inherits: android
```

Every target names a platform, an existing deployment, and an external path. `root.version` is required when targets exist and becomes the native app/package version. `external.inherits` affects compatible external provider lookup only; it does not inherit another app's HMI, manifest, lifecycle, or product code.

## Generate and inspect

```bash
serpgen generate-target -w specs/serp.sidl
serpgen generate-target -w specs/serp.sidl -t ios
serpgen generate-target -w specs/serp.sidl -t ios --dry-run
serpgen resolve-external -w specs/serp.sidl
```

Generation validates first. `--dry-run` renders and reports the same file set without writing it.

## Ownership contract

| Target path | Owner |
|---|---|
| `build/gen/**` | Generator; deleted/replaced on generation. |
| `scripts/**` | Generator operation boundary; replaced on generation. |
| `src/**` | Product; preserved. Bounded extension scaffolds may be created once. |
| `tests/**` | Product; preserved. |
| `specs/targets/<id>/**` | Core/product architecture; platform-specific configuration. |

The generator never initializes or commits a target repository and never installs Xcode, Android SDKs, NDKs, simulators, or devices.

## Generated foundation

Targets project the same IR into platform mechanics:

- C++ service/adapter composition and product build identity;
- Swift models and typed clients plus C ABI for iOS;
- Kotlin models and typed clients plus JNI for Android/AAOS;
- property hydration, notifications, methods, streams, and group-generation state;
- SwiftUI/Compose HMI selected by the deployment;
- platform project files and `doctor`, build, test, install, run, stop, debug, and log scripts.

Product behavior stays under `src/`. Generated ordinary UI and bridge code are not copied into hand-written folders.

## Cross-compiled SDKs

Build and install target SDKs into `~/.serp/sdk/`:

```bash
./scripts/build_ios_sdk.sh --sdk iphonesimulator
./scripts/build_ios_sdk.sh --sdk iphoneos
./scripts/build_android_sdk.sh
./scripts/build_aaos_sdk.sh
```

Generated scripts resolve core from `SERP_CORE_ROOT`, a target-local `core/` checkout, or the generation-time development path, then prefer the matching installed cross SDK.

## Platform configuration

`specs/targets/<id>/ios.yaml` supports app display name, complete icon sets, App Transport Security policy, usage-description strings, logging, and other bounded Apple switches. Optional `carplay.yaml` binds platform surfaces directly to existing SERP member IDs.

Android targets generate Gradle/NDK/JNI wiring, typed Kotlin clients, codec tests, and normal install/run scripts. Optional Android Auto mappings bind platform rows/actions to existing properties and zero-argument methods.

AAOS owns Automotive defaults separately: Automotive device validation, platform manifest requirements, optional non-launcher lifecycle, and product extension hooks. Existing AIDL/VHAL generation is independent.

## Build identity and incremental builds

Generated targets embed product/SERP versions, revisions, dirty state, build number, and timestamp. The build stamp is stable while identity is unchanged, and unchanged generated files retain their mtimes. Set `SERP_BUILD_STAMP=refresh` for a store/release build that needs a fresh build number.

## VS Code workflow

The SERP Explorer selects a target, device, configuration, deployment, and HMI profile. Build/Run/Stop/Status invoke that target's generated scripts. The Debug configuration enables the target debug bridge; Release uses the platform's real release mode and omits the bridge.

## Related pages

- [HMI](HMI)
- [External Adapters](External-Adapters)
- [Generated Code Layout](Generated-Code-Layout)
- [Explorer](Explorer)
