# Smart Auto-Scroll — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Auto-Scroll Behavior](#auto-scroll-behavior)
- [Scroll to Bottom](#scroll-to-bottom)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Limitations](#limitations)

---

## Overview

The view follows a streaming response and stops following when the user scrolls up. A floating button brings the user back to the latest message. Source: UG page "Assist View in AI AssistView" (sections "Enable scroll to bottom icon" and "Auto-scroll and scroll to bottom").

## Auto-Scroll Behavior

The view follows a streaming response and pauses following when the user scrolls up, for example with the mouse wheel, touch, or the Up, Page Up and Home keys.

## Scroll to Bottom

`EnableScrollToBottom` (default `true`) shows the scroll-to-bottom button when the user scrolls away from the bottom. Clicking it smoothly scrolls to the latest response. The `ScrollToBottom` method scrolls to the latest message.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableScrollToBottom(true)
    .Render()
```

```javascript
assistObj.scrollToBottom();
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `EnableScrollToBottom` | Property (`bool`) | `true` | Shows the scroll-to-bottom button. |
| `ScrollToBottom` | Method | — | Scrolls to the latest message. |

## Default Behavior

- Auto-scroll follows a streaming response until the user scrolls up.
- The scroll-to-bottom button is shown.

## Limitations

- The UG gives no property to change the scroll threshold.
- Names checked against `src/ai-assistview`: `enableScrollToBottom`, `scrollToBottom`.
