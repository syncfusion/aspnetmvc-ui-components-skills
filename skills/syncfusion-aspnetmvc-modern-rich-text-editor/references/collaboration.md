# Collaboration: Comments, Track Changes, Version History and Real-Time Editing in ASP.NET MVC

The four review and collaboration features of the ASP.NET MVC Modern Rich Text Editor. None of them is part of `EditorExtension.Basic` or `EditorExtension.Standard`: each must be added to `.Extensions(...)` explicitly, and each has its own settings, toolbar items and a client API under `editor.ui.<feature>`.

## Table of Contents
- [Overview: which extension, settings and toolbar item](#overview-which-extension-settings-and-toolbar-item)
- [Comments](#comments)
- [Track Changes](#track-changes)
- [Version History](#version-history)
- [Real-Time Collaboration (Yjs)](#real-time-collaboration-yjs)
- [Combining collaboration with comments, track changes and version history](#combining-collaboration-with-comments-track-changes-and-version-history)
- [Use case: collaborative document editor](#use-case-collaborative-document-editor)
- [Common use cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

## Overview: which extension, settings and toolbar item

| Feature | Extension | Settings | Toolbar items | Client API |
|---|---|---|---|---|
| Comments | `EditorExtension.Comments` | `CommentSettings` | `AddComment`, `ViewComments` | `editor.ui.comment` |
| Track Changes | `EditorExtension.TrackChanges` | `TrackChangesSettings` | `TrackChanges` | `editor.ui.trackChanges` |
| Version History | `EditorExtension.VersionHistory` | `VersionHistorySettings` | `VersionHistory` | `editor.ui.versionHistory` |
| Real-time collaboration | `EditorExtension.Collaboration` | `CollaborationSettings` | none (collaborators bar appears above the toolbar) | none |

Rules that apply to all four:
- Add the extension AND the toolbar item. A preset never adds these items to the toolbar; the default toolbar does not contain them.
- `editor.ui.comment`, `editor.ui.trackChanges` and `editor.ui.versionHistory` are available when the matching extension is loaded. Check for them before use (`if (editor.ui.comment) { ... }`).
- Feature events (`CommentChange`, `ChangeRecorded`, `Created`, ...) are set INSIDE the settings lambda (for example `e.CommentChange("fn")`), not on the editor itself.
- Server-side lambda values (`User`, `DocumentId`, toolbar items) are rendered with the view. Objects that exist only in the browser (providers, Yjs objects, permission callbacks) are assigned in the `Created` event handler through `editor.<settings>.<property> = ...` followed by `editor.dataBind()`. **The exception is `VersionHistorySettings.Storage`**: the extension reads it while the editor renders, so it must be set in the helper at initial render (see [Version History](#version-history)). Never assign it in `Created` or any later event.
- In helper chains, write each `.Property(...)` right after the closing `)` of the previous call (`...).Extensions(...)`), not on a new line.
- A read-only or disabled editor refuses every comment change, does not resolve tracked changes, and refuses version changes (listing and viewing versions stays available).

Use the Modern Rich Text Editor theme stylesheet in `_Layout.cshtml`; it covers all editor UI, including the sidebar panels.

---

## Comments

Comments attach a thread to selected text. A thread has a first message and replies; it can be resolved and reopened. Commented text is highlighted; clicking it opens the thread. The Comments panel (sidebar) lists threads and filters them by status (open / resolved).

**Required:** `EditorExtension.Comments` + `CommentSettings.User`. Without `User`, every comment change is refused.

| Toolbar item | Action |
|---|---|
| `AddComment` | Opens the comment box for the selected text. Shortcut Ctrl + Alt + M (Cmd + Option + M on macOS) |
| `ViewComments` | Opens the Comments panel in the sidebar |

### CommentSettings

| Property | Type | Default | Description |
|---|---|---|---|
| `User` | object | `null` | Local user: `id`, `name`, optional `avatarUrl`, `color`. Required for any change. Only the author of a message can edit or delete it |
| `DocumentId` | string | `'default'` | Key the provider uses to load and save the threads of this document |
| `Provider` | provider object (client side) | `null` | Persistence provider. Without one, comments live only in the current editor session |
| `OrphanPolicy` | `'resolve'`, `'keep'` or `'delete'` | `'resolve'` | What happens when all commented text is deleted: `'resolve'` (thread moves to Resolved), `'keep'` (stays open without highlight), `'delete'` (thread deleted, `BeforeCommentDelete` raised first) |
| `CanPerform` | function `(action, actor) => boolean` (client side) | `null` | Permission hook. Return `false` to refuse |
| `CommentChange` | event | | After comment state changes |
| `BeforeCommentDelete` | event | | Before a thread is deleted (cancelable) |
| `CommentSyncStateChange` | event | | Provider load / failure / recovery state |

### Enable comments

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.commentSettingsUser = new { id = "u1", name = "Alex Morgan" };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "AddComment", "ViewComments" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => { e.User(ViewBag.commentSettingsUser); e.DocumentId("article-42"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Store comments in the browser: IndexedDbCommentProvider

`IndexedDbCommentProvider` is exposed by the editor script as `ej.richtexteditorui.IndexedDbCommentProvider`. The constructor takes a database name.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => { e.User(ViewBag.commentSettingsUser); e.DocumentId("article-42"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.commentSettings.provider = new ej.richtexteditorui.IndexedDbCommentProvider('my-app-comments');
        editor.dataBind();
    }
</script>
```

The view sets `ViewBag.commentSettingsUser = new { id = "u1", name = "Alex Morgan", color = "#2563EB" }` and the toolbar items as in the previous sample.

### Store comments on your server: custom CommentProvider

Implement the `CommentProvider` interface as a plain JavaScript object. Every method returns a promise.

| Member | Required | Description |
|---|---|---|
| `id` | Yes | Stable provider name |
| `loadThreads(documentId)` | Yes | Returns every thread of the document |
| `createThread(thread)` | Yes | Saves a new thread, returns the saved thread |
| `updateThread(thread, baseVersion?)` | Yes | Replaces a saved thread, returns it. `baseVersion` = version the editor last saw (conflict detection) |
| `deleteThread(threadId)` | Yes | Marks a thread deleted |
| `purgeThread(threadId)` | Yes | Removes a thread permanently |
| `subscribe(listener)` | Yes | Lets the provider push changes made elsewhere; returns an unsubscribe function |
| `connect(context)`, `disconnect()` | No | Open / close the connection. `context` has `documentId` and `user` |
| `createComment`, `updateComment`, `deleteComment` | No | Save a single reply. Without them, replies are saved through `updateThread` with the whole thread |

Note: the member signatures come from `@syncfusion/ej2-headless-editor`; the table follows the user guide.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => { e.User(ViewBag.commentSettingsUser); e.DocumentId("article-42"); e.CommentSyncStateChange("onCommentSyncStateChange"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Created("onCreated")
    .Render()

<script>
    var baseUrl = '/api/comments';

    function send(url, method, body) {
        return fetch(url, {
            method: method,
            credentials: 'same-origin',
            headers: { 'Content-Type': 'application/json' },
            body: body ? JSON.stringify(body) : undefined
        }).then(function (response) {
            if (!response.ok) {
                throw new Error('Comment request failed: ' + response.status);
            }
            return response.status === 204 ? undefined : response.json();
        });
    }

    var serverProvider = {
        id: 'server',
        loadThreads: function (documentId) {
            return send(baseUrl + '?documentId=' + encodeURIComponent(documentId), 'GET');
        },
        createThread: function (thread) { return send(baseUrl, 'POST', thread); },
        updateThread: function (thread) { return send(baseUrl + '/' + thread.id, 'PUT', thread); },
        deleteThread: function (threadId) { return send(baseUrl + '/' + threadId, 'DELETE'); },
        purgeThread: function (threadId) { return send(baseUrl + '/' + threadId + '?purge=true', 'DELETE'); },
        subscribe: function () { return function () { }; } // no server push in this sample
    };

    function onCommentSyncStateChange(args) {
        if (args.status === 'error') {
            console.warn('Comments not saved:', args.reason, args.error);
        }
    }

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.commentSettings.provider = serverProvider;
        editor.dataBind();
    }
</script>
```

Authenticate the endpoints on the server (cookie session plus anti-forgery or bearer validation); do not put secrets in the view.

When a provider call fails, the editor keeps the user's changes and raises `CommentSyncStateChange` with `status: 'error'`; `reason` is `'loadFailed'` (threads could not be loaded) or `'providerError'` (a change could not be saved). After the next successful save it reports `status: 'ready'` with `reason: 'providerRecovered'`.

### Control comment permissions (CanPerform)

`CanPerform` receives the action (`'create'`, `'edit'`, `'delete'`, `'resolve'` or `'reopen'`) and the acting user (`actor.id`). Return `false` to block the action. The comments engine passes `'create'` for every change except a thread delete, and `'delete'` for a thread delete, so treat the hook as two switches: "may change comments" (`'create'`) and "may delete threads" (`'delete'`). To make the whole feature view-only, also consider a read-only editor (which refuses every change).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => e.User(ViewBag.commentSettingsUser))
    .ToolbarSettings(e => e.Items(new string[] { "AddComment", "ViewComments" }))
    .Created("onCreated")
    .Render()

<script>
    var currentUser = { id: 'u1', name: 'Alex Morgan' };

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        // Viewers may comment and reply, but may not delete threads.
        editor.commentSettings.canPerform = function (action, actor) { return action !== 'delete'; };
        editor.dataBind();
    }
</script>
```

### Manage comments programmatically (editor.ui.comment)

Message content is a comment body: `{ format: 'text' | 'html', value: string }`.

| Method | Description |
|---|---|
| `getThreads(status?)` | Returns the threads, newest first. `status`: `'open'` or `'resolved'` |
| `addThread(content)` | Adds a thread on the current selection |
| `reply(threadId, content)` | Adds a reply |
| `editMessage(threadId, messageId, content)` | Edits a message (author only) |
| `deleteMessage(threadId, messageId)` | Deletes a message. Deleting the first message deletes the thread |
| `resolve(threadId)`, `reopen(threadId)` | Resolves / reopens a thread |
| `selectThread(threadId, setSelection = true)`, `unselectThread()` | Selects a thread (optionally moves the editor selection to its text) / clears it |

Comments are managed through `ui.comment`; the `commands()` builder is for editing commands.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button id="flag" type="button">Flag selection</button>
<button id="resolveAll" type="button">Resolve all</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => e.User(ViewBag.commentSettingsUser))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    document.getElementById('flag').addEventListener('click', function () {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.ui.comment.addThread({ format: 'text', value: 'Please check this figure.' });
    });

    document.getElementById('resolveAll').addEventListener('click', function () {
        var comment = document.getElementById('editor').ej2_instances[0].ui.comment;
        comment.getThreads('open').forEach(function (thread) { comment.resolve(thread.id); });
    });
</script>
```

### Comment events

Set inside `CommentSettings`.

| Event | Raised | Arguments |
|---|---|---|
| `CommentChange` | After a thread or reply is added, edited, deleted, resolved, reopened or selected, or threads load from the provider | `action` (e.g. `threadCreated`, `replyCreated`, `threadResolved`), `threadId?`, `messageId?`, `threads` (all visible, newest first), `activeThreadId`, `changes` |
| `BeforeCommentDelete` | Before a thread is deleted (by the user or by `OrphanPolicy` `'delete'`). Set `cancel = true` to keep it | `threadId`, `thread?`, `deleteReason` (`'user'` or `'orphanPolicy'`), `cancel` |
| `CommentSyncStateChange` | Provider starts / finishes loading, a call fails or recovers | `status`, `previousState`, `currentState`, `reason`, `threadId?`, `error?` |

Comment actions also run through the editor command pipeline, so the editor's `BeforeCommandExecute` / `CommandExecuted` events see these command names: `addComment`, `replyComment`, `editComment`, `deleteComment`, `deleteCommentThread`, `resolveComment`, `reopenComment`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => {
        e.User(ViewBag.commentSettingsUser);
        e.OrphanPolicy("delete");
        e.CommentChange("onCommentSettingsCommentChange");
        e.BeforeCommentDelete("onBeforeCommentDelete");
    })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .ToolbarSettings(e => e.Items(new string[] { "AddComment", "ViewComments" }))
    .Render()

<script>
    function onCommentSettingsCommentChange(args) {
        console.log(args.action, args.threadId, args.threads.length);
    }

    function onBeforeCommentDelete(args) {
        // Keep threads that already have replies.
        if (args.thread && args.thread.messages && args.thread.messages.length > 1) {
            args.cancel = true;
        }
    }

    function onBeforeCommandExecute(args) {
        if (args.command === 'deleteCommentThread' && !window.confirm('Delete this whole thread?')) {
            args.cancel = true;
        }
    }
</script>
```

Note: `thread.messages` is a field of the headless thread type (not defined in this package's source); verify the field name against your installed typings before relying on it.

### Comments pitfalls
- Nothing happens on **Add Comment**: `CommentSettings.User` is missing, the editor is read-only/disabled, or `canPerform` returned `false`.
- `AddComment` is disabled with no selection: select text first; `addThread()` also needs a selection.
- Comments disappear on reload: no `Provider` is set (session-only storage) and collaboration `Comments` is off.
- With collaboration `Comments` set to `true`, leave `Provider` unset; a provider takes precedence and comments are not shared through Yjs.

---

## Track Changes

Records insertions, deletions and formatting changes as suggestions with author and time; reviewers accept or reject (the UI calls it **Discard**) them. Changes are stored as marks/attributes inside the document itself, so they are saved with the document value.

**Required:** `EditorExtension.TrackChanges`. Set `TrackChangesSettings.User` (falls back to `CollaborationSettings.Cursor.user`). Recording is off until the user (or your code) turns it on.

| Toolbar item | Action |
|---|---|
| `TrackChanges` | Dropdown: **Track Changes** switch (Ctrl + Shift + Y / Cmd + Shift + Y), **Accept All Changes**, **Discard All Changes**, **Accept All Selected Suggestions**, **Discard All Selected Suggestions**, **View Changes** (opens the Changes panel in the sidebar) |

### TrackChangesSettings

| Property | Type | Default | Description |
|---|---|---|---|
| `User` | object (`id`, `name?`, `color?`, `avatarUrl?`) | `null` | Author stored on every change. Falls back to `CollaborationSettings.Cursor.user` |
| `CanResolve` | function `(change, action) => boolean` (client side; `action` is `'accept'` or `'reject'`) | `null` | Return `false` to refuse accepting/discarding a change. Can run many times per change: keep it fast |
| `NodeTypeChanges` | string array | `['paragraph', 'heading', 'blockquote', 'codeBlock']` | Block types that can change type as one tracked change (source and target must both be listed) |
| `TrackedAttributes` | string array | `null` | Block attributes whose changes are tracked; `null` = headless default list |
| `IgnoredMarks` | string array | `['commentThread']` | Marks never tracked as format changes |
| `ChangeRecorded` | event | | After a local edit is recorded |
| `ChangeResolving` | event | | Before accept/reject (cancelable) |
| `ChangeResolved` | event | | After accept/reject (including peers' decisions) |

`NodeTypeChanges`, `TrackedAttributes` and `IgnoredMarks` are read when the editor is created. Author names, avatars and colors can also come from `MentionSettings.DataSource` and the collaboration presence list.

### Enable track changes

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.trackChangesSettingsUser = new { id = "u1", name = "Alex Morgan", color = "#2563EB" };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "TrackChanges" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.TrackChanges })
    .TrackChangesSettings(e => e.User(ViewBag.trackChangesSettingsUser))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Start with recording on, and accept/reject programmatically (editor.ui.trackChanges)

Recording starts when you call `enableTrackChanges()`, for example in the `Created` event.

| Method | Description |
|---|---|
| `enableTrackChanges()`, `disableTrackChanges()` | Turns recording on/off. Pending changes are kept when off |
| `getTrackedChanges(filter?)` | Pending changes; filter `{ author?, type?, ids? }` |
| `acceptTrackedChanges(ids)`, `rejectTrackedChanges(ids)` | Accepts/rejects the listed changes in one step |
| `acceptAllTrackedChanges()`, `rejectAllTrackedChanges()` | Accepts/rejects every change |
| `acceptSelectedTrackedChanges()`, `rejectSelectedTrackedChanges()` | Changes in the selection, as one undo step |
| `showChangesPanel()`, `hideChangesPanel()` | Opens/closes the Changes panel |

Each tracked change has: `id`, `type` (`'insert'`, `'delete'`, `'replace'`, `'mark'`, `'attribute'` or `'structure'`), `author` (`id`, `name`, `color`, `avatarUrl?`, `unavailable?`), `capturedAt`, `description`, `text?`, `originalText?`, `from`, `to`, `canAccept`, `canReject`, `operation`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button id="acceptU2" type="button">Accept all from u2</button>
<button id="discardAll" type="button">Discard all</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.TrackChanges })
    .TrackChangesSettings(e => e.User(ViewBag.trackChangesSettingsUser))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        document.getElementById('editor').ej2_instances[0].ui.trackChanges.enableTrackChanges();
    }

    document.getElementById('acceptU2').addEventListener('click', function () {
        var tc = document.getElementById('editor').ej2_instances[0].ui.trackChanges;
        var ids = tc.getTrackedChanges({ author: 'u2' }).map(function (change) { return change.id; });
        tc.acceptTrackedChanges(ids);
    });

    document.getElementById('discardAll').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].ui.trackChanges.rejectAllTrackedChanges();
    });
</script>
```

The same operations are pipeline commands visible in `BeforeCommandExecute` / `CommandExecuted`: `trackChanges` (toggle), `enableTrackChanges`, `disableTrackChanges`, `acceptTrackedChanges`, `rejectTrackedChanges` (value `{ ids }`), `acceptAllTrackedChanges`, `rejectAllTrackedChanges`. Drive them through `ui.trackChanges`.

### Control who can resolve changes and handle events

| Event (inside `TrackChangesSettings`) | Raised | Arguments |
|---|---|---|
| `ChangeRecorded` | A local edit was recorded (not for peers, load, undo, redo) | `changes`, `author` |
| `ChangeResolving` | Before accept/reject. Set `cancel = true` to stop | `ids`, `all`, `action`, `changes`, `isInteracted`, `cancel` |
| `ChangeResolved` | After accept/reject (local or from peers) | `action`, `resolvedIds`, `failures` (`{ id, reason }` items), `droppedIds`, `isInteracted` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.TrackChanges })
    .TrackChangesSettings(e => {
        e.User(ViewBag.trackChangesSettingsUser);
        e.ChangeRecorded("onChangeRecorded");
        e.ChangeResolving("onChangeResolving");
        e.ChangeResolved("onChangeResolved");
    })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Created("onCreated")
    .Render()

<script>
    var currentUser = { id: 'u1', role: 'author' }; // 'author' or 'reviewer'

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        // Authors may only withdraw (reject) their own suggestions; reviewers may resolve anything.
        editor.trackChangesSettings.canResolve = function (change, action) {
            return currentUser.role === 'reviewer' || (action === 'reject' && change.author.id === currentUser.id);
        };
        editor.dataBind();
    }

    function onChangeRecorded(args) {
        console.log('recorded', args.changes.length, 'by', args.author);
    }

    function onChangeResolving(args) {
        if (args.all && !window.confirm(args.action + ' every change?')) {
            args.cancel = true;
        }
    }

    function onChangeResolved(args) {
        console.log(args.action, args.resolvedIds, args.failures);
    }
</script>
```

The view sets `ViewBag.trackChangesSettingsUser` and `ViewBag.toolbarSettingsItems` as in the enable sample.

### Track changes pitfalls
- Edits are not recorded: recording is off. Use the toolbar switch, Ctrl + Shift + Y, or `enableTrackChanges()`.
- A version cannot be restored while track changes is recording (`restoreVersion` resolves with `reason: 'tracking'`).
- Accept/Discard does nothing: `canResolve` returned `false`, or the editor is read-only/disabled.
- `NodeTypeChanges` / `TrackedAttributes` / `IgnoredMarks` are read when the editor is created; set them in the view.

---

## Version History

Saves snapshots (versions) of the document so users can view, compare, restore, rename, pin and delete them. A version saved by name is a "revision". A **storage is required**; without one the History panel shows that version history is not configured and nothing is saved.

**Required:** `EditorExtension.VersionHistory` + `VersionHistorySettings.Storage`.

**Storage must be configured at initial render.** The version history extension looks up `VersionHistorySettings.Storage` while the editor is being created, before the `Created` event fires. Setting `editor.versionHistorySettings.storage` in `Created` (or any later event) leaves the component in a broken state. Whenever `EditorExtension.VersionHistory` is loaded, pass the storage inside the `VersionHistorySettings` lambda as a raw JavaScript expression with `JRaw` (add `@using Newtonsoft.Json.Linq`):

```cshtml
.VersionHistorySettings(v => v.Storage(new JRaw("new ej.richtexteditorui.IndexedDbVersionHistoryStorage('my-app')")).DocumentId("article-42"))
```

Other settings that need browser objects (`CanPerform`, ...) may still be assigned in `Created`; `Storage` may not.

| Toolbar item | Action |
|---|---|
| `VersionHistory` | Opens the History panel. Dropdown: **Save current revision**, **Open version history** |

### Storages

The storage classes are exposed by the editor script under `ej.richtexteditorui`.

| Storage | Construction | Use |
|---|---|---|
| `IndexedDbVersionHistoryStorage` | `new ej.richtexteditorui.IndexedDbVersionHistoryStorage('my-app')` | Browser only. Use a shared storage with collaboration |
| `RemoteVersionHistoryStorage` | `new ej.richtexteditorui.RemoteVersionHistoryStorage({ baseUrl: '/api/history' })` | Your server |
| `OfflineQueueVersionHistoryStorage` | `new ej.richtexteditorui.OfflineQueueVersionHistoryStorage({ remote: new ej.richtexteditorui.RemoteVersionHistoryStorage({ ... }) })` | Queues saves while offline, sends them on reconnect |
| Custom | implement the `VersionHistoryStorage` interface | Any backend |

Note: the storage classes are defined in `@syncfusion/ej2-headless-editor`. `baseUrl` and `remote` are confirmed by the user guide; the product knowledge docs also show a `headers` option (a function such as `headers: function () { return { ... }; }` so a refreshed token is used) and a `replay()` method on the offline-queue storage. Verify these against your installed typings.

### VersionHistorySettings

| Property | Type | Default | Description |
|---|---|---|---|
| `Storage` | storage object (client side) | `null` | Where versions are stored. Required |
| `DocumentId` | string | `'default'` | Document whose history the storage serves. Same value for every collaborator |
| `User` | object (`id`, `name?`) | `null` | Creator of new versions. Falls back to `CollaborationSettings.Cursor.user`, then `CommentSettings.User` |
| `AutoSnapshot` | object | see below | Automatic versions |
| `Retention` | object | see below | Pruning of automatic (unpinned) versions |
| `BackupBeforeRestore` | boolean | `true` | Saves the current document as a version before a restore |
| `RefreshInterval` | number | `30000` | ms between storage checks while the panel is open; `0` = off. Not used with collaboration + shared storage |
| `CanPerform` | function `(action, version?) => boolean` (client side) | `null` | Permission hook. Actions: `'create'`, `'rename'`, `'protect'`, `'delete'`, `'restore'`, `'import'` |
| `Created`, `Restoring`, `Restored`, `Updated`, `Deleted`, `OperationFailed` | events | | See below |

`Storage`, `DocumentId`, `AutoSnapshot`, `Retention` and `BackupBeforeRestore` re-bind the extension when changed; `User`, `RefreshInterval` and `CanPerform` apply at once.

`AutoSnapshot`:

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | boolean | `true` | Save versions automatically after edits |
| `writer` | `'auto'` or `'off'` | `'auto'` | `'auto'`: the editor decides (in collaboration one elected client writes). `'off'`: never writes automatic versions or automatic prunes |
| `debounceMs` | number | `3000` | Quiet time after the last edit before saving |
| `maxIntervalMs` | number | `60000` | Longest time between automatic versions while editing continues; `0` turns this safety timer off |
| `isWriter` | function `() => boolean` | `null` | Overrides the writer election: return `true` when this client writes automatic versions |

`Retention`:

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | boolean | `false` | Delete old unpinned versions after automatic saves (all kept for an hour, then one per hour for a day, one per day for a week, one per week up to `maxAgeMs`) |
| `maxAgeMs` | number | `2592000000` (30 days) | Oldest unpinned version kept |
| `maxCount` | number | `null` | Most unpinned versions kept; `null` = no limit |

Pinned (named) versions are never pruned.

### Enable version history with auto snapshots and retention

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI
@using Newtonsoft.Json.Linq

@{
    ViewBag.versionHistorySettingsUser = new { id = "u1", name = "Alex Morgan" };
    ViewBag.versionHistorySettingsAutoSnapshot = new { debounceMs = 5000, maxIntervalMs = 120000 };
    ViewBag.versionHistorySettingsRetention = new { enable = true, maxCount = 50 };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "VersionHistory" };
}

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.VersionHistory }).VersionHistorySettings(e => { e.Storage(new JRaw("new ej.richtexteditorui.IndexedDbVersionHistoryStorage('my-app')")); e.DocumentId("article-42"); e.User(ViewBag.versionHistorySettingsUser); e.AutoSnapshot(ViewBag.versionHistorySettingsAutoSnapshot); e.Retention(ViewBag.versionHistorySettingsRetention); }).ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems)).Created("onCreated").Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.versionHistorySettings.canPerform = function (action) { return action !== 'delete'; };
        editor.dataBind();
    }
</script>
```

### Manage versions programmatically (editor.ui.versionHistory)

| Method | Returns | Description |
|---|---|---|
| `showPanel()`, `hidePanel()`, `togglePanel()` | `void` | History panel |
| `createVersion(options?)` (`{ name? }`) | `Promise` of the version | Saves a (named) version. If nothing changed since the last version, no new one is saved |
| `getVersions(query?)` (`{ limit?, offset?, namedOnly? }`) | `Promise` of a page (`items`, `total`) | Lists versions |
| `viewVersion(id)`, `closeVersionView()` | `Promise` / `void` | Opens/closes the read-only view of a version |
| `getVersionHtml(id)` | `Promise` of string or `null` | HTML of a version |
| `restoreVersion(id)` | `Promise` of a result (`applied`, `reason?`, `backupId?`) | Replaces the document in one undo step. `reason`: `'cancelled'`, `'conflict'`, `'denied'`, `'tracking'`, `'stale'` or `'failed'` |
| `renameVersion(id, name)` | `Promise` of the version | Rename |
| `setVersionPinned(id, pinned)` | `Promise` of the version | Pin/unpin (pinned versions survive retention) |
| `deleteVersions(ids)` | `Promise<void>` | Delete |
| `pruneVersions()` | `Promise` of `{ deletedIds }` | Applies retention now |
| `exportVersion(id)`, `importVersion(data)` | `Promise` | Move a version between documents/storages |
| `refresh()` | `Promise<void>` | Re-reads the list from storage |

A version has: `id`, `name`, `createdAt`, `updatedAt`, `createdBy?` (`id`, `name`, `avatarUrl?`, `color`), `source` (`'manual'`, `'auto'`, `'safety'`, `'backup'` or `'import'`), `pinned`, `canRestore`, `canRename`, `pending?`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI
@using Newtonsoft.Json.Linq

<button id="saveDraft" type="button">Save draft</button>
<button id="restoreNamed" type="button">Restore last named version</button>

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.VersionHistory }).VersionHistorySettings(v => v.Storage(new JRaw("new ej.richtexteditorui.IndexedDbVersionHistoryStorage('my-app')")).DocumentId("article-42")).ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems)).Render()

<script>
    document.getElementById('saveDraft').addEventListener('click', function () {
        var vh = document.getElementById('editor').ej2_instances[0].ui.versionHistory;
        vh.createVersion({ name: 'Draft ' + new Date().toLocaleString() }).then(function (version) {
            console.log('saved', version && version.id);
        });
    });

    document.getElementById('restoreNamed').addEventListener('click', function () {
        var vh = document.getElementById('editor').ej2_instances[0].ui.versionHistory;
        vh.getVersions({ limit: 1, namedOnly: true }).then(function (page) {
            if (page.items.length) {
                return vh.restoreVersion(page.items[0].id).then(function (result) {
                    if (!result.applied) {
                        console.warn('Restore refused:', result.reason);
                    }
                });
            }
        });
    });
</script>
```

### Version history events

Set inside `VersionHistorySettings`.

| Event | Raised | Arguments |
|---|---|---|
| `Created` | A version appears (saved here, or confirmed from a collaborator / the server) | `version`, `origin`, `isInteracted` |
| `Restoring` | Before this editor restores. Set `cancel = true` to stop | `id`, `version` (or `null`), `isInteracted`, `cancel` |
| `Restored` | After this editor restored | `version`, `backup?`, `isInteracted` |
| `Updated` | Renamed or pinned | `version`, `changes` (`'name'` and/or `'pinned'`), `origin`, `isInteracted` |
| `Deleted` | Deleted by a user or by retention | `ids`, `reason` (`'user'` or `'retention'`), `origin`, `isInteracted` |
| `OperationFailed` | An operation failed | `operation` (`'init'`, `'load'`, `'create'`, `'rename'`, `'protect'`, `'delete'`, `'prune'`, `'restore'`, `'import'`, `'export'`, `'view'` or `'autoSnapshot'`), `error` (`name`, `message`), `willRetry`, `id?` |

`origin` is `'local'` (this editor), `'peer'` (a collaborator) or `'storage'` (server push, without collaboration). The user guide also lists `'tab'` (another tab of the same browser); the source type is `'local' | 'peer' | 'storage'`, so verify `'tab'` against your installed version before depending on it.

A restore also runs the `restoreVersion` pipeline command (value `{ versionId }`), visible in `BeforeCommandExecute` / `CommandExecuted`.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.VersionHistory })
    .VersionHistorySettings(e => { e.Restoring("onRestoring"); e.OperationFailed("onOperationFailed"); })
    .Created("onCreated")
    .Render()

<script>
    function onRestoring(args) {
        if (!window.confirm('Restore this version?')) {
            args.cancel = true;
        }
    }

    function onOperationFailed(args) {
        console.error('history', args.operation, args.error.message, args.willRetry);
    }
</script>
```

### Version history pitfalls
- Panel says "not configured", or the editor breaks on render: `Storage` is missing or was assigned in `Created`. Set it in the `VersionHistorySettings` lambda with `JRaw`.
- "Save current revision" adds no row: nothing changed since the last version (the latest is selected instead).
- Restore refused with `reason: 'tracking'`: turn track changes recording off first.
- Collaboration + `IndexedDbVersionHistoryStorage`: version history turns itself off; `OperationFailed` with `operation: 'init'`, `willRetry: false`, `error.name: 'VersionHistoryConfigurationError'`. Use a shared storage and re-create the editor.

---

## Real-Time Collaboration (Yjs)

Several users edit the same document at once. The editor binds to a Yjs `Y.XmlFragment`; your page owns the `Y.Doc`, the network provider (such as `y-websocket`) and the server/persistence. The editor never imports Yjs itself: you pass your Yjs module as `Yjs`, so the editor, the doc, the awareness and the provider share one runtime.

**Required:** `EditorExtension.Collaboration` + `CollaborationSettings.Yjs` + `CollaborationSettings.Fragment`. Supported Yjs versions: `>=13.5.38 <14.0.0`.

```bash
npm install yjs y-websocket
```

The page needs `Y` (Yjs) and `WebsocketProvider` (y-websocket) as globals or bundled imports available to the view script. Load a single copy of Yjs.

### CollaborationSettings

Read when the extension is bound: set them in the `Created` handler before the first `dataBind()`; to change them later, re-create the editor.

| Property | Type | Default | Description |
|---|---|---|---|
| `Yjs` | Yjs module (client side) | `null` | Your Yjs module (`Y`). Required |
| `Fragment` | `Y.XmlFragment` (client side) | `null` | Shared fragment from the same Yjs. Required. It is the source of truth: the `Value` property is ignored while collaborating |
| `Awareness` | awareness object (client side) | `null` | Presence channel (`provider.awareness`). Needed for remote cursors and the collaborators bar |
| `Cursor` | object | `null` | `user` (local identity: `id`, `name`, `color`) published to peers, plus optional `render` / `selectionRender` functions for remote cursors and selections. Requires `Awareness`. Use your application's stable user ID as `id` |
| `AvatarPosition` | `'Left'`, `'Center'` or `'Right'` | `'Right'` | Alignment of the collaborators bar above the toolbar |
| `MaxVisibleUsers` | number | `3` | Avatars shown before the rest move into a `+N` menu |
| `Synced` | `Promise<void>` (client side) | `null` | Resolves after the provider's first sync. Comments and version history wait for it |
| `Comments` | boolean | `false` | Keep comment threads in the shared `Y.Doc` (needs `EditorExtension.Comments`). A `CommentSettings.Provider` takes precedence |

Every user of the same document must use the same server URL, room name and fragment name.

### Basic setup with y-websocket

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.collaborationSettingsCursor = new {
        user = new { id = "u1", name = "Alex Morgan", color = "#2563EB" }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Collaboration })
    .CollaborationSettings(e => e.Cursor(ViewBag.collaborationSettingsCursor))
    .Created("onCreated")
    .Render()

<script>
    var doc = new Y.Doc();

    var provider = new WebsocketProvider('wss://example.com/collab', 'article-42', doc);

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.collaborationSettings.yjs = Y;
        editor.collaborationSettings.fragment = doc.getXmlFragment('prosemirror');
        editor.collaborationSettings.awareness = provider.awareness;
        editor.collaborationSettings.synced = new Promise(function (resolve) { return provider.once('sync', function () { return resolve(); }); });
        editor.dataBind();
    }
