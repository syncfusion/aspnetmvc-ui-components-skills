# Events

Every public event of the ASP.NET MVC Modern Rich Text Editor (`Html.EJS().RichTextEditorUI`), its argument type, every argument field, whether it can be canceled, and when it fires. Events are set as helper methods on the component (component-level events) or inside a settings lambda (settings-level events, such as `ToolbarSettings(e => e.ItemClicked("fn"))`).

Command hooks are `BeforeCommandExecute` / `CommandExecuted`. Uploads use `BeforeFileUpload` / `FileUploading` / `FileUploadSuccess` / `FileUploadFailed` / `FileRemoving` for image, video and audio alike (branch on `args.source`).

## Table of Contents
- [Wiring events in MVC](#wiring-events-in-mvc)
- [Quick reference](#quick-reference)
- [Command lifecycle: beforeCommandExecute and commandExecuted](#command-lifecycle-beforecommandexecute-and-commandexecuted)
- [Command names reported in the event args](#command-names-reported-in-the-event-args)
- [beforeKeyAction](#beforekeyaction)
- [Lifecycle events: created, destroyed](#lifecycle-events-created-destroyed)
- [Focus events: focus, blur](#focus-events-focus-blur)
- [Content events: change, selectionChanged](#content-events-change-selectionchanged)
- [Dialog events](#dialog-events)
- [File upload events](#file-upload-events)
- [Paste cleanup events](#paste-cleanup-events)
- [Import and export events](#import-and-export-events)
- [Resize events](#resize-events)
- [Sidebar events](#sidebar-events)
- [AI Assist events](#ai-assist-events)
- [Format painter events](#format-painter-events)
- [Settings-level events](#settings-level-events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

---

## Wiring events in MVC

Bind an event with its helper method and the **name** of a JavaScript function. Declare the function in a `<script>` block in the view. Event argument fields use camelCase (`args.cancel`, `args.command`).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .BeforeCommandExecute("onBeforeCommandExecute")
    .CommandExecuted("onCommandExecuted")
    .Change("onChange")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        if (args.command === 'bold' && args.source === 'keyboard') {
            args.cancel = true;                 // stop Ctrl+B only
        }
    }

    function onCommandExecuted(args) {
        console.log(args.command, args.status, args.documentChanged);
    }

    function onChange(args) {
        console.log(args.action, args.value);   // ValueFormat.Html -> string
    }
</script>
```

Rules:
- Set an `args` field (`args.cancel = true`, `args.value = ...`) synchronously inside the function. Only `BeforeCommandExecute` for editor-handled (workflow) commands waits for a returned promise (see below).
- Settings-level events are set inside the settings lambda: `.ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("fn"); })`.
- The event can also be added from script with `editor.addEventListener('change', handler)`.

---

## Quick reference

Component-level events (helper methods on `RichTextEditorUI`). Cancelable = the args have a `cancel` field the editor honors.

| Event | Helper | Args type | Cancelable | Fires |
| --- | --- | --- | --- | --- |
| `created` | `Created` | `Object` | No | Editor rendered and ready |
| `destroyed` | `Destroyed` | `Object` | No | After `destroy()` |
| `focus` | `Focus` | `FocusEventArgs` | No | Focus enters the editable area or toolbar |
| `blur` | `Blur` | `BlurEventArgs` | No | Focus leaves the editor shell |
| `beforeCommandExecute` | `BeforeCommandExecute` | `BeforeCommandExecuteEventArgs` | Yes | Before every command, from any source |
| `commandExecuted` | `CommandExecuted` | `CommandExecutedEventArgs` | No | After every command that ran (not after a canceled one) |
| `beforeKeyAction` | `BeforeKeyAction` | `BeforeKeyActionEventArgs` | Yes | Before Enter, Backspace or Delete is handled |
| `change` | `Change` | `ChangeEventArgs` | No | `SaveInterval` ms after the last edit, or on blur |
| `selectionChanged` | `SelectionChanged` | `SelectionChangedEventArgs` | No | Every selection update, including caret moves |
| `beforeDialogOpen` | `BeforeDialogOpen` | `BeforeDialogOpenEventArgs` | Yes | Before an editor dialog opens |
| `beforeDialogClose` | `BeforeDialogClose` | `BeforeDialogCloseEventArgs` | Yes | Before an editor dialog closes |
| `fileSelected` | `FileSelected` | `FileSelectedEventArgs` | Yes (Uploader args) | Files picked in an image / video / audio dialog |
| `beforeFileUpload` | `BeforeFileUpload` | `BeforeFileUploadEventArgs` | Yes | Before a file is posted to `UploadUrl` |
| `fileUploading` | `FileUploading` | `FileUploadingEventArgs` | Yes | Just before the upload request is sent |
| `fileUploadSuccess` | `FileUploadSuccess` | `FileUploadSuccessEventArgs` | No | Server accepted the file |
| `fileUploadFailed` | `FileUploadFailed` | `FileUploadFailedEventArgs` | No | Validation, configuration or server failure |
| `fileRemoving` | `FileRemoving` | `FileRemovingEventArgs` | Yes | Before an uploaded file is removed (Blob revoke or `RemoveUrl` POST) |
| `beforeFileDrop` | `BeforeFileDrop` | `BeforeFileDropEventArgs` | Declared | Declared on the component; use `BeforeCommandExecute` for dropped images (see the note under [File upload events](#file-upload-events)) |
| `wordImporting` | `WordImporting` | `FileUploadingEventArgs` | Yes | Word file is uploading for import |
| `documentExporting` | `DocumentExporting` | `ExportingEventArgs` | No | Before a Word / PDF export request is sent |
| `beforePasteCleanup` | `BeforePasteCleanup` | `PasteCleanupArgs` | No (replace `value`) | Before pasted content is cleaned |
| `afterPasteCleanup` | `AfterPasteCleanup` | `PasteCleanupArgs` | No (replace `value`) | After cleanup, before insertion |
| `resizeStart` | `ResizeStart` | `ResizeStartEventArgs` | Yes | Resize of the editor, an image or a video starts |
| `resizing` | `Resizing` | `ResizingEventArgs` | No | Continuously while resizing |
| `resizeStop` | `ResizeStop` | `ResizeStopEventArgs` | No | Resize finished |
| `beforeSidebarOpen` | `BeforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | Yes | Before the sidebar opens |
| `beforeSidebarClose` | `BeforeSidebarClose` | `BeforeSidebarCloseEventArgs` | Yes | Before the sidebar closes |
| `beforeAIPromptSend` | `BeforeAIPromptSend` | `AIPromptSendEventArgs` | Yes | Before an AI prompt is sent |
| `aiResponseError` | `AiResponseError` | `AIResponseErrorEventArgs` | No | An AI response failed |
| `formatPainterStateChange` | `FormatPainterStateChange` | `FormatPainterStateChangeEventArgs` | No | Format painter mode changes |
| `formatPainted` | `FormatPainted` | `FormatPaintedEventArgs` | No | After a copied format was applied (attempted) |

Settings-level events:

| Settings | Event | Args type | Cancelable | Extension |
| --- | --- | --- | --- | --- |
| `ToolbarSettings` | `ItemClicked` | `ToolbarItemClickedEventArgs` | No | any |
| `ToolbarSettings` | `UpdatedToolbarStatus` | `UpdatedToolbarStatusEventArgs` | No | any |
| `SlashCommandSettings` | `ItemSelect` | `SlashCommandItemSelectArgs` | Yes | `EditorExtension.SlashCommand` |
| `EmojiSettings` | `ItemSelect` | `EmojiItemSelectEventArgs` | Yes | `EditorExtension.Emoji` |
| `CodeBlockSettings` | `LanguageChange` | `CodeBlockLanguageChangeEventArgs` | No | `EditorExtension.CodeBlock` |
| `MentionSettings` | `Filtering`, `MentionSelecting`, `MentionInserted`, `MentionClick` | `MentionFilteringEventArgs`, `MentionSelectingEventArgs`, `MentionInsertedEventArgs`, `MentionClickEventArgs` | `Filtering`, `MentionSelecting` | `EditorExtension.Mention` |
| `CommentSettings` | `CommentChange`, `BeforeCommentDelete`, `CommentSyncStateChange` | `CommentChangeEventArgs`, `BeforeCommentDeleteEventArgs`, `CommentSyncStateChangeEventArgs` | `BeforeCommentDelete` | `EditorExtension.Comments` |
| `TrackChangesSettings` | `ChangeRecorded`, `ChangeResolving`, `ChangeResolved` | `TrackChangeRecordedEventArgs`, `TrackChangeResolvingEventArgs`, `TrackChangeResolvedEventArgs` | `ChangeResolving` | `EditorExtension.TrackChanges` |
| `VersionHistorySettings` | `Created`, `Restoring`, `Restored`, `Updated`, `Deleted`, `OperationFailed` | `VersionCreatedEventArgs`, `VersionRestoringEventArgs`, `VersionRestoredEventArgs`, `VersionUpdatedEventArgs`, `VersionDeletedEventArgs`, `VersionOperationFailedEventArgs` | `Restoring` | `EditorExtension.VersionHistory` |

---

## Command lifecycle: beforeCommandExecute and commandExecuted

Every editor action (toolbar, quick toolbar, keyboard shortcut, slash command, context menu, sidebar, dialog, `commands()` API, Markdown-style input rule) runs through one command pipeline and raises:

1. `BeforeCommandExecute` once, before the command runs. Set `args.cancel = true` to stop it.
2. `CommandExecuted` once, after the command ran, with `status` and `documentChanged`. It is not raised for a command canceled in step 1.

`editor.commands().x().apply()` returns a promise that resolves with the same fields as `CommandExecuted`. The promise never rejects.

### BeforeCommandExecuteEventArgs

| Field | Type | Writable | Description |
| --- | --- | --- | --- |
| `name` | `'beforeCommandExecute'` | No | Event name |
| `commandId` | `string` | No | Unique id (`cmd-<n>`), shared with the matching `commandExecuted` |
| `command` | `CommandName` | No | Command about to run (see the list below) |
| `value` | `CommandValueMap[command]` | Yes (workflow commands only, see below) | Command payload, for example `{ color: '#ff0000' }` for `fontColor` |
| `source` | `CommandSource` | No | `'toolbar' \| 'quickToolbar' \| 'keyboard' \| 'slashCommand' \| 'contextMenu' \| 'sidebar' \| 'dialog' \| 'api' \| 'inputRule'` |
| `isInteracted` | `boolean` | No | `false` only when `source === 'api'` (the `commands()` API) |
| `originalEvent` | `MouseEvent \| KeyboardEvent` (optional) | No | DOM event that started the command, when there is one |
| `context` | `Object` (optional) | No | Extra read-only data. `deleteComment` / `deleteCommentThread` carry `{ thread, deleteReason: 'user' }` |
| `cancel` | `boolean` | Yes | Set `true` to stop the command |

### CommandExecutedEventArgs

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'commandExecuted'` | Event name |
| `commandId` | `string` | Same id as the matching `beforeCommandExecute` |
| `command` | `CommandName` | Command that ran |
| `value` | `CommandValueMap[command]` | Value the command actually used |
| `source` | `CommandSource` | Where it came from |
| `isInteracted` | `boolean` | `false` for the `commands()` API |
| `status` | `'success' \| 'noop' \| 'cancelled' \| 'aborted' \| 'failed'` | Outcome |
| `documentChanged` | `boolean` | `true` when the document changed during the command |
| `reason` | `string` (optional) | Abort or failure message. `'unknown'` for an unknown command, `'disabled'` when the editor is disabled or read-only |
| `context` | `Object` (optional) | Same as in `beforeCommandExecute` |

### Two kinds of commands

| Kind | Commands | Cancel | Change `args.value` | Async function (return a promise) |
| --- | --- | --- | --- | --- |
| Headless-backed (document edits) | bold, lists, headings, link, `imageInsert`, table actions, ... | Yes, synchronously | No effect | Not awaited |
| Workflow (editor-handled) | `print`, `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown`, `showSourceCode`, `hideSourceCode`, `enterFullScreen`, `exitFullScreen`, `restoreVersion`, `insertAIContent`, and `table` (opens the Insert Table dialog) | Yes | Yes | Yes, the pipeline waits for it |

Status rules:
- `cancelled`: the `commands()` promise resolves with it, and no `commandExecuted` is raised.
- `noop`: the command ran but did not change anything (or no underlying command started; then no event is raised).
- `aborted`: an exception happened after `beforeCommandExecute` was raised; a paired `commandExecuted` is raised.
- `failed`: unknown or unavailable command (`reason: 'unknown'`), disabled or read-only editor (`reason: 'disabled'`), or a workflow handler error. No event is raised for the first two.
- One user action may run several internal commands; only one `beforeCommandExecute` / `commandExecuted` pair is raised for it.
- One undo step is recorded per document command.

### Input rules

Markdown-style typing shortcuts (auto-format input rules for marks, headings, quotes, lists and horizontal rules) are reported with `source: 'inputRule'` and the matching command (`bold`, `italic`, `underline`, `strikethrough`, `inlineCode`, `heading1`-`heading4`, `blockQuote`, `bulletList`, `numberedList`, `horizontalRule`). Any other rule is reported as `autoFormat` with `value.rule`. Canceling keeps the typed text. Turn rules off with `InteractionSettings(e => e.EnableAutoFormat(false))`.

### Example: guard, rewrite and audit commands

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Print, EditorExtension.ImportExport })
    .ImportExportSettings(e => e.ExportPDF(new { serviceUrl = "https://example.com/api/export/pdf" }))
    .BeforeCommandExecute("onBeforeCommandExecute")
    .CommandExecuted("onCommandExecuted")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        switch (args.command) {
            case 'imageInsert':
                // Block images inserted from code only.
                if (args.source === 'api') { args.cancel = true; }
                break;
            case 'link':
                // value is the link payload
                if (args.value.operation === 'insert' && args.value.href && args.value.href.indexOf('javascript:') === 0) {
                    args.cancel = true;
                }
                break;
            case 'exportPdf':
                // Workflow command: the value can be changed.
                args.value.fileName = 'report-' + Date.now() + '.pdf';
                break;
            case 'print':
                // Do not print an empty document.
                if (editor.getText().trim() === '') { args.cancel = true; }
                break;
        }
    }

    function onCommandExecuted(args) {
        if (args.documentChanged) {
            console.log('[' + args.commandId + '] ' + args.command + ' via ' + args.source + ': ' + args.status);
        }
    }
</script>
```

### Example: async confirmation for a workflow command

```javascript
function onBeforeCommandExecute(args) {
    if (args.command === 'restoreVersion') {
        // The pipeline waits for this promise (workflow commands only).
        return fetch('/api/can-restore').then(function (r) { return r.json(); }).then(function (ok) {
            if (!ok) { args.cancel = true; }
        });
    }
}
```

For headless-backed commands (bold, link, `imageInsert`, ...) set `args.cancel` synchronously before the function returns, because the cancel is read immediately.

---

## Command names reported in the event args

`CommandName` is the union of every key below. The builder method you call in `commands()` is not always the reported name (for example `commands().fontSize()` reports `setFontSize`); see the mapping table in [methods-and-commands.md](methods-and-commands.md).

| Area | Command names (`args.command`) | `args.value` |
| --- | --- | --- |
| Marks | `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase` | `undefined` |
| History | `undo`, `redo` | `undefined` |
| Blocks | `paragraph`, `heading1`, `heading2`, `heading3`, `heading4`, `blockQuote`, `horizontalRule`, `indent`, `outdent` | `undefined` |
| Collapsible | `collapsible` | `{ triggerType: 'paragraph' \| 'heading', level?: 1 \| 2 \| 3 \| 4 }` |
| Code block | `codeBlock` | `{ language: string }` |
| | `codeBlockLanguage` | `{ language: string }` (language dropdown of a block) |
| | `codeBlockCopy` | `{}` |
| Callout | `callout` | `{ callout: 'info' \| 'warning' \| 'error' \| 'success' \| 'note' }` |
| Fonts and colors | `fontColor`, `backgroundColor` | `{ color: string }` |
| | `setFontSize` | `{ size: string }` (`''` clears) |
| | `setFontFamily` | `{ family: string }` (`''` clears) |
| | `setLineHeight` | `{ lineHeight: string }` (`'Default'` or `''` clears) |
| Alignment | `setTextAlign` | `{ align: 'left' \| 'center' \| 'right' \| 'justify' }` |
| Lists | `numberedList`, `bulletList` | `{ listType?: ListStyleType, keepMarks?: boolean }` |
| | `setListStyle` | `{ listType: ListStyleType }` |
| | `checklist` | `undefined` (raised by `commands().toggleTaskList()` and the `Checklist` item) |
| Format tools | `clearFormat`, `formatPainter`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat` | `undefined` |
| | `copyFormat` | `{ mode?: 'once' \| 'sticky' \| 'none' }` |
| Link | `link` | `{ operation: 'insert' \| 'edit' \| 'remove' \| 'open' \| 'copy', url?, href?, text?, displayText?, title?, target?, rel? }` |
| Content | `insertContent` | `{ content: string \| object }` |
| Table | `table` | `undefined` (opens the Insert Table dialog; workflow) |
| | `insertTable` | `{ rows: number, columns: number, withHeaderRow?: boolean }` |
| | `insertRowBefore`, `insertRowAfter`, `deleteRow`, `insertColumnBefore`, `insertColumnAfter`, `deleteColumn`, `toggleHeaderRow`, `toggleHeaderColumn`, `deleteTable` | `undefined` |
| | `tableCellBackground` | `{ color: string }` |
| | `setTableCellVerticalAlign` | `{ attribute: 'verticalAlign', value: 'top' \| 'middle' \| 'bottom' }` |
| | `setTableCellHorizontalAlign` | `{ attribute, value: 'left' \| 'center' \| 'right' \| 'justify' }` |
| | `toggleTableStyle` | `{ style: 'dashedBorders' \| 'alternateRows' }` |
| | `mergeCells` | `{ direction?: 'top' \| 'right' \| 'bottom' \| 'left' }` |
| | `splitCell` | `{ direction?: 'horizontal' \| 'vertical' }` |
| | `tableCellProperties` | `Record<string, string \| null>` |
| | `setTableProperties` | `{ attributes: { [key: string]: string \| null }, paddingSteps?: string[] }` |
| Image | `imageInsert` | `{ src, alt?, title?, width?, height?, display?: 'inline' \| 'block', attributes? }` |
| | `imageUpdate`, `altText`, `replaceImage` | `{ target?, src?, alt?, title?, width?, height?, display?, attributes? }` |
| | `caption`, `alignImage`, `displayImage`, `inlineImage`, `breakImage`, `wrapTextImage`, `removeImage` | toggles / quick toolbar actions |
| | `setAlignImage` | `{ attribute: 'alignImage', value: 'left' \| 'center' \| 'right' }` |
| | `setWrapTextImage` | `{ attribute: 'wrapTextImage', value: 'left' \| 'right' }` |
| | `dimensionImage` | `{ width?: number \| null, height?: number \| null }` |
| Video | `videoInsert` | `{ src, sourceType?, title?, display?, width?, height?, controls?, autoplay?, loop?, muted? }` |
| | `videoUpdate`, `replaceVideo` | `{ src?, title? }` |
| | `captionVideo`, `alignVideo`, `displayVideo`, `inlineVideo`, `breakVideo`, `wrapTextVideo`, `removeVideo` | quick toolbar actions |
| | `setAlignVideo`, `setWrapTextVideo`, `dimensionVideo` | as for image |
| | `playbackVideo` | `{ controls?, autoplay?, loop?, muted?, start?: number \| null }` |
| Audio | `audioInsert` | `{ src, title?, display?: 'block' \| 'inline', autoplay?, loop?, muted? }` |
| | `audioUpdate`, `replaceAudio` | `{ src?, title? }` |
| | `captionAudio`, `alignAudio`, `displayAudio`, `inlineAudio`, `breakAudio`, `wrapTextAudio`, `removeAudio`, `setAlignAudio`, `setWrapTextAudio` | quick toolbar actions |
| | `playbackAudio` | `{ autoplay?, loop?, muted?, preload?: 'none' \| 'metadata' \| 'auto', start?: number \| null }` |
| Comments | `addComment` | `{ content: { format: 'text' \| 'html', value: string } }` |
| | `replyComment` | `{ threadId, content }` |
| | `editComment` | `{ threadId, messageId, content }` |
| | `deleteComment` | `{ threadId, messageId }` |
| | `deleteCommentThread`, `resolveComment`, `reopenComment` | `{ threadId }` |
| Track changes | `trackChanges`, `enableTrackChanges`, `disableTrackChanges`, `acceptAllTrackedChanges`, `rejectAllTrackedChanges` | `undefined` |
| | `acceptTrackedChanges`, `rejectTrackedChanges` | `{ ids: string[] }` |
| Workflow | `print`, `showSourceCode`, `enterFullScreen`, `exitFullScreen` | `undefined` |
| | `hideSourceCode` | `{ source: string }` |
| | `importWord` | `{ file?: File }` |
| | `importHtml` | `{ file?: File, html?: string }` |
| | `importMarkdown` | `{ file?: File, markdown?: string }` |
| | `exportWord`, `exportPdf`, `exportHtml` | `{ html: string, fileName: string }` |
| | `exportMarkdown` | `{ markdown: string, fileName: string }` |
| | `restoreVersion` | `{ versionId: string }` |
| | `insertAIContent` | `{ content: string, mode: 'Insert' \| 'Replace', messageId: string }` |
| | `autoFormat` | `{ rule: string }` (input rules without a dedicated command) |

To intercept AI content insertion, use `BeforeCommandExecute` with `args.command === 'insertAIContent'`.

---

## beforeKeyAction

Fires before the editor handles Enter, Backspace or Delete (not during IME composition). Setting `cancel` makes the editor call `preventDefault`, stop propagation and skip all its own handling of the key.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'beforeKeyAction'` | Event name |
| `key` | `'Enter' \| 'Backspace' \| 'Delete'` | Pressed key |
| `originalEvent` | `KeyboardEvent` | DOM keyboard event |
| `cancel` | `boolean` | Set `true` to skip all editor handling |

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .ValueFormat(ValueFormat.Html)
    .BeforeKeyAction("onBeforeKeyAction")
    .Render()

<script>
    function sendMessage(html) { /* post html to your server */ }

    // Enter sends, Shift+Enter makes a new paragraph.
    function onBeforeKeyAction(args) {
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            var editor = document.getElementById('editor').ej2_instances[0];
            args.cancel = true;
            sendMessage(editor.getHtml());
            editor.value = '';
        }
    }
</script>
```

Other shortcuts (Ctrl+B, Ctrl+K, ...) are commands: intercept them in `BeforeCommandExecute` with `args.source === 'keyboard'`, or remap them with the `KeyBindings` property. See [editor-configuration.md](editor-configuration.md#keyboard-shortcuts-keybindings).

---

## Lifecycle events: created, destroyed

| Event | Args | Fires |
| --- | --- | --- |
| `created` | `Object` | Once, after all modules are initialized and the editor is ready. Safe place to call methods on the instance |
| `destroyed` | `Object` | After all resources are released (`destroy()`) |

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Created("onCreated")
    .Destroyed("onDestroyed")
    .Render()

<script>
    function onCreated() {
        document.getElementById('editor').ej2_instances[0].focusIn();
    }

    function onDestroyed() {
        console.log('editor destroyed');
    }
</script>
```

---

## Focus events: focus, blur

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'focus'` / `'blur'` | Event name |
| `isInteracted` | `boolean` | Always `false`; use `source` instead |
| `event` | `FocusEvent` | DOM focus event (an empty object when raised by a method) |
| `source` | `'Event' \| 'Method'` | `'Event'` for user focus changes, `'Method'` for `focusIn()` / `focusOut()` |

`Focus` fires when focus enters the editable area or toolbar. `Blur` fires when focus leaves the whole editor shell; moving between the toolbar and the content does not raise it. A pending `Change` notification is raised on blur.

---

## Content events: change, selectionChanged

### change (`ChangeEventArgs`)

Fires `SaveInterval` ms (default `10000`) after the latest edit, combining edits in that window. Blur raises a pending notification immediately without a duplicate. `save()` does not raise it.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'change'` | Event name |
| `value` | `string \| EditorDocument` | Current value in `ValueFormat` (HTML string, Markdown string or `EditorDocument` JSON). Same as `editor.value` at that moment |
| `action` | `DocumentChangeAction` | `'Insertion' \| 'Deletion' \| 'Moved' \| 'Replaced' \| 'Update' \| 'Unknown'` |
| `affectedNodes` | `EditorNode[]` | Headless nodes touched by the change |

### selectionChanged (`SelectionChangedEventArgs`)

Fires for every selection update, including caret-only moves.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'selectionChanged'` | Event name |
| `from` / `to` | `number` | Flat document offsets of the selection |
| `empty` | `boolean` | Collapsed selection |
| `text` | `string` | Selected text (`''` when collapsed) |
| `selection` | `Selection` | Headless model selection (check its type for node, cell, block and all selections) |
| `docChanged` | `boolean` | The same transaction also changed the document |

```cshtml
@Html.EJS().RichTextEditorUI("editor").SelectionChanged("onSelectionChanged").Render()

<script>
    function onSelectionChanged(args) {
        if (!args.empty) {
            console.log('Selected "' + args.text + '" (' + args.from + '-' + args.to + ')');
        }
    }
</script>
```

---

## Dialog events

`BeforeDialogOpen` (`BeforeDialogOpenEventArgs`) and `BeforeDialogClose` (`BeforeDialogCloseEventArgs`) extend the Dialog `BeforeOpenEventArgs` / `BeforeCloseEventArgs` (so they include Dialog fields such as `cancel` and `element`) plus:

| Field | Type | Description |
| --- | --- | --- |
| `source` | `string` (optional) | Feature that owns the dialog: `'Link'`, `'Image'`, `'Video'`, `'Audio'`, `'Table'`, `'TableProperties'`, `'FindReplace'` or `'VersionHistory'` |
| `cancel` | `boolean` | Set `true` to keep the dialog closed (open event) or open (close event) |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .BeforeDialogOpen("onBeforeDialogOpen")
    .Render()

<script>
    var userCanUpload = false;

    function onBeforeDialogOpen(args) {
        if (args.source === 'Image' && !userCanUpload) {
            args.cancel = true;
        }
    }
</script>
```

Close a dialog from code with `editor.closeDialog(ej.richtexteditorui.DialogType.InsertImage)` ([methods-and-commands.md](methods-and-commands.md)).

---

## File upload events

Raised for image, video and audio. `args.source` is `'Image'`, `'Video'` or `'Audio'`. The args extend the Uploader event args.

| Event | Main fields | Cancel effect |
| --- | --- | --- |
| `fileSelected` | `filesData`, `event`, `cancel`, `isModified`, `modifiedFilesData`, `source` (Uploader `SelectedEventArgs`) | Stops the selection (dialog path) |
| `beforeFileUpload` | `filesData`, `customFormData`, `currentRequest`, `cancel`, `source` | Dialog path: no upload. Drop or paste image path: the image is kept local (Blob/Base64) with no request |
| `fileUploading` | `fileData`, `customFormData`, `currentRequest`, `cancel`, `source` | Upload aborted |
| `fileUploadSuccess` | `e`, `file` (`name`, `rawFile`, `size`, `status`, `statusCode`, `type`, `fileSource`, ...), `operation: 'upload'`, `response`, `statusText`, `source` | - |
| `fileUploadFailed` | `e`, `file`, `operation`, `response`, `statusText`, `source` (also raised for validation errors: wrong type, `MaxFileSize`, missing `ImageUrl`) | - |
| `fileRemoving` | `name: 'fileRemoving'`, `src?`, `cancel?`, `source` | Keeps the file: skips `URL.revokeObjectURL` (Blob) and the `RemoveUrl` POST |
| `beforeFileDrop` | `name: 'beforeFileDrop'`, `files: FileList`, `cancel?`, `source?` | Declared on the component. To block dropped or pasted images, use `BeforeCommandExecute` with `args.command === 'imageInsert'`, or validate with `ImageSettings.AllowedTypes` / `MaxFileSize` |

Upload paths:
- Dialog uploads (image, video, audio) use the Syncfusion Uploader: `currentRequest` is an opened `XMLHttpRequest` in `FileUploading`, so `setRequestHeader` works there.
- Dropped or pasted images with `ImageSettings.UploadUrl` use the editor's own request: `BeforeFileUpload` and `FileUploading` are raised before `xhr.open()`. Use `customFormData` (appended to the multipart body) or check `readyState` before calling `setRequestHeader`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.allowedTypes = new string[] { ".png" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => { e.UploadUrl("https://example.com/api/images/upload"); e.AllowedTypes(ViewBag.allowedTypes); e.MaxFileSize(2097152); })
    .FileUploading("onFileUploading")
    .FileUploadSuccess("onFileUploadSuccess")
    .FileUploadFailed("onFileUploadFailed")
    .Render()

<script>
    function onFileUploading(args) {
        args.customFormData = [{ folder: 'articles' }];
        var xhr = args.currentRequest;
        if (xhr && xhr.readyState === XMLHttpRequest.OPENED) {
            xhr.setRequestHeader('Authorization', 'Bearer YOUR_ACCESS_TOKEN');
        }
    }

    function onFileUploadSuccess(args) {
        console.log('uploaded', args.file);
    }

    function onFileUploadFailed(args) {
        console.warn(args.source, args.statusText);
    }
</script>
```

See [file-upload.md](file-upload.md) for more upload samples.

---

## Paste cleanup events

Requires `EditorExtension.PasteCleanup` (part of `EditorExtension.Standard`). Both events use `PasteCleanupArgs` (`source: 'PasteCleanup'`).

| Field | Type | Available in | Description |
| --- | --- | --- | --- |
| `value` | `string` | both | Before: clipboard content. After: content that will be inserted. Assign to replace |
| `pasteSource` | `string` (optional) | after | Origin, such as `word`, `excel`, `googleDocs`, `browser`, `plainText` |
| `mode` | `string` (optional) | both | `keepFormat`, `cleanFormat` or `plainText` |
| `images` | `PastedImageInfo[]` (optional) | after | `{ kind: 'hosted' \| 'local' \| 'unresolved' \| 'rejected', src, action: 'kept' \| 'preview' \| 'uploadQueued' \| 'removed', reason? }` |
| `filesData` | `File[] \| null` (optional) | after | Local image files that will be uploaded or saved |
| `source` | `string` (optional) | both | `'PasteCleanup'` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.PasteCleanup })
    .AfterPasteCleanup("onAfterPasteCleanup")
    .Render()

<script>
    function onAfterPasteCleanup(args) {
        args.value = args.value.replace(/<span[^>]*data-tracking[^>]*>.*?<\/span>/g, '');
    }
</script>
```

To drop a paste, set `args.value = ''`.

---

## Import and export events

Requires `EditorExtension.ImportExport`.

| Event | Args | Fields | Fires |
| --- | --- | --- | --- |
| `wordImporting` | `FileUploadingEventArgs` | `fileData`, `customFormData`, `currentRequest`, `cancel`, ... (Uploader `UploadingEventArgs`) | While the Word file uploads to `ImportExportSettings.ImportWord.serviceUrl` |
| `documentExporting` | `ExportingEventArgs` | `name: 'documentExporting'`, `exportType: 'Word' \| 'PDF'`, `currentRequest?: { [key: string]: string }[]` (extra HTTP headers), `customFormData?: { [key: string]: Object }[]` (sent as `formData` in the JSON body) | Before the Word or PDF export request is sent |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.ImportExport })
    .ImportExportSettings(e => e.ExportPDF(new { serviceUrl = "https://example.com/api/document/exportpdf" }))
    .DocumentExporting("onDocumentExporting")
    .Render()

<script>
    function onDocumentExporting(args) {
        args.currentRequest = [{ Authorization: 'Bearer YOUR_ACCESS_TOKEN' }];
        args.customFormData = [{ userId: 'u1' }];
    }
</script>
```

To change the exported HTML or file name, use `BeforeCommandExecute` on `exportWord` / `exportPdf` / `exportHtml` (`args.value.html`, `args.value.fileName`) or `exportMarkdown` (`args.value.markdown`).

---

## Resize events

Raised while the editor (requires `EditorExtension.Resize`), an image or a video is resized.

| Event | Args | Fields |
| --- | --- | --- |
| `resizeStart` | `ResizeStartEventArgs` | `element: HTMLElement`, `width`, `height`, `cancel` |
| `resizing` | `ResizingEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |
| `resizeStop` | `ResizeStopEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Resize })
    .ResizeStart("onResizeStart")
    .ResizeStop("onResizeStop")
    .Render()

<script>
    var isLocked = false;

    function onResizeStart(args) {
        if (args.element.tagName === 'IMG' && isLocked) { args.cancel = true; }
    }

    function onResizeStop(args) {
        localStorage.setItem('editorHeight', String(args.height));
    }
</script>
```

---

## Sidebar events

| Event | Args | Fields |
| --- | --- | --- |
| `beforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | `panelId: string`, `mode: 'Push' \| 'Over' \| 'Floating' \| 'Auto'`, `cancel` |
| `beforeSidebarClose` | `BeforeSidebarCloseEventArgs` | `panelId`, `mode`, `cancel` |

Built-in panel ids: `'aiAssist'`, `'comments'`, `'trackChanges'`, `'versionHistory'`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .BeforeSidebarOpen("onBeforeSidebarOpen")
    .Render()

<script>
    function onBeforeSidebarOpen(args) {
        console.log('Opening ' + args.panelId + ' in ' + args.mode + ' layout');
    }
</script>
```

---

## AI Assist events

Requires `EditorExtension.AiAssist` (part of `EditorExtension.Standard`).

`BeforeAIPromptSend` (`AIPromptSendEventArgs`): raised before a prompt from the AI Chat sidebar, a quick action or `executeAIPrompt()` is sent.

| Field | Type | Description |
| --- | --- | --- |
| `prompt` | `string` | Prompt text |
| `context` | `AIPromptContext` | `{ type: 'Selection' \| 'Document' \| 'None', content: string }`. Change `content`, or set `type` to `'None'` to send no editor content |
| `skill` | `string` | Id of the skill used, or `''` |
| `connectors` | `string[]` | Ids of the connectors turned on |
| `quickAction` | `string` | Id of the quick action, or `''` when typed |
| `cancel` | `boolean` | Set `true` to keep the prompt from being sent |

`AiResponseError` (`AIResponseErrorEventArgs`): `messageId`, `prompt`, `error` (message), `code` (provider code such as `rate_limited`).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.AiAssist })
    .BeforeAIPromptSend("onBeforeAIPromptSend")
    .Render()

<script>
    // Redact e-mail addresses before they leave the browser.
    function onBeforeAIPromptSend(args) {
        args.context.content = args.context.content.replace(/\S+@\S+/g, '[email]');
    }
</script>
```

AI content insertion is the `insertAIContent` command (cancel it, or edit `args.value.content`, in `BeforeCommandExecute`). See [ai-assist.md](ai-assist.md).

---

## Format painter events

Requires `EditorExtension.FormatPainter` (part of `EditorExtension.Standard`).

| Event | Args | Fields |
| --- | --- | --- |
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat: boolean` |
| `formatPainted` | `FormatPaintedEventArgs` | `name`, `ranges: { from, to }[]`, `marks: string[]`, `blockApplied: boolean`, `mode` |

`FormatPainted` reports the attempt; a rejected or empty paste can still raise it.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .FormatPainterStateChange("onFormatPainterStateChange")
    .Render()

<script>
    function onFormatPainterStateChange(args) {
        console.log('Format painter: ' + args.previousMode + ' -> ' + args.mode);
    }
</script>
```

---

## Settings-level events

### ToolbarSettings.ItemClicked

Args (`ToolbarItemClickedEventArgs`):

| Field | Type | Description |
| --- | --- | --- |
| `item` | `ToolbarItemModel` (optional) | Normalized item: `id` (built-in name such as `'Bold'`, or a custom item's `id`/`actionId`), `source` (original item), `controlType`, `command?`, `toolbarItem`, `shortcut?`, `value?` |
| `event` | `Event` (optional) | Original click event |
| `dataIndex` | `number` (optional) | Declared; not set by the toolbar |

Fires for every main toolbar click (built-in and custom items). It is not cancelable; to stop a built-in action use `BeforeCommandExecute` with `source === 'toolbar'`.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new object[] {
        "Bold",
        "Italic",
        "|",
        new {
            actionId = "insertSignature",
            tooltipText = "Insert signature",
            prefixIcon = "e-icons e-signature"
        }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("onItemClicked"); })
    .Render()

<script>
    function onItemClicked(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.item && args.item.id && args.item.id.indexOf('insertSignature') > -1) {
            editor.commands().insertContent().content('<p>Best regards,<br>Support</p>').apply();
        }
    }
</script>
```

### ToolbarSettings.UpdatedToolbarStatus (`UpdatedToolbarStatusEventArgs`)

Raised after the toolbar state is synchronized with the selection. Use it to drive an external toolbar.

| Field | Shape |
| --- | --- |
| `name` | `'updatedToolbarStatus'` |
| `activeMarks` | `{ bold, italic, underline, strikethrough, superscript, subscript, inlineCode }` (booleans) |
| `blockFormats` | `{ paragraph, heading: string \| null, codeBlock, blockQuote, orderedList, bulletList, alignLeft, alignCenter, alignRight, alignJustify, calloutInfo, calloutWarning, calloutError, calloutSuccess, calloutNote, checklist }` |
| `styles` | `{ fontColor, backgroundColor, fontSize, fontFamily, lineHeight }` (`string \| null`) |

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.UpdatedToolbarStatus("onUpdatedToolbarStatus"))
    .Render()

<button type="button" id="boldButton" aria-pressed="false">B</button>

<script>
    function onUpdatedToolbarStatus(args) {
        document.getElementById('boldButton').setAttribute('aria-pressed', String(args.activeMarks.bold));
    }
</script>
```

### SlashCommandSettings.ItemSelect (`SlashCommandItemSelectArgs`)

| Field | Type | Description |
| --- | --- | --- |
| `isInteracted` | `boolean` | User interaction |
| `item` | `HTMLLIElement` | Selected list element |
| `itemData` | `ISlashCommandItem` | `{ text, command, iconCss, description?, type }` |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | DOM event |
| `cancel` | `boolean` (optional) | Set `true` to prevent the default command |

Custom items run nothing by themselves; handle them here (for example with `commands().insertContent()`).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => { e.Items(ViewBag.slashCommandSettingsItems); e.ItemSelect("onSlashCommandItemSelect"); })
    .Render()

<script>
    function onSlashCommandItemSelect(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.itemData.command === 'signature') {
            editor.commands().insertContent().content('<p>Best regards,<br>Alex</p>').apply();
        }
    }
</script>
```

The `ViewBag.slashCommandSettingsItems` array is declared in the view; see [features.md](features.md).

### EmojiSettings.ItemSelect (`EmojiItemSelectEventArgs`)

`item: EmojiItemModel` (the selected emoji or special character data, for example `item.value`), `cancel: boolean` (prevents insertion and the Recent update; the palette or `:` colon session stays open), plus `name`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Emoji })
    .EmojiSettings(e => e.ItemSelect("onEmojiItemSelect"))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    function onEmojiItemSelect(args) {
        if (args.item.value === '👎') {
            args.cancel = true;
        }
    }
</script>
```

Set `ViewBag.toolbarSettingsItems = new string[] { "EmojiPicker" };` in the view.

### CodeBlockSettings.LanguageChange (`CodeBlockLanguageChangeEventArgs`)

Raised once after a code block's language changed (dropdown, API, undo or redo). It is not cancelable; cancel `codeBlockLanguage` in `BeforeCommandExecute` instead.

| Field | Type | Description |
| --- | --- | --- |
| `language` | `string` | New language |
| `previousLanguage` | `string` | Previous language (`null` when none) |
| `code` | `string` | Plain text of the block |
| `codeBlock` | `HTMLElement` | Element that wraps the block (use it for syntax highlighting) |
| `isInteracted` | `boolean` (optional) | `true` for dropdown selection |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .CodeBlockSettings(e => e.LanguageChange("onLanguageChange"))
    .Render()

<script>
    function onLanguageChange(args) {
        console.log('Code block changed from ' + args.previousLanguage + ' to ' + args.language);
    }
</script>
```

### MentionSettings events

| Event | Fields |
| --- | --- |
| `Filtering` (`MentionFilteringEventArgs`) | `text` (query after the mention character), `signal: AbortSignal \| null` (pass to `fetch`), `updateData(dataSource)` (supply results), `cancel?` (keep current suggestions). Debounced by `FilteringDelay`; when not handled, `DataSource` is filtered locally |
| `MentionSelecting` (`MentionSelectingEventArgs`) | `itemData`, `id`, `label`, `kind` (editable), `cancel?` |
| `MentionInserted` (`MentionInsertedEventArgs`) | `id`, `label`, `kind`, `origin: 'user'`. Only for local inserts from the popup (not load, paste, undo or remote) |
| `MentionClick` (`MentionClickEventArgs`) | `id`, `label`, `kind`, `element: HTMLElement`, `originalEvent: MouseEvent \| KeyboardEvent` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.mentionSettingsFields = new { text = "name", value = "id" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Mention })
    .MentionSettings(e => { e.Fields(ViewBag.mentionSettingsFields); e.Filtering("onMentionFiltering"); })
    .Render()

<script>
    function onMentionFiltering(args) {
        fetch('/api/users?q=' + encodeURIComponent(args.text), { signal: args.signal || undefined })
            .then(function (r) { return r.json(); })
            .then(function (users) { args.updateData(users); })
            .catch(function () { /* aborted by a newer query */ });
    }
</script>
```

### CommentSettings events

| Event | Fields |
| --- | --- |
| `CommentChange` (`CommentChangeEventArgs`) | `action: CommentAction` (for example `threadCreated`, `replyCreated`, `threadResolved`), `threadId?`, `messageId?`, `threads: readonly StoredThread[]` (newest first), `activeThreadId: string \| null`, `changes: readonly CommentChange[]`, `name?` |
| `BeforeCommentDelete` (`BeforeCommentDeleteEventArgs`) | `threadId`, `thread?`, `deleteReason: CommentDeleteReason`, `cancel`, `name?`. Raised only for the orphan policy (`OrphanPolicy` set to `'delete'`); user deletes go through `BeforeCommandExecute` (`deleteComment` / `deleteCommentThread`, `args.context.deleteReason === 'user'`) |
| `CommentSyncStateChange` (`CommentSyncStateChangeEventArgs`) | `status`, `previousState`, `currentState` (`CommentSyncStatus`), `reason: CommentSyncReason`, `threadId?`, `error?`, `name?` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.commentSettingsUser = new { id = "u1", name = "Alex Morgan" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => { e.User(ViewBag.commentSettingsUser); e.CommentChange("onCommentChange"); })
    .Render()

<script>
    function onCommentChange(args) {
        console.log(args.action, args.threadId);
    }
</script>
```

### TrackChangesSettings events

| Event | Fields |
| --- | --- |
| `ChangeRecorded` (`TrackChangeRecordedEventArgs`) | `changes: TrackedChangeView[]`, `author: string`. Local edits only |
| `ChangeResolving` (`TrackChangeResolvingEventArgs`) | `ids`, `all: boolean`, `action: 'accept' \| 'reject'`, `changes`, `isInteracted`, `cancel` |
| `ChangeResolved` (`TrackChangeResolvedEventArgs`) | `action`, `resolvedIds`, `failures: { id, reason }[]`, `droppedIds`, `isInteracted` (`false` for peer decisions) |

`TrackedChangeView`: `id`, `type` (`'insert' \| 'delete' \| 'replace' \| 'mark' \| 'attribute' \| 'structure'`), `author` (`{ id, name, color, avatarUrl?, unavailable? }`), `capturedAt`, `description`, `text?`, `originalText?`, `from`, `to`, `canAccept`, `canReject`, `operation`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.trackChangesSettingsUser = new { id = "u1", name = "Alex Morgan" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.TrackChanges })
    .TrackChangesSettings(e => { e.User(ViewBag.trackChangesSettingsUser); e.ChangeResolved("onChangeResolved"); })
    .Render()

<script>
    function onChangeResolved(args) {
        console.log(args.action, args.resolvedIds);
    }
</script>
```

### VersionHistorySettings events

| Event | Fields |
| --- | --- |
| `Created` (`VersionCreatedEventArgs`) | `version: VersionView`, `origin: 'local' \| 'peer' \| 'storage'`, `isInteracted` |
| `Restoring` (`VersionRestoringEventArgs`) | `id`, `version: VersionView \| null`, `isInteracted`, `cancel` |
| `Restored` (`VersionRestoredEventArgs`) | `version`, `backup?: VersionView`, `isInteracted` |
| `Updated` (`VersionUpdatedEventArgs`) | `version`, `changes: ('name' \| 'pinned')[]`, `origin`, `isInteracted` |
| `Deleted` (`VersionDeletedEventArgs`) | `ids`, `reason: 'user' \| 'retention'`, `origin`, `isInteracted` |
| `OperationFailed` (`VersionOperationFailedEventArgs`) | `operation` (`'init' \| 'load' \| 'create' \| 'rename' \| 'protect' \| 'delete' \| 'prune' \| 'restore' \| 'import' \| 'export' \| 'view' \| 'autoSnapshot'`), `error: { name, message }`, `willRetry`, `id?` |

`VersionView`: `id`, `name`, `createdAt`, `updatedAt`, `createdBy?`, `source` (`'manual' \| 'auto' \| 'safety' \| 'backup' \| 'import'`), `pinned`, `canRestore`, `canRename`, `pending?`.

`VersionHistorySettings.Created` is a different event from the component-level `Created`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI
@using Newtonsoft.Json.Linq

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.VersionHistory }).VersionHistorySettings(e => { e.Storage(new JRaw("new ej.richtexteditorui.IndexedDbVersionHistoryStorage('my-app')")); e.Restoring("onVersionRestoring"); }).Render()

<script>
    function onVersionRestoring(args) {
        if (!confirm('Restore this version?')) { args.cancel = true; }
    }
</script>
```

---

## Common use cases

| Requirement | Event and pattern |
| --- | --- |
| Autosave every few seconds | `.SaveInterval(3000)` + `Change` function posts `args.value` |
| Save only when something actually changed | `CommandExecuted` with `args.documentChanged` (commands only) or `Change` (all edits including typing) |
| Disable a shortcut but keep the toolbar button | `BeforeCommandExecute`: `args.command === 'bold' && args.source === 'keyboard'` -> cancel |
| Make some features read-only | Cancel by `args.command` in `BeforeCommandExecute` (for example `deleteTable`, `removeImage`) |
| Tell user actions from code | `args.isInteracted` (`false` only for `commands()`), `args.source` |
| Chat input: Enter sends | `BeforeKeyAction` with `key === 'Enter'` -> cancel and send |
| Custom export file name | `BeforeCommandExecute` on `exportPdf` / `exportWord` / `exportHtml` / `exportMarkdown`: set `args.value.fileName` |
| Auth header on export | `DocumentExporting`: `args.currentRequest = [{ Authorization: ... }]` |
| Restrict uploads to PNG under 2 MB | `ImageSettings` `AllowedTypes` `.png`, `MaxFileSize` `2097152`; show the message in `FileUploadFailed` |
| Prevent a dialog | `BeforeDialogOpen` with `args.source` -> cancel |
| External formatting bar in sync | `ToolbarSettings.UpdatedToolbarStatus` -> update your own buttons |
| Custom slash item | `SlashCommandSettings.ItemSelect` on `args.itemData.command` |
| Strip tracking markup on paste | `AfterPasteCleanup`: rewrite `args.value` |
| Redact data sent to AI | `BeforeAIPromptSend`: edit `args.context.content` |
| Highlight code blocks | `CodeBlockSettings.LanguageChange`: highlight `args.codeBlock` |
| Notify mentioned users | `MentionSettings.MentionInserted` (validate on the server) |

---

## Pitfalls and troubleshooting

- Event helper names are PascalCase (`.BeforeCommandExecute("fn")`) and take the name of a function that is defined on `window`. A function name that does not match a global function never runs.
- Use `BeforeCommandExecute` / `CommandExecuted` for command hooks and `BeforeFileUpload` / `FileUploading` / `FileUploadSuccess` / `FileUploadFailed` / `FileRemoving` for uploads of images, videos and audio.
- Changing `args.value` in `BeforeCommandExecute` works for workflow commands (print, import/export, source code, full screen, `restoreVersion`, `insertAIContent`). For document commands, cancel and run your own `commands()` call instead.
- `CommandExecuted` is not raised for canceled commands; the `commands()` promise still resolves with `status: 'cancelled'`.
- A command whose extension is not loaded does nothing (no event, or `status: 'failed'` / `'noop'`). Check `.Extensions(...)` first.
- `Change` is debounced by `SaveInterval` (default 10 s). For immediate value reads call `getHtml()` / `getDocument()` / `getMarkdown()`, or `save()` to sync `value`.
- `focus` / `blur` `isInteracted` is always `false`; use `args.source` (`'Event'` vs `'Method'`).
- For dropped or pasted images (the editor's own request path), check `readyState` before calling `currentRequest.setRequestHeader` in `BeforeFileUpload` / `FileUploading`; use `customFormData` for extra fields.
- `ToolbarSettings.ItemClicked` is not cancelable and also fires for built-in items.
