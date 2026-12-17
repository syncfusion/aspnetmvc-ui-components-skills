# Tool Activity Display — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing Tool Calls](#showing-tool-calls)
- [Running Tools Inside a Response](#running-tools-inside-a-response)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Limitations](#limitations)

---

## Overview

Tool calls made by the assistant are shown as cards inside the response. This page covers the display switch and running a tool from the host. Sources: UG page "Chain of Thoughts" (tool calls) and "Permission Modes".

## Showing Tool Calls

`ShowToolCalls` (default `true`) shows tool calls as cards in the response. When it is `false`, tool calls are hidden; calls that wait for approval stay visible.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowToolCalls(true)
    .Render()
```

## Running Tools Inside a Response

`ExecuteTool` runs a function of the `Tools` property inside the running response, from `PromptRequest`. A tool with `permission: 'ask'` shows an approval card; the user can approve or deny the call. `ToolApproval` is raised for approval decisions.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PromptRequest("onPromptRequest")
    .ToolApproval("onToolApproval")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `ShowToolCalls` | Property (`bool`) | `true` | Shows tool calls as cards. |
| `AllowToolArgumentEditing` | Property (`bool`) | `true` | Lets users edit tool arguments before approval. |
| `ToolApproval` | Event | — | Fires after an approval decision. |
| `executeTool` | Method | — | Runs a function of `Tools` inside the running response. |

## Default Behavior

- Tool calls are shown as cards.
- Calls that need approval show an approval card.

## Edge Cases and Restrictions

- Hiding tool calls does not hide calls that are waiting for approval.
- `executeTool` runs only inside a running response.

## Limitations

- The `Tools` property and `executeTool` are described on the Chain of Thoughts page in the UG; the MVC reference for them is in [Chain of Thoughts](chain-of-thoughts.md).
- Names checked against `src/ai-assistview`: `showToolCalls`, `allowToolArgumentEditing`, `toolApproval`. `executeTool` and `Tools` were not re-checked in this change.