</script>
```

### Per-document rooms (one room per view)

Render the room name and user from the server so each document gets its own `Y.Doc` and provider, and destroy them when the page unloads.

```cshtml
@model DocumentViewModel
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Collaboration })
    .CollaborationSettings(e => {
        e.Cursor(new { user = new { id = Model.UserId, name = Model.UserName, color = Model.UserColor } });
        e.AvatarPosition("Left");
        e.MaxVisibleUsers(5);
    })
    .Created("onCreated")
    .Render()

<script>
    var doc = new Y.Doc();
    var provider = new WebsocketProvider('wss://example.com/collab', '@Model.DocumentId', doc);

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.collaborationSettings.yjs = Y;
        editor.collaborationSettings.fragment = doc.getXmlFragment('prosemirror');
        editor.collaborationSettings.awareness = provider.awareness;
        editor.collaborationSettings.synced = new Promise(function (resolve) { provider.once('sync', function () { resolve(); }); });
        editor.dataBind();
    }

    window.addEventListener('beforeunload', function () {
        provider.destroy();
        doc.destroy();
    });
</script>
```

`DocumentViewModel` is your own view model with `DocumentId`, `UserId`, `UserName` and `UserColor`. Razor HTML-encodes `@Model.DocumentId` inside the string; use IDs made of letters, digits and dashes.

### Server side (y-websocket)

The provider needs a matching server; the user guide does not ship one. With `y-websocket` 1.x/2.x the package contains a server (`npx y-websocket`, configured with `HOST`/`PORT`, and `YPERSISTENCE=<dir>` for LevelDB persistence); newer releases moved the server into a separate package (`@y/websocket-server`). Check the version you install. Persistence matters: Yjs only syncs between connected users. Without server-side persistence the content, the comments (with `Comments` set to `true`) and the pending tracked changes are lost when the last user leaves.

### Remote cursors, collaborators bar, undo
- With `Awareness` + `Cursor`, each user's cursor and selection appear in that user's color with their name.
- With `Awareness`, a bar above the toolbar shows an avatar per user (picture, or initials in their color). The bar reads `name`, `color` and `avatarUrl` from the `user` field of each awareness state.
- Undo/redo affect only the local user's own edits.

### Initial content
`Value` is ignored while collaborating. Seed new documents on the server, or (pattern) after `Synced` resolves, if the fragment is empty, have one client insert the starting content:

```javascript
var seeded = provider.once('sync', function () {
    if (doc.getXmlFragment('prosemirror').length === 0) {
        document.getElementById('editor').ej2_instances[0]
            .commands().insertContent().content('<h1>Untitled</h1><p></p>').apply();
    }
});
```

Note: `Y.XmlFragment.length` is the Yjs API (not an editor API); two clients opening an empty room at the same moment can both seed it. Seeding on the server avoids that.

---

## Combining collaboration with comments, track changes and version history

Each feature keeps its standalone settings and gains collaborative behavior when `EditorExtension.Collaboration` is loaded.

| Feature | Synchronized through Yjs | Stored by | What you configure |
|---|---|---|---|
| Comments | Anchors (in content), threads, messages, status | The shared Yjs document only | `CollaborationSettings.Comments(true)`, no `CommentSettings.Provider`, Yjs server persistence |
| Track changes | Pending changes, as part of the content | The shared Yjs document, with the content | Nothing extra |
| Version history | Version list (metadata) only | Snapshots: your `VersionHistorySettings.Storage` | A shared storage (`RemoteVersionHistoryStorage`, optionally wrapped in `OfflineQueueVersionHistoryStorage`) |

Collaborative behavior to know:
- **Comments:** cannot be added or changed until `Synced` resolves. `OrphanPolicy` is applied only by the user who deleted the text. Undo reverses only the user's own thread creation/deletion (not replies, edits, status). `CanPerform` runs on each client: it is not a server-side check. Requires `crypto.getRandomValues`.
- **Track changes:** each client records only its own user's edits; the recording switch is per user (not shared). Accept/Discard applies for everyone; concurrent decisions settle to one result after a short delay. `ChangeRecorded` fires only for local edits; `ChangeResolved` also fires for peers' decisions. `CanResolve` is client-side only.
- **Version history:** waits for `Synced` before saving, listing or restoring. One elected client saves automatic versions (`autoSnapshot.writer: 'auto'`); named versions can be saved by anyone. Peers' versions raise `Created` with `origin: 'peer'`. A restore replaces the document for everyone. A snapshot queued offline is visible only to its author (marked pending) until it reaches the server. Author falls back to `CollaborationSettings.Cursor.user`.
- **All clients must load the same extensions.** If a client cannot represent content in the shared document, its editor becomes read-only and stops syncing (console warning).

---

## Use case: collaborative document editor

A Google-Docs-style editor: live co-editing with cursors and a presence bar, shared comment threads, suggestion mode, and a server-backed version history that works offline. One user identity feeds every feature.

**View (Index.cshtml)**

```cshtml
@model DocumentViewModel
@using Syncfusion.EJ2.RichTextEditorUI
@using Newtonsoft.Json.Linq

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Collaboration, EditorExtension.Comments, EditorExtension.TrackChanges, EditorExtension.VersionHistory }).ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems)).ReadOnly(Model.Role == "viewer").CollaborationSettings(e => { e.Cursor(ViewBag.identityCursor); e.Comments(true); }).CommentSettings(e => { e.User(ViewBag.identity); e.OrphanPolicy("resolve"); }).TrackChangesSettings(e => e.User(ViewBag.identity)).VersionHistorySettings(e => { e.Storage(new JRaw("new ej.richtexteditorui.OfflineQueueVersionHistoryStorage({ remote: new ej.richtexteditorui.RemoteVersionHistoryStorage({ baseUrl: '/api/history' }) })")); e.DocumentId(Model.DocumentId); e.Retention(ViewBag.retention); e.OperationFailed("onHistoryFailed"); }).Created("onCreated").Render()

