# Implementation Runs

The **SERP AI Runs** view is the operational UI for Open Tasks and durable Task Instances. Current 0.12 execution is task/step based; the former plan/run/session-workflow model is historical and should not be used to interpret status.

## Open Tasks

`serpai` materializes current specs/design/state into component-level Open Tasks. Each has a stable `taskKey`, ordered work units, dependency reasons, and an immutable authority baseline. Sequence scenarios contribute evidence and desired hashes to their owner; they do not appear as separate sequence tasks.

**Run Selected** submits runnable tasks to the host's FIFO queue. `maxConcurrentTasks` controls worker concurrency. A second active instance for the same logical task is rejected.

## Task Instances

One execution generation is a Task Instance with an opaque ID. Its lifecycle includes queued, running, paused/stopped, waiting-for-user, blocked, completed, failed, cancelled, and abandoned states as defined by the host.

The UI renders the host state and only offers valid actions:

| Action | Meaning |
|---|---|
| Pause | Request a durable resting point for the current instance. |
| Continue | Resume the same instance from saved unit/step progress. |
| Restart Step | Repeat the concrete persisted unsuccessful/interrupted Step selected by the host. |
| Restart Task | Abandon the current generation and create a fresh instance. |
| Abandon | Release ownership; still-required work reappears as an Open Task. |
| Delete | Remove history only for completed/abandoned instances; it cannot suppress required work. |

## Steps, attempts, and evidence

A Step is an orchestration-significant durable action. It has a monotonic number, formal result, timestamps, artifacts, diagnostics, and optional attempt/transcript linkage. Low-level model tool calls remain in the transcript rather than flooding the Step timeline.

The detail pane shows:

- durable Steps and their results;
- backend/model/effort and token/time/cost usage;
- attempt transcript and session log;
- diagnostics, generated artifacts, validation evidence, and task events;
- implementation items and authoritative source links;
- questions owned by this instance.

## Completion

Individual unit progress is checkpointed only after its focused validation plus the required sibling regression scope pass. The final unit checkpoint necessarily covers the full parent regression scope and becomes the mandatory final-validation gate. The host verifies hashes are still current before committing authoritative `validated` state.

No automatic Git commit is part of task completion.

## Recovery

On host restart, incomplete attempts/Steps are reconciled and a running instance becomes stopped. Continue uses durable progress; it does not replay successful work. If current specs conflict with the instance's baseline, execution rests with an explicit stale/conflict reason instead of applying old output.

## Questions and contract repair

Questions belong to the blocked Task Instance. Answering one resumes only that owner. A spec-class defect can create a bounded architecture-repair action; implementation cannot widen itself into architecture authority.

## Related pages

- [AI-Driven Development](AI-Driven-Development)
- [SERP AI Sessions](SERP-AI-Sessions)
- [Design Contracts](Design-Contracts)
