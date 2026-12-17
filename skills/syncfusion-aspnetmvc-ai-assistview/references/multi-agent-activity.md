# Multi-Agent Activity — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Defining Agents](#defining-agents)
- [Handing Off Between Agents](#handing-off-between-agents)
- [Tracking Agent Activity](#tracking-agent-activity)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

---

## Overview

Multi-agent responses can be produced by several agents that take turns. The view shows the name and badge of the agent behind each run, and a transfer note when the conversation moves to another agent. Source: UG page "Agent and Model Settings in AI AssistView".

## Defining Agents

`Agents` lists the agents of multi-agent responses. Each item has `id`, `name`, optional `description`, optional `glyph` (a two-letter badge; by default the first letters of the name) and optional `color`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .Agents(new List<object>
    {
        new { id = "research", name = "Research Agent", description = "Finds sources", glyph = "RA", color = "#2563eb" },
        new { id = "writer", name = "Writer Agent", description = "Drafts the answer", glyph = "WA", color = "#16a34a" }
    })
    .PromptRequest("onPromptRequest")
    .Render()
```

## Handing Off Between Agents

In the `PromptRequest` handler, `args.responseWriter` exposes `setResponseAgent` to set the agent shown for the response. It can also pass the response to another agent with an optional reason, which appears in a transfer note.

```javascript
function onPromptRequest(args) {
    args.responseWriter.setResponseAgent('research');
}
```

## Tracking Agent Activity

The `AgentActivity` event fires when an agent run starts or completes, or when control passes to another agent. `args.eventName` identifies the event; `args.payload` carries details such as `from`, `to` and `reason`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AgentActivity("onAgentActivity")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `Agents` | Property (collection) | — | Agents of multi-agent responses (`id`, `name`, `description`, `glyph`, `color`). |
| `AgentActivity` | Event | — | Agent run started, completed or handed off. |
| `setResponseAgent` | `args.responseWriter` method | — | Sets the agent shown for the response, with an optional handoff reason. |

## Default Behavior

- Without `Agents`, responses are shown without agent badges.
- The badge uses the first letters of the agent name when `glyph` is not set.

## Edge Cases and Restrictions

- `setResponseAgent` is available only inside the `PromptRequest` handler, through `args.responseWriter`.
- The transfer note shows the `reason` only when one is passed.

## Best Practices

- Give each agent a distinct `glyph` and `color` so users can tell the runs apart.
- Use `AgentActivity` to log hand-offs in your own logs.

## Limitations

- The UG page lists the `args.payload` fields as `from`, `to` and `reason`; the MVC snippets were translated from the UG tag-helper samples and were not run.
- Names checked against `src/ai-assistview`: `agents`, `agentActivity`. `setResponseAgent` is on the response writer, not on the component.
