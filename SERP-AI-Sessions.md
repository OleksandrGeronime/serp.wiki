# SERP AI Sessions

Sessions are scoped interactive conversations backed by the standalone `serpai` host. The VS Code extension is a thin client: `serpai` owns context assembly, capabilities, lifecycle, task execution, persistence, and MCP tools.

## Session kinds

Builtin kinds include Architecture, Service, HMI, Analyze, Debug, Fix, Exploration, Intake, Design Draft, Task Draft, HMI Docs Sync, and Orchestrator. The installed host publishes the authoritative catalog; project-local validated overrides may add or specialize kinds without extension code changes.

A kind selects:

- a role/persona and interaction mode;
- scope resolution and capabilities;
- locked and on-demand project/common context;
- summary/provenance behavior;
- backend launch behavior.

Architecture/service/HMI sessions are interactive design or focused-code personas. Managed implementation is owned by the Task executor, not an “implementation session kind.”

## Backends

The project-wide backend for new sessions is selected in **SERP AI Settings** and stored under `.serp/ai/`. Claude Code is the default; Codex is supported for interactive and headless work. Model/effort/thinking options for spawned work are snapshotted when the attempt starts so history remains truthful after settings change.

## Context

Context is assembled from the workspace IR, selected scope, design/state, implementation paths, summaries, runtime/deployment state, and named common references. Large optional references are listed and read on demand; the UI records what an attempt actually consumed.

## Scope enforcement

The session's logical ID resolves its immutable authority. Guards block writes to generated output and outside the role/scope. Managed tasks add capability checks around lifecycle, questions, contract repair, and state commits. A scope exception is explicit, tied to the requesting session, and answered by the user; it is not a silent widening.

Typical ownership:

| Kind | Writable area |
|---|---|
| Architecture | relevant `specs/**` contract scope |
| Service | one `src/services/<group>/<Service>/**` plus its allowed tests |
| HMI | the component's product-owned HMI/test scope |
| Fix | bounded implementation/test paths for the diagnosed defect |
| Intake / Design Draft | designated design files only |
| Exploration | broad product scope, still excluding generated output |

The exact resolved scope shown by the host is authoritative.

## Session tree and status

The SERP AI tree groups sessions by kind/scope and shows backend, age, and live state. Interactive chats open in the native backend editor when available. Transcript watchers reconnect recorded sessions after extension reload; stopping a chat does not rewrite task history.

## Configuration versus settings

- **Configurator** edits validated Session Profiles, Task Profiles, and ordered Task Recipes through host RPCs.
- **Settings** selects backend/model/effort, maximum concurrent tasks, and test-generation behavior.

Project overrides are sparse overlays over shipped definitions and are validated before atomic persistence.

## Related pages

- [AI-Driven Development](AI-Driven-Development)
- [Implementation Runs](Implementation-Runs)
- [Design Contracts](Design-Contracts)
