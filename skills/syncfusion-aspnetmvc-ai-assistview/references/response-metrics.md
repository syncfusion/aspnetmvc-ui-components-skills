# Response Metrics — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing Response Metrics](#showing-response-metrics)
- [Reporting Usage and Timing](#reporting-usage-and-timing)
- [Response Details Dialog](#response-details-dialog)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

---

## Overview

Response metrics show how long an answer took and how many tokens it used. The `ShowResponseMetrics` property controls whether the response toolbar shows the metrics for each answer. The metrics come from the `timing` and `usage` values that your backend passes with the answer, through the `details` argument of `addPromptResponse`.

## Showing Response Metrics

`ShowResponseMetrics` is `true` by default. When an answer has timing or usage values, the response toolbar shows a button with its duration. Clicking the button opens the response details dialog.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowResponseMetrics(true)
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse({
                response: 'Answer text',
                usage: { inputTokens: 120, cachedInputTokens: 0, outputTokens: 80, reasoningTokens: 0 },
                timing: { durationMs: 1800, ttftMs: 400, streamMs: 1400 }
            });
        }, 1000);
    }
</script>
```

To hide the metrics, set `.ShowResponseMetrics(false)`. The answer is still shown; only the duration button and the details dialog are hidden.

## Reporting Usage and Timing

When your own backend answers, pass `usage` and `timing` in the `details` argument of `addPromptResponse` so the control can show metrics and count them in the conversation usage.

| Field | Type | Description |
|---|---|---|
| `usage.inputTokens` | `number` | Input tokens, including the cached ones. |
| `usage.cachedInputTokens` | `number` | Input tokens read from the provider's prompt cache. Part of `inputTokens`. |
| `usage.outputTokens` | `number` | Output tokens. |
| `usage.reasoningTokens` | `number` | Tokens used for reasoning. |
| `usage.toolCalls` | `number` | Optional. Number of tool calls. |
| `usage.estimated` | `boolean` | Optional. `true` when the counts are estimates. |
| `timing.durationMs` | `number` | Total duration of the response, in milliseconds. |
| `timing.ttftMs` | `number` | Time to the first token, in milliseconds. |
| `timing.streamMs` | `number` | Streaming time, in milliseconds. |
| `timing.waitMs` | `number` | Optional. Time the response waited for the user (approvals, questions, plans). |
| `status` | `'complete' \| 'stopped' \| 'error'` | How the response ended. |

## Response Details Dialog

The duration button opens a dialog titled **Response details**. It lists the duration, first-token time, speed and the token counts of the answer. An answer that has usage but no timing still opens the dialog, without a duration on the button. Answers with the `error` status do not show the button.

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `ShowResponseMetrics` | Property (`bool`) | `true` | Shows the duration button and the response details dialog under each answer. |
| `addPromptResponse` | Method | — | `details.usage` and `details.timing` provide the metrics. |

## Default Behavior

- `ShowResponseMetrics` is `true`: an answer with timing or usage shows the duration button.
- An answer with no timing and no usage shows no button.
- Answers with the `error` status show no button.

## Edge Cases and Restrictions

- With `ShowResponseMetrics(false)`, the metrics are not shown, but the usage is still counted in `getConversationUsage`.
- Without `timing`, the button shows the details icon and no duration.
- The metrics are shown only for answers that have `usage` or `timing`.

## Best Practices

- Pass `usage` from your backend, so that the token counts match what the provider reports.
- Pass `timing.waitMs` when the answer waits for user approvals, so that the duration is not inflated.
- Keep `ShowResponseMetrics` on for internal tools and turn it off for end users who do not need the figures.

## Limitations

- The metrics are provided by your backend; the control does not measure tokens itself.
- The dialog's labels and layout are the built-in ones; they are not configurable through a property.
