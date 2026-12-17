# Auto and Bypass Modes — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling the Permission Mode Button](#enabling-the-permission-mode-button)
- [Mode Behavior](#mode-behavior)
- [Choosing a Mode in Code](#choosing-a-mode-in-code)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

---

## Overview

The permission mode menu sets how much the assistant may do without asking. This page covers the `Auto` and `Bypass` modes. Source: UG page "Permission Modes in AI AssistView".

## Enabling the Permission Mode Button

Set `EnablePermissionMode` (default `false`). The button shows the modes `Manual`, `Auto` and `Bypass`; the initial mode is `Manual`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnablePermissionMode(true)
    .Render()
```

## Mode Behavior

| Mode | Runs without asking | Asks before |
|---|---|---|
| `Manual` | Read actions | Write and destructive actions |
| `Auto` | Read and write actions | Destructive actions |
| `Bypass` | Read, write and destructive actions | Nothing |

## Choosing a Mode in Code

The UG does not document a public property or method that sets the mode from the host. The mode is chosen by the user in the permission mode menu. `Bypass` lets the assistant run destructive tools without asking, so enable it only where your tools are safe to run unattended.

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `EnablePermissionMode` | Property (`bool`) | `false` | Shows the permission mode button. |
| `ToolApproval` | Event | — | Fires after a decision on a tool call that needs approval. |

## Default Behavior

- The mode starts as `Manual`.
- Without `EnablePermissionMode`, the mode button is not shown.

## Edge Cases and Restrictions

- Tool approval decisions are reported through `ToolApproval`; see [Human-in-the-Loop Approval](human-in-the-loop-approval.md).

## Best Practices

- Keep `Manual` as the start mode for new assistants.
- Use `Auto` when write tools are safe and only destructive actions need a decision.
- Avoid `Bypass` for tools that delete data or call external systems.

## Limitations

- The UG describes the modes in the menu only; there is no documented host property for the initial mode other than the default `Manual`.
- Names checked against `src/ai-assistview`: `enablePermissionMode`, `toolApproval`.
