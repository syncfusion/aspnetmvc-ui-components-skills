# Plans, Checkpoints and Tool-Call Controls — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Agent Plans](#agent-plans)
- [Showing Plan Progress](#showing-plan-progress)
- [Checkpoints](#checkpoints)
- [Restoring a Checkpoint](#restoring-a-checkpoint)
- [Reviewing Proposed Changes](#reviewing-proposed-changes)
- [Tool-Call Controls](#tool-call-controls)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)

---

## Overview

Plans show the steps the assistant intends to take. Checkpoints let users go back to an earlier state. The diff card lets users review proposed file changes. Sources: UG pages "Agent and Model Settings", "Checkpoints in AI AssistView" and "Chain of Thoughts".

## Agent Plans

`Planning` turns on the plan function. The model then keeps a plan through the built-in `update_plan` function. Set `Approval` to `true` to make the assistant wait until the user approves the first plan. When `Planning` is `null`, the provider's `Planning` option is used.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PlanChanged("onPlanChanged")
    .Render()
```

## Showing Plan Progress

`ShowPlanProgress` (default `true`) keeps the progress of the current plan visible above the prompt input. The `PlanChanged` event is raised when a plan is created, updated, approved, edited or rejected; `eventName` is `planUpdated` or `planDecision`. There is no public method to add a plan to a response; plans come from the assistant.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowPlanProgress(false)
    .Render()
```

## Checkpoints

`ShowCheckpoints` (default `false`) shows checkpoints in responses with a **Restore** action and enables the `/rewind` command in the prompt input. A checkpoint is recorded by a tool from `context.checkpoint(label, checkpointId)` while it runs. There is no public method to add a checkpoint from the host outside a tool.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowCheckpoints(true)
    .CheckpointRestore("onCheckpointRestore")
    .Render()
```

## Restoring a Checkpoint

`RestoreCheckpoint` restores a checkpoint of the open conversation by id and returns a `Promise<boolean>` that is `true` when restored. The `CheckpointRestore` event is raised before the restore; `args` contains `messageId`, `checkpointId`, `label` and `cancel`. Set `cancel` to keep the changes.

```javascript
function onCheckpointRestore(args) {
    // args.messageId, args.checkpointId, args.label; set args.cancel = true to keep the changes
}

assistObj.restoreCheckpoint('cp-1');
```

## Reviewing Proposed Changes

When the assistant proposes a change to a file, the response shows a diff card with the file path, the number of added and removed lines and the status. The card switches between **Unified** and **Split** views, collapses long runs of unchanged lines, and has a button that copies the new version. A change that needs a decision shows **Accept** and **Reject**; afterwards it shows **Accepted** or **Rejected**.

The `DiffDecision` event is raised when the user accepts or rejects a change. `args.payload` has `messageId`, `diffId`, `accepted` and `path`. Apply or discard the change in your application in this event.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .DiffDecision("onDiffDecision")
    .Render()
```

```javascript
function onDiffDecision(args) {
    if (args.payload.accepted) { applyChange(args.payload.path); }
}
```

## Tool-Call Controls

`ShowToolCalls` (default `true`) shows tool calls as cards in the response. `AllowToolArgumentEditing` (default `true`) lets users edit tool arguments before approval. For approval, see [Human-in-the-Loop Approval](human-in-the-loop-approval.md).

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowToolCalls(false)
    .AllowToolArgumentEditing(true)
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `Planning` | Property | `null` | Turns on the plan function (`update_plan`); `Approval` waits for the first plan. |
| `ShowPlanProgress` | Property (`bool`) | `true` | Shows plan progress above the prompt input. |
| `ShowCheckpoints` | Property (`bool`) | `false` | Shows checkpoints and the `/rewind` command. |
| `ShowToolCalls` | Property (`bool`) | `true` | Shows tool calls as cards. |
| `AllowToolArgumentEditing` | Property (`bool`) | `true` | Lets users edit tool arguments before approval. |
| `PlanChanged` | Event | — | Plan created, updated, approved, edited or rejected. |
| `CheckpointRestore` | Event | — | Fires before a checkpoint is restored; `cancel` keeps the changes. |
| `DiffDecision` | Event | — | User accepted or rejected a proposed change. |
| `restoreCheckpoint` | Method | — | Restores a checkpoint by id; returns `Promise<boolean>`. |

## Default Behavior

- Plan progress is shown; checkpoints are hidden.
- Tool calls are shown as cards.

## Edge Cases and Restrictions

- Checkpoints are created only by tools (`context.checkpoint`); the host cannot add one.
- Plans come from the assistant; the host cannot add a plan to a response.
- Quoting plan text is described in [Quote Selected Text](quote-selected-text.md).

## Limitations

- UG and source agree on names and defaults. The UG example for `CheckpointRestore` `args` is not given; the fields above are from the UG text.
- Names checked against `src/ai-assistview`: `planning`, `showPlanProgress`, `planChanged`, `showCheckpoints`, `restoreCheckpoint`, `checkpointRestore`, `diffDecision`, `showToolCalls`, `allowToolArgumentEditing`.
