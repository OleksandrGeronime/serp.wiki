# HMI

SERP HMI is a backend-neutral semantic contract. One specification describes screens, presentation regions, profiles, navigation, state, collections, and actions; renderer plugins project it to LVGL, SwiftUI, Compose, or console.

## Composition

A component is assembled from files under its service/HMI spec tree:

```text
HmiComponent.sidl
screens/*.sidl
presentations/*.sidl
profiles/*.sidl
actions.sidl
navigation.sidl
```

`serpgen` composes and validates these into one `HmiComponentIR`, then writes normalized semantics, protocol/schema artifacts, structural-test metadata, and service mechanics under `<gen_dir>/hmi/<component>/`.

## Shared semantics

All renderers preserve the supported common model:

- root/page/modal navigation;
- recursive containers and presentation regions;
- properties, derived state, collections, and zero-argument actions;
- state styles (`pressed`, `checked`, `disabled`);
- presentation profiles selected explicitly or by closest viewport;
- responsive units and the same scaling/layout rules across native and LVGL targets.

Unsupported ordinary constructs fail generation. A backend does not silently approximate product semantics.

## Profiles and layouts

Profiles define viewport assumptions and per-target style/layout overrides. `SERP_HMI_PRESENTATION_PROFILE` can select one at runtime; otherwise the closest viewport wins. The shared layout engine is used by LVGL and ported to SwiftUI/Compose so geometry is comparable across platforms.

## Target overlays

`specs/targets/<id>/<HmiComponent>.yaml` adapts one core HMI for one target. It may:

- replace the target's profile list;
- extend a core profile and merge style/target overrides;
- select `custom_extension_regions` owned by native code.

Unknown profiles, regions, targets, or overlay keys fail closed.

## Product-owned extensions

Ordinary generated views remain under `build/gen/`. Only a region explicitly marked `custom_extension: true` gets a create-once leaf under:

```text
src/hmi/swiftui/<Component>/
src/hmi/compose/<Component>/
```

That leaf owns the whole marked subtree and can invoke parameterized actions through the generated context. Regeneration never overwrites an existing leaf.

## Runtime contract

The generated HMI runtime provides initial property hydration, subscriptions, action dispatch, navigation, and renderer capability metadata. Compose collections use lazy containers and expose bounded-realization instrumentation. When an HMI consumes a host-owned service group, it rehydrates only when a new group generation becomes `running`.

## Testing

Generated structural tests and a standalone mock-backed harness live under `tests/hmi/<component>/generated/` while loading the real product view. SERP AI HMI work uses the same harness, bounded request deadlines, and focused validators; a hanging draw callback becomes a diagnostic failure instead of an unbounded test.

## Related pages

- [Product Targets](Product-Targets)
- [Design Contracts](Design-Contracts)
- [Test Engine](Test-Engine)
