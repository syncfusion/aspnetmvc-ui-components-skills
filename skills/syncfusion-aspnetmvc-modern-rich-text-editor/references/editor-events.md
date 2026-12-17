# Editor Events in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Change](#change)
- [Created](#created)
- [Destroyed](#destroyed)
- [Focus](#focus)
- [Blur](#blur)
- [BeforeCommandExecute](#beforecommandexecute)
- [CommandExecuted](#commandexecuted)
- [Event Summary](#event-summary)
- [Settings-Level Events](#settings-level-events)
- [File Upload Events](#file-upload-events)
- [API Reference](#api-reference)

The Modern Rich Text Editor raises events to notify your application about user interactions, state changes and content modifications. This guide covers the main editor events and how to handle them in an ASP.NET MVC view.

Bind an event with its helper method and the **name** of a JavaScript function, for example `.Change("onChange")`. Declare the function in a `<script>` block in the same view. The function receives the event arguments as `args`. Event arguments use camelCase field names (`args.action`, `args.cancel`).

---

## Change

The `Change` event is raised when the editor content changes, such as when text is inserted, deleted, moved, replaced or formatted. Its event arguments give the updated value, the type of action performed and the nodes affected by the change.

The following example handles `Change` and logs the action with the first affected node.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "|",
        "BulletList", "NumberedList", "|",
        "Undo", "Redo"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Placeholder("Type to track content changes...")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Change("onChange")
    .Render()

<div id="eventLog">No changes detected yet</div>

<script>
    function onChange(args) {
        var action = args.action || 'Unknown';
        var affectedNodes = args.affectedNodes || [];
        var nodeType = affectedNodes.length > 0 && affectedNodes[0].type ? affectedNodes[0].type : 'None';
        document.getElementById('eventLog').textContent = 'Action: ' + action + ' | Affected Node: ' + nodeType;
    }
</script>
```

`Change` is raised `SaveInterval` milliseconds (default `10000`) after the latest edit, or on blur. See [events.md](events.md#content-events-change-selectionchanged).

---

## Created

The `Created` event is raised after the Rich Text Editor UI component is initialized and rendered. Use it for setup tasks that depend on the editor instance or its rendered DOM elements.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Placeholder("Editor initialized...")
    .Created("onCreated")
    .Render()

<div id="eventStatus">Waiting for created event...</div>

<script>
    function onCreated() {
        document.getElementById('eventStatus').textContent =
            'Editor component created at ' + new Date().toLocaleTimeString();
    }
</script>
```

---

## Destroyed

The `Destroyed` event is raised when the editor is destroyed. Use it to release resources, remove event handlers or reset related state.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Destroyed("onDestroyed")
    .Render()

<button type="button" id="destroyButton">Destroy editor</button>
<div id="eventStatus">Editor component active</div>

<script>
    function onDestroyed() {
        document.getElementById('eventStatus').textContent =
            'Editor component destroyed at ' + new Date().toLocaleTimeString();
    }

    document.getElementById('destroyButton').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].destroy();
    });
</script>
```

---

## Focus

The `Focus` event is raised when the editor receives focus, either through user interaction or a method call (`focusIn()`). Its arguments hold the event name, the DOM focus event and the `source` (`'Event'` or `'Method'`).

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Placeholder("Click in the editor to trigger the focus event...")
    .Focus("onFocus")
    .Render()

<div id="eventStatus">No focus event yet</div>

<script>
    function onFocus(args) {
        document.getElementById('eventStatus').textContent =
            'Focus event triggered at ' + new Date().toLocaleTimeString() + ' (' + args.source + ')';
    }
</script>
```

---

## Blur

The `Blur` event is raised when the editor loses focus, either through user interaction or a method call (`focusOut()`). A pending `Change` notification is raised on blur.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Placeholder("Click to focus or click outside to blur...")
    .Focus("onFocus")
    .Blur("onBlur")
    .Render()

<div id="eventStatus">No event triggered yet</div>

<script>
    function onBlur() {
        document.getElementById('eventStatus').textContent = 'Editor lost focus (Blur event triggered)';
    }

    function onFocus() {
        document.getElementById('eventStatus').textContent = 'Editor received focus (Focus event triggered)';
    }
</script>
```

---

## BeforeCommandExecute

The `BeforeCommandExecute` event is raised before every editor command runs, whether it starts from the toolbar, a keyboard shortcut, a slash command, a dialog or code. Use `args.command` and `args.source` to decide what to do, and set `args.cancel = true` to stop the command.

The following example logs each command before it runs and stops bold when it comes from a keyboard shortcut.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<div id="eventLog"></div>

<script>
    function onBeforeCommandExecute(args) {
        var entry = document.createElement('div');
        entry.textContent = '[' + new Date().toLocaleTimeString() + '] Before: ' + args.command + ' (' + args.source + ')';
        document.getElementById('eventLog').prepend(entry);

        if (args.command === 'bold' && args.source === 'keyboard') {
            args.cancel = true;
        }
    }
</script>
```

See [events.md](events.md#command-lifecycle-beforecommandexecute-and-commandexecuted) for every argument field.

---

## CommandExecuted

The `CommandExecuted` event is raised after a command ran. It is not raised for a command canceled in `BeforeCommandExecute`. Use `args.status` and `args.documentChanged` to run follow-up processing.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .CommandExecuted("onCommandExecuted")
    .Render()

<div id="eventLog">No command executed yet</div>

<script>
    function onCommandExecuted(args) {
        document.getElementById('eventLog').textContent =
            '[' + new Date().toLocaleTimeString() + '] ' + args.command + ': ' + args.status +
            (args.documentChanged ? ' (document changed)' : '');
    }
</script>
```

---

## Event Summary

| Event | Raised when | Helper method |
| --- | --- | --- |
| `change` | Editor content changes (insert, delete, move, replace, format) | `.Change("fn")` |
| `created` | The component is initialized and rendered | `.Created("fn")` |
| `destroyed` | The component is destroyed | `.Destroyed("fn")` |
| `focus` | The editor receives focus | `.Focus("fn")` |
| `blur` | The editor loses focus | `.Blur("fn")` |
| `beforeCommandExecute` | Before an editor command runs | `.BeforeCommandExecute("fn")` |
| `commandExecuted` | After an editor command ran | `.CommandExecuted("fn")` |

The full list of editor events is in [events.md](events.md#quick-reference).

## Settings-Level Events

These events are set inside a settings object with a lambda, for example `.ToolbarSettings(e => e.ItemClicked("fn"))`:

| Settings | Event | Purpose |
| --- | --- | --- |
| `ToolbarSettings` | `ItemClicked` | Fires for every main toolbar click. Branch on `args.item.id` to handle custom items. See [toolbar.md](toolbar.md). |
| `ToolbarSettings` | `UpdatedToolbarStatus` | Fires after the toolbar syncs its state with the current selection. See [toolbar.md](toolbar.md). |
| `SlashCommandSettings` | `ItemSelect` | Fires when the user picks an item from the slash command popup. See [features.md](features.md). |

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("onItemClicked"); })
    .Render()

<script>
    function onItemClicked(args) {
        if (args.item && args.item.id && args.item.id.indexOf('insertSignature') > -1) {
            var editor = document.getElementById('editor').ej2_instances[0];
            editor.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
        }
    }
</script>
```

## File Upload Events

These events are set on the editor for image, video and audio uploads. `args.source` is `'Image'`, `'Video'` or `'Audio'`.

| Event | Purpose |
| --- | --- |
| `FileUploading` | Access the current request and set a request header before the upload is sent. |
| `FileUploadSuccess` | Handle the server response after a successful upload. |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => e.UploadUrl("https://example.com/api/images/upload"))
    .FileUploading("onFileUploading")
    .FileUploadSuccess("onFileUploadSuccess")
    .Render()

<script>
    function onFileUploading(args) {
        args.currentRequest.setRequestHeader('Authorization', 'Bearer YOUR_ACCESS_TOKEN');
    }

    function onFileUploadSuccess(args) {
        console.log(args.source + ' uploaded', args.file);
    }
</script>
```

See [events.md](events.md#file-upload-events) for all file events.

---

## API Reference

### ChangeEventArgs

Arguments passed to the `Change` event.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'change'` | Event name |
| `value` | `string \| EditorDocument` | Current value in the configured `ValueFormat`. Same as `editor.value` at that moment |
| `action` | `DocumentChangeAction` | Semantic action that describes the change (see below) |
| `affectedNodes` | `EditorNode[]` | All headless editor nodes touched by the transaction |

`action` values:
- `'Insertion'`: content was added (typing, paste, insert command)
- `'Deletion'`: content was removed (backspace, delete, remove command)
- `'Moved'`: content was relocated (drag and drop, reorder, move command)
- `'Replaced'`: content was swapped (find and replace, transform)
- `'Update'`: attributes or formatting changed without a structural change (heading level, text color)
- `'Unknown'`: the transaction is too complex to categorize; examine `affectedNodes` for details

`affectedNodes` content by action:
- `'Insertion'`: newly inserted nodes and their ancestors
- `'Deletion'`: nodes that existed before the deletion
- `'Moved'`: relocated nodes
- `'Replaced'`: both old and new nodes
- `'Update'`: mutated nodes
- `'Unknown'`: all nodes with changes (best effort)

### BeforeDialogOpenEventArgs

Arguments passed to `BeforeDialogOpen`.

| Field | Type | Description |
| --- | --- | --- |
| `cancel` | `boolean` | Set `true` to keep the dialog closed |
| `container` | `HTMLElement` | Root container element of the dialog |
| `element` | `Element` | Element of the dialog |
| `maxHeight` | `string` | Maximum height of the dialog |
| `source` | `string` | Editor feature the dialog belongs to, such as `'Link'`, `'Image'` or `'Table'` |
| `target` | `HTMLElement \| string` | Target element of the dialog |

### BeforeDialogCloseEventArgs

Arguments passed to `BeforeDialogClose`.

| Field | Type | Description |
| --- | --- | --- |
| `cancel` | `boolean` | Set `true` to keep the dialog open |
| `closedBy` | `string` | How the dialog was closed: `"close icon"`, `"overlayClick"`, `"escape"` or `"user action"` |
| `container` | `HTMLElement` | Root container element of the dialog |
| `element` | `Element` | Element of the dialog |
| `event` | `Event` | Original event arguments |
| `isInteracted` | `boolean` | Whether the event is triggered by interaction |
| `preventFocus` | `boolean` | Whether to prevent focus from returning to the previously active element |
| `source` | `string` | Editor feature the dialog belongs to |
| `target` | `HTMLElement \| string` | Target element of the dialog |

### EditorComponentEventArgs

Base arguments for events raised by editor sub-components such as dialogs, popups and uploads.

| Field | Type | Description |
| --- | --- | --- |
| `source` | `string` | The editor feature the sub-component belongs to, such as `'Link'`, `'Image'` or `'Table'`. A single handler can branch on `args.source` instead of wiring one function per feature |
