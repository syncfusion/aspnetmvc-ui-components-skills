# Quote Selected Text — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Quoting Selected Text](#quoting-selected-text)
- [Setting the Quote from Code](#setting-the-quote-from-code)
- [Sending the Quote](#sending-the-quote)
- [Using Quote Reply with Plans](#using-quote-reply-with-plans)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Limitations](#limitations)

---

## Overview

Users can quote part of a response in the prompt. The quote is kept apart from the prompt text and is sent with it. Source: UG page "Quote reply in AI AssistView". The Core and MVC UG both list this feature under quote reply.

## Quoting Selected Text

Select text in a response and use the quote option shown for the selection. The quote appears as a preview in the prompt input and can be removed before sending. Quotes longer than 800 characters are shortened and end with "…". The Alt+Q shortcut quotes the selected text.

## Setting the Quote from Code

`SetQuotedText` sets the quote in reply. Pass the text and, optionally, `SourceMessageId`, the id of the response the quote comes from, so that the quote links back to it. Passing `null` clears the quote.

```javascript
assistObj.setQuotedText('The selected sentence.', 'msg-12');
assistObj.setQuotedText(null);
```

## Sending the Quote

The quote is sent with the prompt. The `Quote` field of the `PromptRequest` event arguments holds the quoted text; it is not part of `Prompt`. The `MessageSend` event is raised when the prompt is sent.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PromptRequest("onPromptRequest")
    .MessageSend("onMessageSend")
    .Render()
```

```javascript
function onPromptRequest(args) {
    var quoted = args.quote;   // quoted text; not part of args.prompt
}
```

## Using Quote Reply with Plans

Quote reply works on the text of an assistant response, so a plan the assistant describes can be discussed by quoting the part of the response you want to change. The quote is sent with the next prompt. Interface elements such as buttons, tool cards and reasoning are left out of the quote. The plan card itself is not response text, so its steps are not quoted. See [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md).

## Properties, Events and Methods

| Name | Kind | Description |
|---|---|---|
| `SetQuotedText` / `setQuotedText` | Method | Sets the quote; `null` clears it. Optional `SourceMessageId`. |
| `PromptRequest` | Event | `Quote` argument holds the quoted text. |
| `MessageSend` | Event | Raised when the prompt is sent. |

## Limitations

- Quotes longer than 800 characters are shortened by the control; the UG gives no option to change the limit.
- Names checked against `src/ai-assistview`: `setQuotedText`, `messageSend`, `promptRequest`.
