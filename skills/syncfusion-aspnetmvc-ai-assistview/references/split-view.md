# Split View — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Opening Conversations Side by Side](#opening-conversations-side-by-side)
- [Pane Limit](#pane-limit)
- [Tracking View Changes](#tracking-view-changes)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Limitations](#limitations)

---

## Overview

Split view opens a second conversation beside the active one, so two chats can be read and continued side by side. It needs `ShowConversationHistory` and at least two conversations. Source: UG page "Conversation history and Split view in AI AssistView".

## Opening Conversations Side by Side

Set `ShowConversationHistory` (default `false`). In the history panel, the options menu of a conversation lists **Open in split view** when another conversation exists, the conversation is not already open in a pane and the pane limit is not reached. A conversation can also be dragged from the panel onto the chat area. When the limit is reached, the control shows the message "Split view is full".

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowConversationHistory(true)
    .Created("onCreated")
    .Render()
```

## Pane Limit

With a single pane, the chat keeps its plain layout. Opening a second conversation builds the split layout. At most 6 panes can be open at once; this limit is fixed and is not a property.

## Tracking View Changes

Use `CreateConversation`, `SelectConversation` and `ActiveConversationId` to work with the conversations that are shown. The `ViewChange` event is raised when another view is shown, with `activeView` and `previousView` in its arguments.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowConversationHistory(true)
    .ViewChange("onViewChange")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `ShowConversationHistory` | Property (`bool`) | `false` | Required for split view. |
| `ViewChange` | Event | — | Another view shown; `activeView`, `previousView`. |
| `ActiveConversationId` | Property | — | Id of the open conversation. |
| `createConversation`, `selectConversation` | Methods | — | Open or start conversations. |

## Default Behavior

- Split view is not used until a second conversation is opened from the history panel.

## Edge Cases and Restrictions

- Split view needs `ShowConversationHistory` and at least two conversations.
- The pane limit of 6 is fixed and is not configurable.

## Limitations

- The UG does not document a host property or method that opens a split pane; split view is opened from the history panel only.
- Names checked against `src/ai-assistview`: `showConversationHistory`, `viewChange`, `activeConversationId`, `createConversation`, `selectConversation`.
