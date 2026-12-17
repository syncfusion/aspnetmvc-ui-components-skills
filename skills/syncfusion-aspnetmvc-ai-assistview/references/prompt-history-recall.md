# Prompt History Recall — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Recalling Previous Prompts](#recalling-previous-prompts)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Limitations](#limitations)

---

## Overview

Users can recall earlier prompts of the conversation from the prompt input with the keyboard. There is no property to turn recall on or off. Source: UG page "Assist View in AI AssistView" (section "Recall previous prompts").

## Recalling Previous Prompts

Press Up or Down in the prompt input, without Shift, Alt, Ctrl or Meta, to recall earlier prompts of the conversation, newest first and without duplicates.

- Up recalls a prompt when the input is empty, or while recalling when the caret is at the start of the input.
- Down moves to the next prompt when the caret is at the end of a recalled prompt. Going past the newest one restores the draft you were typing.
- Typing ends recall.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PromptRequest("onPromptRequest")
    .Render()
```

## Properties, Events and Methods

No property, event or method controls recall. The prompts it uses are the prompts of the open conversation, which `PromptRequest` receives when they are sent.

## Default Behavior

- Recall is active in the prompt input for every conversation.

## Edge Cases and Restrictions

- Recall uses the prompts of the open conversation only.
- Modifier keys (Shift, Alt, Ctrl, Meta) with Up or Down do not start recall.

## Limitations

- The UG gives no property to disable recall.
