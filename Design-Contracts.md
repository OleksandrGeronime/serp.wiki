# Design Contracts

Design contracts are reviewable intent stored beside the specs they explain. They are durable project data, unlike a chat transcript or session summary.

## Files and schemas

Each scope may have a `*.design.yaml` and matching `*.state.yaml`:

```text
specs/serp.design.yaml
specs/services/<group>/<Service>/<Service>.design.yaml
specs/services/<group>/<Service>/<Service>.state.yaml
specs/services/<group>/<Service>/I<Service>.design.yaml
specs/services/<group>/<Service>/I<Service>.state.yaml
```

Design uses `serp.design.v1`; current implementation state uses `serp.state.v2`.

```yaml
schema: serp.design.v1
scope:
  kind: service
  name: MediaService
  spec: specs/services/system/MediaService/MediaService.sidl
blocks:
  - id: EVENT-platformStateChanged
    approval: proposed
    kind: behavior
    description: Handle platform state changes without accepting stale callbacks.
    trigger:
      kind: event
      source:
        dependency: PlatformService
        member: platformStateChanged
```

The state file contains only blocks with an explicit implementation lifecycle:

```yaml
schema: serp.state.v2
scope:
  kind: service
  name: MediaService
  spec: specs/services/system/MediaService/MediaService.sidl
blocks:
  EVENT-platformStateChanged:
    implementation: not_implemented
    design_hash: sha256:...
```

## Approval and implementation are separate

Approval is a design-review decision. Agents may draft/propose and request changes, but do not silently approve their own proposal.

Implementation state is execution truth:

```text
not_implemented → needs_update → implemented → validated
```

`implemented` is a durable checkpoint with validation still required. `validated` is the only successful terminal project state. Running/blocked/waiting statuses belong to the Task Instance database, not the state file.

`design_hash` and semantic desired hashes reopen work when approved intent, owning specs, or trigger-owned acceptance scenarios change.

## Acceptance scenarios

A `.suml` file is evidence owned by one real implementation block through:

```text
' @trigger <design-path-relative-to-specs>#<block-id>
```

`@covers` links scenario evidence to design obligations. A scenario has no separate design/state lifecycle and never materializes a `SCENARIO-*` Open Task.

## Editor workflow

- **Open Design Contract** opens the source file.
- **Sync Design** proposes missing/stale blocks from current specs/code; it never auto-approves or marks validation complete.
- **Design Draft** uses a bounded headless task to fill design prose/status evidence that static scanning cannot infer safely.
- **Approve / Reject / Request Changes** routes an explicit user decision.
- **Show Design Drift** reports missing/stale/undocumented intent.

Pending decisions are owned by the relevant session or Task Instance. Answering one does not resume unrelated tasks.

Design mutations go through host tools that update the requested block atomically and preserve unrelated YAML/comments.

## Related pages

- [AI-Driven Development](AI-Driven-Development)
- [Implementation Runs](Implementation-Runs)
- [SERP AI Sessions](SERP-AI-Sessions)