<script>
    var role = '@Model.Role';   // 'editor', 'reviewer' or 'viewer'
    var doc = new Y.Doc();
    var provider = new WebsocketProvider('wss://example.com/collab', '@Model.DocumentId', doc);
    var synced = new Promise(function (resolve) { provider.once('sync', function () { resolve(); }); });

    function onHistoryFailed(args) {
        console.error('history', args.operation, args.error.message, args.willRetry);
    }

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];

        editor.collaborationSettings.yjs = Y;
        editor.collaborationSettings.fragment = doc.getXmlFragment('prosemirror');
        editor.collaborationSettings.awareness = provider.awareness;
        editor.collaborationSettings.synced = synced;            // comments: no provider, Yjs carries them

        editor.commentSettings.canPerform = function (action) {
            return role !== 'viewer' && (action !== 'delete' || role === 'reviewer');
        };

        editor.trackChangesSettings.canResolve = function () { return role === 'reviewer'; };

        editor.versionHistorySettings.canPerform = function (action) {
            return role !== 'viewer' && (action !== 'delete' || role === 'reviewer');
        };

        editor.dataBind();

        // Editors always suggest; reviewers edit directly.
        if (role === 'editor') {
            editor.ui.trackChanges.enableTrackChanges();
        }
    }

    window.addEventListener('beforeunload', function () {
        provider.destroy();
        doc.destroy();
    });
