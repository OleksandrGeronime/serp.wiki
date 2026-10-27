# Explorer

The SERP Explorer is a live, IR-backed view of the workspace. It watches specs and deployment state, exposes validation errors at their source, and routes operations to generated scripts.

## Tree

- workspace specs and architecture;
- deployments, processes, services, and interfaces;
- HMI components, screens, profiles, and design status;
- declared product targets and discovered devices;
- runtime/deployment status when a selected configuration is active.

## Operations

Core deployments provide Generate, Build, Clean Build, Run, Stop, Restart, Status, Logs, Dashboard, and Runtime Inspector actions when supported.

Native targets expose their generated operations instead. Selecting a target changes every command entry point, including context menus; a deployment node supplies context but does not silently switch execution back to host scripts.

## Product selectors

The extension maintains independent selectors for:

- active deployment;
- product target;
- Debug/Release configuration;
- simulator/emulator/physical device;
- HMI presentation profile.

The selected deployment is persisted per target. HMI profile selection is persisted per HMI component so unrelated deployments do not contaminate each other.

## Design and AI

Architecture/service/HMI nodes open scoped sessions and design contracts. Sync Design proposes blocks from current specs/code, Show Design Drift reports divergence, and approval/change commands prepare explicit instructions rather than silently modifying design state.

Open Tasks and running Task Instances are shown through the dedicated Runs view, not inferred from chat rows.

## Related pages

- [Product Targets](Product-Targets)
- [Plugin Overview](Plugin-Overview)
- [Architecture Dashboard](Architecture-Dashboard)
- [SERP AI Sessions](SERP-AI-Sessions)
