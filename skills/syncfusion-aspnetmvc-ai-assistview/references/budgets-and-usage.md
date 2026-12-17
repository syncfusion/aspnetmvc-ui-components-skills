# Budgets and Usage — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Setting Limits](#setting-limits)
- [Tracking Budget Events](#tracking-budget-events)
- [Reading Conversation Usage](#reading-conversation-usage)
- [Showing Response Metrics](#showing-response-metrics)
- [Reporting Usage and Timing](#reporting-usage-and-timing)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Limitations](#limitations)

---

## Overview

Budgets set limits on the tokens and cost the assistant can use. Users see a warning before a limit is reached. Usage shows how many tokens and how much cost a conversation has used. Source: UG page "Budgets and usage in AI AssistView".

## Setting Limits

`BudgetSettings` sets the limits. A limit of `0` is not enforced.

| Option | Default | Description |
|---|---|---|
| `MaxResponseTokens` | `0` | Output plus reasoning tokens of one response. The response stops when it reaches this value. |
| `MaxResponseCost` | `0` | Cost of one response. The response stops when it reaches this value. |
| `MaxConversationTokens` | `0` | Tokens of a conversation. Sending is blocked when it reaches this value. |
| `MaxConversationCost` | `0` | Cost of a conversation. Sending is blocked when it reaches this value. |
| `WarnAt` | `0.8` | Share (0 to 1) of a limit at which a warning is shown. |
| `Currency` | `$` | Currency symbol shown with costs. |

Costs need the `pricing` field on the models set in `Models`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .BudgetSettings(new AIAssistViewBudgetSettings
    {
        MaxResponseTokens = 2000,
        MaxConversationCost = 5,
        WarnAt = 0.8,
        Currency = "$"
    })
    .BudgetExceeded("onBudgetExceeded")
    .Render()
```

## Tracking Budget Events

The `BudgetExceeded` event is raised when a token or cost limit is reached. `args.payload` has `scope` (`response` or `conversation`), `kind`, `used` and `limit`.

```javascript
function onBudgetExceeded(args) {
    console.log(args.payload.scope, args.payload.used, args.payload.limit);
}
```

## Reading Conversation Usage

The `getConversationUsage` method returns the usage of the open conversation as `inputTokens`, `outputTokens`, `totalTokens`, `cost` and `responses`. `cost` is `null` when a model of the conversation has no pricing.

```javascript
var usage = assistObj.getConversationUsage();
```

## Showing Response Metrics

`ShowResponseMetrics` (default `true`) shows the duration and token usage under each response.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowResponseMetrics(true)
    .Render()
```

## Reporting Usage and Timing

When your own backend answers, pass `usage` and `timing` in the `details` argument of `addPromptResponse` so the control can show metrics and count them in the conversation usage. `usage` has `inputTokens`, `cachedInputTokens`, `outputTokens` and `reasoningTokens`, and optionally `toolCalls` and `estimated`. `timing` has `durationMs`, `ttftMs` and `streamMs`, and optionally `waitMs`.

```javascript
assistObj.addPromptResponse({
    response: answerText,
    usage: { inputTokens: 120, cachedInputTokens: 0, outputTokens: 80, reasoningTokens: 0 },
    timing: { durationMs: 1800, ttftMs: 400, streamMs: 1400 }
});
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `BudgetSettings` | Property (object) | limits `0` | Token and cost limits. |
| `ShowResponseMetrics` | Property (`bool`) | `true` | Shows duration and tokens under each response. |
| `BudgetExceeded` | Event | — | Limit reached; `payload.scope`, `kind`, `used`, `limit`. |
| `getConversationUsage` | Method | — | Returns the usage of the open conversation. |

## Default Behavior

- Limits of `0` are not enforced.
- `WarnAt` is `0.8` and `Currency` is `$`.

## Limitations

- The UG page does not state a default for `ShowResponseMetrics`; `true` is taken from source.
- Names checked against `src/ai-assistview`: `budgetSettings`, `budgetExceeded`, `getConversationUsage`, `showResponseMetrics`. The `usage` and `timing` fields of `addPromptResponse` were not re-checked in source for this change.
