# Human-in-the-Loop Approval — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Permission Mode Button](#permission-mode-button)
- [Tool Approval](#tool-approval)
- [Editing Tool Arguments](#editing-tool-arguments)
- [Clarifying Questions](#clarifying-questions)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

---

## Overview

Permission modes keep the user in control while the assistant acts. The assistant can ask the user for input, and the user decides when a tool may run and whether its arguments can be changed first. Source: UG page "Permission Modes in AI AssistView".

## Permission Mode Button

`EnablePermissionMode` (default `false`) shows the permission mode button at the right end of the disclaimer row. The menu offers `Manual`, `Auto` and `Bypass`. The initial mode is `Manual`. See [Auto and Bypass Modes](auto-bypass-modes.md) for what each mode does.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnablePermissionMode(true)
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

## Tool Approval

When a response requests approval for a tool call, an approval card shows the proposed action. The `ToolApproval` event fires after the user decides. `args.eventName` is `toolApproval`; `args.payload` carries `toolName`, `server`, `toolCallId`, `decision` (`allow once`, `always allow` or `denied`), `edited`, `args` and `reason`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnablePermissionMode(true)
    .ToolApproval("onToolApproval")
    .Render()
```

```javascript
function onToolApproval(args) {
    console.log(args.payload.toolName, args.payload.decision);
}
```

## Editing Tool Arguments

`AllowToolArgumentEditing` (default `true`) lets the user edit the arguments of a tool call before approving it. The approved `args` are sent back to the running response.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AllowToolArgumentEditing(false)
    .Render()
```

## Clarifying Questions

`AskUser` (default `null`) lets the model ask the user a clarifying question. When it is `null`, the provider option `askUser` is used. The `QuestionAnswered` event fires when the user answers or skips a question; `args.payload` carries `questionId`, `selected`, `labels`, `text` and `skipped`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .QuestionAnswered("onQuestionAnswered")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `EnablePermissionMode` | Property (`bool`) | `false` | Shows the permission mode button. |
| `AllowToolArgumentEditing` | Property (`bool`) | `true` | Lets the user edit tool arguments before approval. |
| `AskUser` | Property | `null` | Clarifying question support; `null` uses the provider option. |
| `ToolApproval` | Event | — | Fires after the user decides on a tool call. |
| `QuestionAnswered` | Event | — | Fires when the user answers or skips a clarifying question. |

## Default Behavior

- The permission mode button is hidden and tool calls run without the mode menu.
- Tool argument editing is allowed when an approval card is shown.
- Clarifying questions follow the provider `askUser` option.

## Edge Cases and Restrictions

- The permission mode decides when approval is requested; the approval card itself does not change the mode.
- When `AskUser` is `null`, the provider option `askUser` decides.
- Tool approval applies to tool calls in the running response; it does not apply to checkpoints or diffs (see [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md)).

## Best Practices

- Enable `EnablePermissionMode` for assistants that run write or destructive tools.
- Read `args.payload.args` in `ToolApproval` before you run the action in your application.
- Turn off `AllowToolArgumentEditing` when the arguments must not be changed by the user.

## Limitations

- Source of truth is the UG page "Permission Modes". Names were checked against `src/ai-assistview`: `enablePermissionMode`, `allowToolArgumentEditing`, `askUser`, `toolApproval`, `questionAnswered` exist.
- The UG page is the only source for the `payload` fields of `ToolApproval` and `QuestionAnswered`.
- Snippets are HtmlHelper style and were translated from the UG tag-helper samples; they were not run.
