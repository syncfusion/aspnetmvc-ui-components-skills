# Agent and Model Settings — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Model Picker](#model-picker)
- [Selecting the Model](#selecting-the-model)
- [Tracking Model Changes](#tracking-model-changes)
- [Context Window](#context-window)
- [Model Capabilities](#model-capabilities)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Limitations](#limitations)

---

## Overview

The model picker, the context window indicator and the model capabilities control which model answers a prompt and how the prompt input shows the size of the conversation. Agent modes, multi-agent activity and plans have their own references: [Agent, Plan and Ask Modes](agent-plan-ask-modes.md), [Multi-Agent Activity](multi-agent-activity.md) and [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md). Source: UG page "Agent and Model Settings in AI AssistView".

## Model Picker

The model picker lets users choose the model that answers their prompts. It is shown in the prompt input. The model selected when a prompt is sent answers that prompt.

`Models` sets the models offered in the picker. Each model has an `id`, a `name`, an optional `description`, a `reasoning` flag and a `contextWindow` in tokens. Optional `pricing` (`input`, `output` and `cachedInput` price per million tokens) is used for cost display and cost limits. `apiId` is the id sent to the provider, and `providerId` sends requests for the model to one entry of the `providers` property. When `models` is empty, the models of the provider are used.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .Models(new List<object>
    {
        new { id = "fast", name = "Fast", description = "Quick answers", reasoning = false, contextWindow = 128000 },
        new { id = "deep", name = "Deep", description = "Long reasoning", reasoning = true, contextWindow = 200000 }
    })
    .SelectedModel("fast")
    .ModelChange("onModelChange")
    .Render()
```

## Selecting the Model

`SelectedModel` holds the `id` of the selected model. It is updated when the user picks another model. Set it to choose the model that is selected when the control loads.

## Tracking Model Changes

The `ModelChange` event is raised when the model changes. `args.payload` has `model` (the model name) and `modelId`.

```javascript
function onModelChange(args) {
    console.log(args.payload.modelId);
}
```

## Context Window

`ContextWindowSettings` configures the indicator. `ContextWindowSettings.Enable` (default `true`) shows it in the prompt input.

The size of the context window comes from the `contextWindow` field of the selected model. `ContextWindowSettings.DefaultContextWindow` (default `128000`) sets the size in tokens for models without it.

| Option | Default | Description |
|---|---|---|
| `WarningThreshold` | `0.7` | Share of the context window (0 to 1) from which the indicator warns that the chat is getting long. |
| `NearFullThreshold` | `0.9` | Share of the context window (0 to 1) from which the chat counts as almost full. |

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ContextWindowSettings(new AIAssistViewContextWindowSettings
    {
        Enable = true,
        DefaultContextWindow = 128000,
        WarningThreshold = 0.7,
        NearFullThreshold = 0.9
    })
    .Render()
```

## Model Capabilities

These properties change what the model can do. Each one overrides the same-named option of the provider when it is set; `null` uses the provider's option.

| Property | Default | Description |
|---|---|---|
| `ReasoningEffort` | `null` | Reasoning effort of reasoning models: `minimal`, `low`, `medium` or `high`. |
| `ShowReasoning` | `true` | Shows the reasoning summary of the model above the answer. |
| `WebSearch` | `null` | Lets the model search the web. Answers cite their sources. |
| `ImageGeneration` | `null` | Lets the model create images. An object is sent as the tool's own settings. |
| `MaxTokens` | `null` | Maximum number of output tokens sent to the model. |
| `MaxToolRounds` | `null` | Maximum number of tool-call rounds per answer. The provider's value is used when `null` (default 6). |
| `TopK` | `null` | Top-K sampling value, used by the Chrome AI provider only. |

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ReasoningEffort("low")
    .ShowReasoning(true)
    .MaxTokens(1024)
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `Models` | Property (collection) | — | Models offered in the picker. |
| `SelectedModel` | Property | — | Id of the selected model. |
| `ModelChange` | Event | — | Model changed; `payload.model`, `payload.modelId`. |
| `ContextWindowSettings` | Property (object) | see above | Context window indicator. |
| `ReasoningEffort`, `ShowReasoning`, `WebSearch`, `ImageGeneration`, `MaxTokens`, `MaxToolRounds`, `TopK` | Properties | `null` or `true` | Model capabilities. |

## Limitations

- Snippets are HtmlHelper style and were translated from the UG tag-helper samples; they were not run.
- The C# class names (`AIAssistViewContextWindowSettings`) follow the pattern used by the other MVC references; check them against the MVC wrapper.
- Names checked against `src/ai-assistview`: `models`, `selectedModel`, `modelChange`, `contextWindowSettings`, `reasoningEffort`, `showReasoning`, `webSearch`, `imageGeneration`, `maxTokens`, `maxToolRounds`, `topK`.
