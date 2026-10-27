# SERP VS Code Plugin

The SERP extension is the editor frontend for the generated workspace and standalone `serpai` host. It reads the same IR and invokes generated scripts; it does not duplicate build, device, deployment, or AI scheduling logic.

## Main surfaces

| Surface | Purpose |
|---|---|
| **SERP Explorer** | Specs, deployments, processes, services, HMI, targets, devices, and scoped operations. |
| **Architecture Dashboard** | Live topology, process state, dependencies, and service details. |
| **Runtime Inspector** | List/call generated runtime methods and inspect a Debug deployment. |
| **SERP AI tree** | Interactive scoped sessions, design commands, live state, and settings. |
| **SERP AI Runs** | Open Tasks, durable Task Instances, Steps, attempts, evidence, questions, and lifecycle actions. |
| **Configurator** | Session Profiles, Task Profiles, and Task Recipes validated by the host. |

## Workspace selectors

Status-bar selectors keep deployment, product target, build configuration, device, and HMI presentation profile separate. A profile changes launch environment and takes effect on restart; it does not require rebuilding because enabled profiles are compiled together.

For native targets, Build/Run/Stop/Status call the target's generated `scripts/*.sh` with the selected device/configuration environment. Physical iOS signing/team selection and `iproxy` forwarding are handled by the target workflow.

## Agent backends

Interactive sessions can use Claude Code or Codex. `serpai` owns the MCP server, scope/context, persistence, and headless task execution. Installing the frontend does not install a second embedded runner.

## Installation

Install from the VS Code Marketplace as `OleksandrGeronime.serp`. Development builds can be installed from a packaged VSIX:

```bash
code --install-extension serp-0.12.5.vsix
```

Reload the VS Code window after upgrading so extension-host code and installed hooks are refreshed.

## Related pages

- [Explorer](Explorer)
- [Architecture Dashboard](Architecture-Dashboard)
- [Runtime Inspector](Runtime-Inspector)
- [SERP AI Sessions](SERP-AI-Sessions)
- [Implementation Runs](Implementation-Runs)