</script>
```

**Controller (HomeController.cs)**

```csharp
public class HomeController : Controller
{
    public ActionResult Index(string id)
    {
        // Load the signed-in user and the document from your own services.
        var model = new DocumentViewModel {
            DocumentId = id, UserId = "u1", UserName = "Alex Morgan", UserColor = "#2563EB", Role = "editor"
        };
        ViewBag.identity = new { id = model.UserId, name = model.UserName, color = model.UserColor };
        ViewBag.identityCursor = new { user = ViewBag.identity };
        ViewBag.retention = new { enable = true, maxCount = 200 };
        ViewBag.toolbarSettingsItems = new string[] {
            "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "Formats", "|",
            "AddComment", "ViewComments", "|", "TrackChanges", "VersionHistory"
        };
        return View(model);
    }
}
```

Checklist for this use case:
- Same `DocumentId` / room / fragment name / extension list on every client.
- Persist the Yjs document on the server (content + comments + tracked changes live there).
- Version snapshots go to `/api/history` (your backend), never IndexedDB, in collaborative mode.
- Permissions in `CanPerform` / `CanResolve` are UI-level only; enforce rights on your servers too (the role comes from the server, never from client input).

---

## Common use cases

| Requirement | How |
|---|---|
| Review mode: users suggest instead of editing directly | A read-only editor also refuses comments. Keep the editor editable, load `EditorExtension.TrackChanges` and call `enableTrackChanges()` in `Created` |
| Comments saved per document on your API | Custom comment provider + `CommentSettings.DocumentId` per document |
| Comments survive reload without a backend | `provider = new ej.richtexteditorui.IndexedDbCommentProvider('db-name')` |
| Delete thread when its text is deleted, but ask first | `OrphanPolicy("delete")` + `BeforeCommentDelete` (`args.cancel = true` to keep) |
| Badge with open comment count | `CommentChange` → `args.threads.filter(...)` or `ui.comment.getThreads('open').length` |
| Only reviewers can accept/discard suggestions | `canResolve` set in `Created` |
| Start in suggestion mode | `Created` handler calls `editor.ui.trackChanges.enableTrackChanges()` |
| Accept every change of one author | `getTrackedChanges({ author })` → `acceptTrackedChanges(ids)` |
| Block "Accept all" without confirmation | `ChangeResolving`: if `args.all`, confirm, else `args.cancel = true` |
| "Save version" button with a name | `ui.versionHistory.createVersion({ name })` |
| Keep only the latest 50 automatic versions | `Retention(new { enable = true, maxCount = 50 })` |
| Users may not delete versions | `versionHistorySettings.canPerform = function (a) { return a !== 'delete'; }` |
| Confirm before restore | `VersionHistorySettings.Restoring`: `args.cancel = true` to stop |
| Turn off automatic versions (manual revisions only) | `AutoSnapshot(new { enable = false })` |
| Only one specific client writes auto versions | `AutoSnapshot` `isWriter` function set in `Created`: `function () { return isPrimaryTab; }` |
| Live co-editing with presence | `EditorExtension.Collaboration` + `Yjs`, `Fragment`, `Awareness`, `Cursor` |
| Shared comments in co-editing | `CollaborationSettings.Comments(true)`, no `CommentSettings.Provider` |
| Version history in co-editing | `RemoteVersionHistoryStorage` (optionally in `OfflineQueueVersionHistoryStorage`), same `DocumentId` |

---

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `AddComment` / `TrackChanges` / `VersionHistory` not shown | Item not in the toolbar items, or the extension not in `.Extensions(...)` |
| `editor.ui.comment` is `undefined` | `EditorExtension.Comments` not loaded (same for `ui.trackChanges` / `ui.versionHistory`) |
| Comment changes refused | `CommentSettings.User` missing, editor read-only/disabled, or `canPerform` returned `false`; with collaboration, `Synced` not resolved |
| Version history panel "not configured" | `VersionHistorySettings.Storage` missing |
| Version history off in collaborative mode | Browser-only storage (`IndexedDbVersionHistoryStorage`); `OperationFailed` with `VersionHistoryConfigurationError`. Use a shared storage |
| Error names a missing Yjs member and the supported range | Installed Yjs outside `>=13.5.38 <14.0.0` |
| Error: fragment comes from another Yjs copy | Two Yjs copies loaded. Load a single copy and pass that module as `Yjs` |
| One client becomes read-only and stops syncing | Clients load different extensions. Load the same `.Extensions(...)` everywhere |
| Users do not see each other's edits | Different server URL / room / fragment name, or the provider cannot reach its server |
| No cursors / no collaborators bar | `Awareness` or `Cursor` not set |
| Comments cannot be added / versions not listed in collaboration | `Synced` has not resolved; check the provider connects and fires `sync` |
| Settings changes ignored | `CommentSettings` / `CollaborationSettings` / `NodeTypeChanges` etc. are read at bind time: set them in the view or the `Created` handler and re-create the editor to change them |
| Content set through `Value` ignored | While collaborating the Yjs fragment is the source of truth |
| Razor error in a script containing `@` | Write `@@` for a literal `@` in the view |

