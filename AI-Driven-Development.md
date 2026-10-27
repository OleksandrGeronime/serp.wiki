# AI-Driven Development

SERP makes AI work an engineering process rather than one unbounded conversation. The architecture, file ownership, validation plan, and runtime evidence are machine-readable; the agent operates inside those boundaries.

## Two complementary modes

### Interactive sessions

Use a session to discuss architecture, inspect one service/HMI, investigate a running deployment, draft design, or perform a bounded fix. SERP assembles role-specific context and enforces write scope; Claude Code or Codex supplies the reasoning backend.

### Managed implementation tasks

Use Open Tasks to execute approved implementation work. The host materializes work from authoritative design/state, queues durable Task Instances, runs ordered agent/system Steps, validates evidence, and checkpoints state. This is not a hidden collection of chat workflows.

```text
spec/design/state
       │
       ▼
   Open Task
       │ Run Selected
       ▼
 Task Instance ──► durable numbered Steps
       │             agent work / build / test / repair
       ▼
focused validation + sibling regression scope
       │
       ▼
authoritative state checkpoint (`validated`)
```

## Architecture and design

SerpIDL remains authoritative for structure. Design contracts record intent, constraints, and implementation state per block. Intake and Design Draft sessions can propose design for greenfield or existing projects, but proposals are not silently approved.

Executable `.suml` scenarios are acceptance evidence attached to a real owner through `@trigger`; they are not separate work units and do not have their own lifecycle state.

## Explicit work units

An implementation entry in `serp.state.v2` defines one work unit with a stable `statusKey`. Component-level Open Tasks group the currently actionable units. The authoritative progression is:

```text
not_implemented → needs_update → implemented → validated
```

`implemented` means focused validation is still required. `validated` is the only successful terminal project state. Runtime states such as running, paused, blocked, and waiting-for-user live in the task database, not in specs.

## Durable execution

Every meaningful action is a Step: agent work, generation, build, test, diagnostic collection, architecture repair, or final validation. Step numbers are immutable and global to the project. Full output is stored as artifacts; the UI renders compact results, attempts, logs, questions, and provenance.

Continue resumes the same Task Instance from durable progress. Restart Step repeats one concrete failed/interrupted Step. Restart Task abandons the generation and creates a new one. Successful Steps are not rerun merely because a task resumed.

## Validation and recovery

- The executor rematerializes before acting so queued work cannot run against stale specs.
- Focused validators prove each unit; regression scope includes already implemented/validated siblings.
- Mandatory final validation is part of the task, not a UI afterthought.
- Process groups are contained and torn down on success, failure, cancellation, and timeout.
- Host restart recovers incomplete Steps; a previously running instance becomes stopped and never silently auto-resumes.
- Repeated identical failures, rate limits, scope conflicts, and user questions become explicit resting states.

## Target-aware implementation

SERP materializes service, HMI, adapter, adapter-port, HMI-port, target-runtime, and service/HMI-boundary work. Reference providers are read-only provenance. A native target session receives only the target and helper context it is allowed to change.

## Runtime evidence

Analyze/Debug sessions use the same runtime APIs as the Inspector to list/call methods and correlate behavior with unified logs. Fix sessions may edit the bounded implementation/test scope; architectural contradictions route to contract repair rather than being patched into generated or unrelated code.

## Related pages

- [SERP AI Sessions](SERP-AI-Sessions)
- [Implementation Runs](Implementation-Runs)
- [Design Contracts](Design-Contracts)
- [Runtime & Debug Tools](Runtime-and-Debug-Tools)
