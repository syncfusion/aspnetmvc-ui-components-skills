# Answer Feedback — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Feedback](#enabling-feedback)
- [Stored Feedback](#stored-feedback)
- [Responding to Feedback](#responding-to-feedback)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Limitations](#limitations)

---

## Overview

Response feedback lets users rate each response. The rating is kept on the prompt item and reported through an event. Source: UG page "Toolbar Items in AI AssistView" (section "Response feedback").

## Enabling Feedback

`EnableFeedback` (default `true`) shows like and dislike buttons on responses. A dislike lets the user pick reasons and add a comment.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableFeedback(true)
    .ResponseFeedback("onResponseFeedback")
    .Render()
```

## Stored Feedback

The rating is stored on the prompt item as `isResponseHelpful` (`true` for like, `false` for dislike), `feedbackReasons` (dislike only) and `feedbackComment`.

## Responding to Feedback

The `ResponseFeedback` event fires when the user rates a response. `args.eventName` is `feedback`; `args.payload` carries `messageId`, `threadId`, `value` (`positive`, `negative` or `null` when cleared), `reasons`, `reasonLabels` and `comment`.

```javascript
function onResponseFeedback(args) {
    if (args.payload.value === 'negative') { logFeedback(args.payload.comment); }
}
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `EnableFeedback` | Property (`bool`) | `true` | Shows like and dislike buttons on responses. |
| `ResponseFeedback` | Event | — | User rated a response; `args.payload` has `value`, `reasons`, `comment`. |

## Default Behavior

- Like and dislike buttons are shown on responses.

## Limitations

- The UG gives the `payload` fields; the snippet above reads only `value` and `comment`.
- Names checked against `src/ai-assistview`: `enableFeedback`, `responseFeedback`.
