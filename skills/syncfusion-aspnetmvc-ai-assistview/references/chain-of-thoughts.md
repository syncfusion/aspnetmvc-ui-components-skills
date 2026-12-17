# Chain of Thought and Reasoning — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Reasoning Overview](#reasoning-overview)
- [Enable Reasoning in the View](#enable-reasoning-in-the-view)
  - [Reasoning Properties](#reasoning-properties)
- [Show a Reasoning Summary with a Response](#show-a-reasoning-summary-with-a-response)
  - [Reasoning Details in addPromptResponse](#reasoning-details-in-addpromptresponse)
  - [ReasoningPart Shape](#reasoningpart-shape)
- [Events and Methods](#events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

---

## Reasoning Overview

The AI AssistView can show the model's reasoning summary above its answer, and it can ask the model to think before it answers. Reasoning is controlled by three component properties and by the reasoning fields of the prompt and response model:

| Property / Field | Type | Description |
|---|---|---|
| `ShowReasoning` | bool | Shows the reasoning summary above the answer. Default `true`. |
| `Reasoning` | bool or int | `true` or a token budget. Makes the model think before answering. Overrides the provider option `reasoning`. Default `null` (uses the provider option). |
| `ReasoningEffort` | string | Effort of reasoning models: `minimal`, `low`, `medium` or `high`. Overrides the OpenAI provider option `reasoningEffort`. Default `null`. |
| `reasoning` (Prompt model) | string | Markdown reasoning summary of a response. |
| `reasoningDuration` (Prompt model) | number | How long the model reasoned, in milliseconds. |

The reasoning of a response is stored as a `ReasoningPart` (`type: 'reasoning'`) in the message parts. It has `text`, `done`, and optional `durationMs` and `startedAt`.

---

## Enable Reasoning in the View

Set the reasoning properties with the `Html.EJS().AIAssistView` fluent API. The example uses a server-side prompt list and a client-side prompt request handler.

```razor
@using Syncfusion.EJ2.InteractiveChat
@using Syncfusion.EJ2

@Html.EJS().AIAssistView("aiAssistView")
    .ShowReasoning(true)
    .Reasoning(2048)
    .ReasoningEffort("medium")
    .EnableStreaming(true)
    .PromptRequest("onPromptRequest")
    .Render()

<script>
    var aiAssistViewInst = null;

    window.onload = function () {
        aiAssistViewInst = ej.base.getComponent(document.getElementById('aiAssistView'), 'aiassistview');
    };

    function onPromptRequest(args) {
        // The provider streams the answer; pass the reasoning summary with the final update.
        aiAssistViewInst.addPromptResponse(
            { response: '**Answer:** The water cycle moves water between the surface and the atmosphere.' },
            true,
            { reasoning: 'Identified the request as a water cycle explanation. Summarized the key steps.', reasoningDurationMs: 1800 }
        );
    }
</script>
```

> **Note:** `Reasoning(2048)` sets a token budget. Use `Reasoning(true)` to let the model decide. Both override the provider option `reasoning`.

### Reasoning Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `ShowReasoning` | bool | `true` | Shows the reasoning summary above the answer. |
| `Reasoning` | bool or int | `null` | `true` or a token budget. Overrides the provider option `reasoning`. |
| `ReasoningEffort` | string | `null` | `minimal`, `low`, `medium` or `high`. Overrides the OpenAI option `reasoningEffort`. |

---

## Show a Reasoning Summary with a Response

### Reasoning Details in addPromptResponse

Pass the reasoning summary in the `details` argument of `addPromptResponse(response, isFinalUpdate, details)`:

| Detail | Type | Description |
|---|---|---|
| `reasoning` | string | Markdown reasoning summary. |
| `reasoningDurationMs` | number | How long the model reasoned, in milliseconds. |

```javascript
aiAssistViewInst.addPromptResponse(
    { response: 'Here is the plan for the dashboard.' },
    true,
    {
        reasoning: 'Analyzed the requirements. Selected the layout and chart types.',
        reasoningDurationMs: 2400
    }
);
```

### ReasoningPart Shape

A reasoning part in a message has this shape. It is set by the component; you read it, you do not build it:

```typescript
interface ReasoningPart { type: 'reasoning'; text: string; done: boolean; durationMs?: number; startedAt?: number; }
```

---

## Events and Methods

| Name | Kind | Description |
|---|---|---|
| `ShowReasoning` | Property | Shows or hides the reasoning summary above the answer. |
| `Reasoning` | Property | `true` or a token budget for thinking before the answer. |
| `ReasoningEffort` | Property | Reasoning effort of reasoning models. |
| `PromptRequest` | Event | Fires when the user sends a prompt. Use it to call the model and add the response. |
| `ResponseComplete` | Event | Fires when a response finishes. |
| `addPromptResponse(response, isFinalUpdate, details)` | Method | Adds or updates the response. `details` takes `reasoning` and `reasoningDurationMs`. |

---

## Default Behavior

- `ShowReasoning` is `true`, so a reasoning summary is shown above the answer when the response has one.
- `Reasoning` and `ReasoningEffort` are `null`, so the provider options decide.
- A response without `reasoning` in its details shows no reasoning summary.

---

## Edge Cases and Restrictions

- `Reasoning` and `ReasoningEffort` override the provider options only when set. `null` uses the provider option.
- `reasoningDurationMs` is optional. When it is omitted, the component measures the reasoning time itself.
- Reasoning is shown only for responses that carry a reasoning summary. Hiding it with `ShowReasoning(false)` keeps the answer and hides the summary.
- Not every provider supports reasoning. The `Reasoning` and `ReasoningEffort` values apply only to providers that accept them.

---

## Best Practices

- Keep the reasoning summary short and in Markdown. It is a summary, not the full chain of thought.
- Send `reasoningDurationMs` with the final update so the duration shown matches the real time.
- Use a token budget in `Reasoning` for cost control. Use `Reasoning(true)` when the model should decide.
- Set `ShowReasoning(false)` when the summary should not be visible to end users.

---

## Limitations

- The Syncfusion user guide describes a blocks-based reasoning API with thinking blocks, timeline steps, and context items. The ASP.NET MVC source in `src/ai-assistview` does not declare that API, so this skill follows the source. Do not use the block form of `addPromptResponse`, and do not use thinking block templates.
- The reasoning summary is provided by the model provider. The component displays it but does not generate it.
- Reasoning support depends on the model and the provider.
