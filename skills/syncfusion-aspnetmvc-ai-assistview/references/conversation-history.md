# Conversation History — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing the History Panel](#showing-the-history-panel)
- [Conversation Methods](#conversation-methods)
- [Conversation Events](#conversation-events)
- [Storage](#storage)
- [Branching](#branching)
- [Providing Conversations](#providing-conversations)
- [Managing Conversations](#managing-conversations)
- [View Changes](#view-changes)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Limitations](#limitations)

---

## Overview

Conversation history keeps earlier conversations in a panel, so users can start, search, reopen, rename, pin, archive and delete them. Source: UG page "Conversation history and Split view in AI AssistView". Split view is in [Split View](split-view.md).

## Showing the History Panel

`ShowConversationHistory` (default `false`) shows the panel with new chat, search and the list of conversations. `ConversationHistory` holds earlier conversations; each item has `id`, `title`, `time`, `isPinned`, `isArchived` and `prompts`. `ActiveConversationId` is the id of the open conversation and is updated when the user opens another.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowConversationHistory(true)
    .ConversationHistory(new List<object>
    {
        new { id = "c1", title = "Release notes", time = "Today", isPinned = true, isArchived = false, prompts = new object[] { } }
    })
    .Created("onCreated")
    .Render()
```

## Conversation Methods

`CreateConversation` starts a new conversation and returns its id. `SelectConversation` opens a conversation by id. `DeleteConversation` deletes a conversation without asking and returns `true` when it existed; deleting the open conversation opens a new one. `DeleteAllConversations` deletes every conversation and its draft and opens a new one.

```javascript
var id = assistObj.createConversation();
assistObj.selectConversation(id);
assistObj.deleteConversation(id);
assistObj.deleteAllConversations();
```

## Conversation Events

`ConversationChanged` is raised when a conversation is created, selected, deleted, renamed, pinned or archived. `args.action` is `created`, `selected`, `deleted`, `renamed`, `pinned` or `archived`; pin and archive also set `args.isPinned` and `args.isArchived`. `ConversationSave` is raised when a conversation is stored; `args.conversation` is in the `conversationHistory` shape, ready to save to your database. `ConversationsCleared` is raised when the user deletes all conversations.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ConversationChanged("onConversationChanged")
    .ConversationSave("onConversationSave")
    .ConversationsCleared("onConversationsCleared")
    .Render()
```

## Storage

`ConversationStorage` sets where conversations are kept: `Memory` (cleared on reload), `LocalStorage` (kept in this browser) or `Auto` (same as `LocalStorage`, the default). `PersistenceAdapter` sets your own storage for conversations, drafts and preferences with the methods `loadThreads`, `saveThread`, `deleteThread`, `deleteAll`, `loadPreferences`, `savePreferences`, `loadDraft` and `saveDraft`. When it is set, `ConversationStorage` is ignored. Temporary chats are never passed to the adapter.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ConversationStorage("Memory")
    .Render()
```

## Branching

`AllowConversationBranching` (default `true`) lets users branch a conversation into a new one and list its branches. `ForkConversation` copies the open conversation up to a message (default: the latest) into a new conversation, opens it and returns its id, or `null` when it could not be branched. `GetBranches` returns the branches of the open conversation and `OpenBranchList` opens the list. The `ConversationForked` event arguments contain `sourceConversationId`, `messageId` and `conversationId`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AllowConversationBranching(true)
    .ConversationForked("onConversationForked")
    .Render()
```

## Providing Conversations

Set `ConversationHistory` to the earlier conversations. Set `ActiveConversationId` to the `id` of the conversation to open.

| Field | Description |
|---|---|
| `id` | Identifies the conversation. |
| `title` | The title shown in the list. |
| `time` | The time label of the conversation. |
| `isPinned` | Shows the conversation in the pinned group when `true`. |
| `isArchived` | Moves the conversation to the archived group when `true`. |
| `prompts` | The prompts and responses of the conversation. |

## Managing Conversations

Users manage conversations from the history panel and the conversation menu:

- Search chats finds conversations in the list.
- Rename edits the title of a conversation.
- Pin keeps a conversation in the pinned group; Unpin reverses it.
- Archive moves a conversation to the archived group; Unarchive reverses it. A toast offers **Undo** after archiving.
- Delete removes a conversation. A toast offers **Undo** after deleting.
- Delete all chats removes every conversation after confirmation.

These actions raise `ConversationChanged` with `args.action` set to `renamed`, `pinned`, `archived` or `deleted`. Deleting all conversations raises `ConversationsCleared`.

`AllowConversationExport` (set to `true` in the sample; default `true`) shows an export menu that copies the open conversation as Markdown or JSON. `ExportConversation` returns the same content as text for `md` or `json`. `AllowTemporaryChat` (default `true`) lets users start a temporary chat that is not saved to the history.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AllowConversationExport(true)
    .AllowTemporaryChat(true)
    .Render()
```

## View Changes

The `ViewChange` event is raised when another view is shown (the conversation, Skills & connectors or a custom view), with `activeView` and `previousView` in its arguments.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ViewChange("onViewChange")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `ShowConversationHistory` | Property (`bool`) | `false` | Shows the history panel. |
| `ConversationHistory` | Property (collection) | — | Earlier conversations. |
| `ActiveConversationId` | Property | — | Id of the open conversation. |
| `ConversationStorage` | Property (enum) | `Auto` | `Memory`, `LocalStorage` or `Auto`. |
| `PersistenceAdapter` | Property | — | Own storage; overrides `ConversationStorage`. |
| `AllowConversationBranching` | Property (`bool`) | `true` | Lets users branch conversations. |
| `AllowConversationExport` | Property (`bool`) | `true` | Shows the export menu. |
| `AllowTemporaryChat` | Property (`bool`) | `true` | Lets users start a temporary chat. |
| `ConversationChanged` | Event | — | Created, selected, deleted, renamed, pinned or archived. |
| `ConversationSave` | Event | — | Conversation stored; `args.conversation` for your database. |
| `ConversationsCleared` | Event | — | All conversations deleted. |
| `ConversationForked` | Event | — | Conversation branched. |
| `ViewChange` | Event | — | Another view shown. |
| `createConversation`, `selectConversation`, `deleteConversation`, `deleteAllConversations` | Methods | — | Conversation management. |
| `forkConversation`, `getBranches`, `openBranchList` | Methods | — | Branching. |
| `exportConversation` | Method | — | Returns the conversation as `md` or `json` text. |

## Default Behavior

- The history panel is hidden and conversations are stored in `LocalStorage` (`Auto`).
- Branching, export and temporary chat are enabled.

## Edge Cases and Restrictions

- `PersistenceAdapter` overrides `ConversationStorage`.
- Temporary chats are never passed to the persistence adapter.
- `DeleteConversation` does not ask for confirmation; the delete-all action does.

## Limitations

- `AllowConversationExport` and `AllowTemporaryChat` default to `true` in source; the UG sample sets both explicitly, and the snippet above does the same.
- The UG does not say which fields the `ConversationChanged` `args` carry beyond `action`, `isPinned` and `isArchived`.
- Names checked against `src/ai-assistview`: `showConversationHistory`, `conversationHistory`, `activeConversationId`, `createConversation`, `selectConversation`, `deleteConversation`, `deleteAllConversations`, `conversationChanged`, `conversationSave`, `conversationsCleared`, `persistenceAdapter`, `conversationStorage`, `allowConversationBranching`, `forkConversation`, `getBranches`, `openBranchList`, `conversationForked`, `allowConversationExport`, `exportConversation`, `allowTemporaryChat`, `viewChange`.
