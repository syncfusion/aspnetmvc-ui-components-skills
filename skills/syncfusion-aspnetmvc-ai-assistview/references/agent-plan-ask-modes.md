# Agent, Plan and Ask Modes — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling the Mode Button](#enabling-the-mode-button)
- [Selecting a Mode](#selecting-a-mode)
- [Adding Custom Agents](#adding-custom-agents)
- [Tracking Mode Changes](#tracking-mode-changes)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

---

## Overview

Agent modes let the user choose how the assistant handles a prompt. The mode button in the prompt input shows the built-in modes `Agent`, `Ask` and `Plan`, and any custom agents. Source: UG page "Agent and Model Settings in AI AssistView".

## Enabling the Mode Button

`AgentModeSettings.Enable` (default `false`) shows the mode button. When it is `false`, the button is hidden and the assistant keeps the default agent behavior; the plan function stays available in Agent and Plan.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AgentModeSettings(new AIAssistViewAgentModeSettings { Enable = true })
    .PromptRequest("onPromptRequest")
    .Render()
```

## Selecting a Mode

`AgentModeSettings.SelectedMode` is an `InteractionMode` value (`Agent` is the default, `Ask` or `Plan`) or the name of a custom agent. A custom agent name matches without regard to case; ids are not accepted.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AgentModeSettings(new AIAssistViewAgentModeSettings { Enable = true, SelectedMode = "Ask" })
    .Render()
```

## Adding Custom Agents

`AgentModeSettings.CustomAgents` fills the mode menu. Each item has `id`, `name`, `description`, `iconCss`, `tools` and `instructions`. The Agent mode icon is used when `iconCss` is empty, and an empty `tools` list means the agent has no tools. An agent named `Agent`, `Ask` or `Plan` replaces that built-in item.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AgentModeSettings(new AIAssistViewAgentModeSettings
    {
        Enable = true,
        CustomAgents = new List<object>
        {
            new { id = "reviewer", name = "Reviewer", description = "Reviews code", iconCss = "e-icons e-search", tools = new string[] { }, instructions = "Review the code and list issues." }
        }
    })
    .Render()
```

## Tracking Mode Changes

The `AgentModeChange` event is raised when the user selects a built-in mode or a custom agent. `args.payload` has `threadId`, `agentMode` and `agentId`; the built-in ids are `agent`, `ask` and `plan`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AgentModeChange("onAgentModeChange")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `AgentModeSettings.Enable` | Property (`bool`) | `false` | Shows the mode button. |
| `AgentModeSettings.SelectedMode` | Property (`string`) | `Agent` | `Agent`, `Ask`, `Plan` or a custom agent name. |
| `AgentModeSettings.CustomAgents` | Property (collection) | — | Custom agents in the mode menu. |
| `AgentModeChange` | Event | — | User selected a mode or custom agent. |
| `Planning` | Property | `null` | Plan function; see [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md). |

## Default Behavior

- The mode button is hidden and the assistant uses the default agent behavior.
- The selected mode is `Agent`.

## Edge Cases and Restrictions

- Custom agent names match without regard to case; ids are not accepted in `SelectedMode`.
- A custom agent named `Agent`, `Ask` or `Plan` replaces the built-in item.

## Best Practices

- Keep `Enable` off until your backend handles the modes you offer.
- Use `Ask` for read-only questions and `Plan` for multi-step work.

## Limitations

- The `AgentModeSettings` C# class and its property names are shown as in the UG; check them against the MVC wrapper.
- Names checked against `src/ai-assistview`: `agentModeSettings`, `agentModeChange`, `planning`.
