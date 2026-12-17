# Methods and Commands

How to control the ASP.NET MVC Modern Rich Text Editor from script: getting the instance, every public method of `RichTextEditorUI`, the complete `commands()` builder API (every chain method, its setters, payload and the extension it needs), the `editor.ui` feature APIs, selection, dialogs and toolbar updates.

Run commands with `editor.commands().<cmd>()...apply()`.

## Table of Contents
- [Getting the editor instance](#getting-the-editor-instance)
- [Method reference](#method-reference)
- [commands(): the command builder](#commands-the-command-builder)
- [Builder reference by feature](#builder-reference-by-feature)
- [Builder method to reported command name](#builder-method-to-reported-command-name)
- [Features without a commands() builder](#features-without-a-commands-builder)
- [editor.ui feature APIs](#editorui-feature-apis)
- [Content: getHtml, getDocument, getText, getMarkdown, save, reset, value](#content-gethtml-getdocument-gettext-getmarkdown-save-reset-value)
- [Focus and selection: focusIn, focusOut, selectRange](#focus-and-selection-focusin-focusout-selectrange)
- [Dialogs: closeDialog and DialogType](#dialogs-closedialog-and-dialogtype)
- [Toolbar: updateToolbarItems](#toolbar-updatetoolbaritems)
- [AI: executeAIPrompt](#ai-executeaiprompt)
- [destroy and inherited methods](#destroy-and-inherited-methods)
- [Common recipes](#common-recipes)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

---

## Getting the editor instance

The editor id is the string passed to `Html.EJS().RichTextEditorUI("editor")`. The rendered element exposes the component instance as `ej2_instances[0]`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button type="button" onmousedown="event.preventDefault()" onclick="makeBold()">Bold</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .Render()

<script>
    function makeBold() {
        var editor = document.getElementById('editor').ej2_instances[0];
        // apply() returns a promise and never rejects
        editor.commands().bold().apply();
    }
</script>
```

- `ej2_instances[0]` is the component instance; all methods below are called on it.
- Call methods after the editor is created: from event handlers, from the `Created` event, or from a script that runs after the page has loaded.
- `onmousedown="event.preventDefault()"` on external buttons keeps the editor selection, so the command applies to the selected text.

---

## Method reference

Public methods and members of `RichTextEditorUI`.

| Member | Signature | Description |
| --- | --- | --- |
| `commands()` | `commands(): CommandExecutor` | Returns a new chainable command builder. See below |
| `ui` | `ui: EditorUi` | Feature APIs: `print()`, `sourceCode`, `fullScreen`, `importExport`, `trackChanges`, `versionHistory`, `comment`, `counter` |
| `getHtml()` | `(): string` | Content as HTML (`''` if not mounted) |
| `getDocument()` | `(): EditorDocument \| null` | Content as an `EditorDocument` JSON object |
| `getText()` | `(): string` | Plain text |
| `getMarkdown()` | `(): string` | Markdown. Requires `EditorExtension.Markdown` (otherwise `''`) |
| `save()` | `(): void` | Writes the current content into `value` (in `ValueFormat`) without raising `Change` |
| `reset()` | `(): void` | Restores the initial `value` (empty document when there is no initial value) |
| `focusIn()` | `(): void` | Focuses the editable element and raises `Focus` (`source: 'Method'`) |
| `focusOut()` | `(): void` | Blurs the editable element, raises a pending `Change` and raises `Blur` |
| `selectRange(range)` | `(range: Range): void` | Selects a DOM `Range` inside the editable element |
| `closeDialog(type)` | `(type: DialogType): void` | Closes the Insert Link / Image / Audio / Video / Table dialog |
| `updateToolbarItems(updates)` | `(updates: ToolbarItemUpdate[]): void` | Adds, removes, shows, hides, enables or disables toolbar items without re-rendering |
| `executeAIPrompt(prompt, context?)` | `(prompt: string, context?: AIPromptContextType): void` | Opens the AI Chat sidebar and sends a prompt. Requires `EditorExtension.AiAssist` |
| `destroy()` | `(): void` | Destroys the editor |
| `value` | property | Read the last saved value or assign a new one to replace the document |

The editor also has the common Syncfusion component members such as `dataBind()`, `refresh()`, `setProperties()`, `addEventListener()` / `removeEventListener()` and `appendTo()`.

---

## commands(): the command builder

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().<command>()[.<setter>(...)...].apply(); // returns Promise<CommandExecutedEventArgs>
```

- Every call to `commands()` returns a fresh `CommandExecutor`; every chain ends with `.apply()`.
- `apply()` raises `BeforeCommandExecute` / `CommandExecuted` with `source: 'api'` and `isInteracted: false`, and resolves with `{ command, status, documentChanged, reason?, ... }`. It never rejects: check `status` (`'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`).
- The command applies to the current selection. If focus moved to another element, restore the selection first (keep it with `preventDefault` on mousedown, or use `selectRange()`).
- The extension that provides the command must be loaded through `.Extensions(...)`. A preset does not change the toolbar, but it does make the commands available.

```javascript
editor.commands().heading2().apply().then(function (result) {
    if (result.status !== 'success') {
        console.warn('heading2 did not apply:', result.status, result.reason);
    }
});
```

---

## Builder reference by feature

Extension column: the `EditorExtension` value that must be loaded. (B) = included in `EditorExtension.Basic` (the default when `.Extensions(...)` is not set), (S) = included in `EditorExtension.Standard`, core = always available.

### Text marks (toggles)

| Chain | Extension | Payload |
| --- | --- | --- |
| `bold().apply()` | `Bold` (B) | none |
| `italic().apply()` | `Italic` (B) | none |
| `underline().apply()` | `Underline` (B) | none |
| `strikethrough().apply()` | `StrikeThrough` (B) | none |
| `inlineCode().apply()` | `InlineCode` (B) | none |
| `subscript().apply()` | `Subscript` (S) | none |
| `superscript().apply()` | `Superscript` (S) | none |
| `uppercase().apply()` | `ToUpperCase` (S) | none |
| `lowercase().apply()` | `ToLowerCase` (S) | none |

### History

| Chain | Extension | Payload |
| --- | --- | --- |
| `undo().apply()` | core | none |
| `redo().apply()` | core | none |

### Fonts, colors, line height

| Chain | Setter | Extension | Payload sent |
| --- | --- | --- | --- |
| `fontName().family('Arial').apply()` | `family(fontName: string)`; `''` clears | `FontFamily` (S) | `{ family }` |
| `fontSize().size('18px').apply()` | `size(sizeValue: string)`; `''` clears | `FontSize` (S) | `{ size }` |
| `fontColor().color('#1D4ED8').apply()` | `color(colorValue: string)` | `FontColor` (S) | `{ color }` |
| `backgroundColor().color('#FFF7C7').apply()` | `color(colorValue: string)` | `BackgroundColor` (S) | `{ color }` |
| `lineHeight().lineHeight('1.5').apply()` | `lineHeight(value: string)`; unitless, `'Default'` clears | `LineHeight` (S) | `{ lineHeight }` |

### Blocks

| Chain | Setter | Extension |
| --- | --- | --- |
| `paragraph().apply()` | - | `Formats` (B) |
| `heading1()` ... `heading4()` `.apply()` | - | `Formats` (B) |
| `blockQuote().apply()` | - | `Quote` (B) |
| `horizontalRule().apply()` | - | `HorizontalRule` (B) |
| `codeBlock().language('typescript').apply()` | `language(lang: string)`; `''` = plain code block | `CodeBlock` (S) |
| `callout().callout('warning').apply()` | `callout(variant: 'info' \| 'warning' \| 'error' \| 'success' \| 'note')`; default `'info'` | `Callout` (S) |
| `collapsible().triggerType('heading').level(2).apply()` | `triggerType('paragraph' \| 'heading')` (default `'paragraph'`), `level(1 \| 2 \| 3 \| 4)` | `Collapsible` (S) |
| `setTextAlign().align('center').apply()` | `align('left' \| 'center' \| 'right' \| 'justify')`; default `'left'` | `Alignment` (S) |
| `indent().apply()` / `outdent().apply()` | - | `IndentOutdent` (S) |

### Lists

| Chain | Setter | Extension |
| --- | --- | --- |
| `numberedList().apply()` | `options({ listType?, keepMarks? })` | `List` (B) |
| `bulletList().apply()` | `options({ listType?, keepMarks? })` | `List` (B) |
| `setListStyle().listType('lower-roman').apply()` | `listType(styleType: string)` | `List` (B) |
| `toggleTaskList().apply()` | - | `Checklist` (S) |

`listType` values (`ListStyleType`): numbered `'none' | 'decimal' | 'lower-alpha' | 'lower-greek' | 'upper-roman' | 'lower-roman' | 'upper-alpha'`; bullet `'none' | 'disc' | 'circle' | 'square'`; plus `'task'`.

```javascript
editor.commands().numberedList().options({ listType: 'upper-alpha' }).apply();
editor.commands().bulletList().options({ listType: 'square', keepMarks: true }).apply();
```

### Formatting tools

| Chain | Setter / argument | Extension |
| --- | --- | --- |
| `clearFormat().apply()` | - (reads `ClearFormatSettings`) | `ClearFormat` (S) |
| `copyFormat(mode?).apply()` | argument `'once' \| 'sticky' \| 'none'`, default `'once'` | `FormatPainter` (S) |
| `pasteFormat().apply()` | - | `FormatPainter` (S) |
| `stopFormatPainter().apply()` | - (keeps the copied format) | `FormatPainter` (S) |
| `clearCopiedFormat().apply()` | - (discards the copied format) | `FormatPainter` (S) |

### Link

`link()` returns a `LinkCommandBuilder`. The default operation is `'insert'`.

| Setter | Signature | Notes |
| --- | --- | --- |
| `url` | `url(urlValue: string)` | Sets both `href` and `url` |
| `href` | `href(hrefValue: string)` | |
| `text` | `text(textValue: string)` | Visible text |
| `displayText` | `displayText(displayValue: string)` | Display text field |
| `title` | `title(titleValue: string \| null)` | Tooltip |
| `target` | `target('_blank' \| '_self' \| string \| null)` | |
| `operation` | `operation('insert' \| 'edit' \| 'remove' \| 'open' \| 'copy')` | `'edit'` updates the link at the selection, `'remove'` unlinks |

Extension: `Link` (B).

```javascript
editor.commands().link().url('https://example.com').text('Example').target('_blank').apply();
editor.commands().link().operation('edit').url('https://example.org').apply();
editor.commands().link().operation('remove').apply();
```

### Table

`table()` returns a `TableCommandBuilder`. Call exactly one configuring method, then `apply()` (the last one wins). Extension: `Table` (S).

| Method | Payload / command | Notes |
| --- | --- | --- |
| `insertTable(payload)` | `insertTable` `{ rows: number, columns: number, withHeaderRow?: boolean }` | Inserts at the selection |
| `insertRowBefore()` / `insertRowAfter()` | `insertRowBefore` / `insertRowAfter` | Selection must be in a table |
| `deleteRow()` | `deleteRow` | |
| `insertColumnLeft()` / `insertColumnRight()` | `insertColumnBefore` / `insertColumnAfter` | |
| `deleteColumn()` | `deleteColumn` | |
| `toggleHeaderRow()` / `toggleHeaderColumn()` | same names | |
| `cellBackground(color: string)` | `tableCellBackground` `{ color }` | Selected cells |
| `verticalAlign('top' \| 'middle' \| 'bottom')` | `setTableCellVerticalAlign` | Selected cells |
| `horizontalAlign('left' \| 'center' \| 'right' \| 'justify')` | `setTableCellHorizontalAlign` | Selected cells |
| `remove()` | `deleteTable` | Deletes the table at the selection |

```javascript
editor.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
editor.commands().table().insertRowAfter().apply();
editor.commands().table().cellBackground('#F1F5F9').apply();
```

Merge and split cells, table styles (dashed borders, alternate rows) and the table and cell properties dialogs run from the table quick toolbar. They raise the commands `mergeCells`, `splitCell`, `toggleTableStyle`, `tableCellProperties` and `setTableProperties`.

### Image

`image()` returns an `ImageCommandBuilder`. Extension: `Image` (S). Configure the builder with one of the methods below before `apply()`.

| Method | Command / payload |
| --- | --- |
| `insertImage(payload: ImageInsertCommand)` | `imageInsert` `{ src: string, alt?, title?, width?: number, height?: number, display?: 'inline' \| 'block', attributes?: Record<string, string> }` |
| `updateImage(payload: ImageUpdateCommand)` | `imageUpdate` `{ target?: { src?, id? }, src?, alt?, title?, width?: number \| null, height?: number \| null, display?, attributes? }` (`null` clears a dimension) |
| `altText(alt: string)` | `altText` |
| `caption()` | `caption` (toggle) |
| `align('left' \| 'center' \| 'right' \| 'none')` | `alignImage` |
| `display('block' \| 'inline')` | `displayImage` |
| `wrapText('left' \| 'right' \| 'none')` | `wrapTextImage` |
| `dimension(width?: number \| null, height?: number \| null)` | `dimensionImage` |
| `replace(src: string)` | `replaceImage` |
| `remove()` | `removeImage` |

Selection-based methods (all except `insertImage`, and `updateImage` with `target`) act on the selected image.

```javascript
editor.commands().image().insertImage({ src: 'https://cdn.example.com/logo.png', alt: 'Logo', width: 200, display: 'block' }).apply();
editor.commands().image().updateImage({ target: { src: 'https://cdn.example.com/logo.png' }, alt: 'Company logo' }).apply();
```

### Video

`video()` returns a `VideoCommandBuilder`. Extension: `Video` (S).

| Method | Command / payload |
| --- | --- |
| `insertVideo(payload)` | `videoInsert` `{ src, sourceType?, title?, display?: 'inline' \| 'block', width?, height?, controls?, autoplay?, loop?, muted? }` |
| `updateVideo(payload)` | `videoUpdate` `{ src?, title? }` |
| `caption()`, `align(...)`, `display(...)`, `wrapText(...)`, `dimension(w?, h?)`, `replace(src)`, `remove()` | `captionVideo`, `alignVideo`, `displayVideo`, `wrapTextVideo`, `dimensionVideo`, `replaceVideo`, `removeVideo` |
| `playback(options)` | `playbackVideo` `{ controls?, autoplay?, loop?, muted?, start?: number \| null }` (one history step) |

### Audio

`audio()` returns an `AudioCommandBuilder`. Extension: `Audio` (S).

| Method | Command / payload |
| --- | --- |
| `insertAudio(payload)` | `audioInsert` `{ src, title?, display?: 'block' \| 'inline', autoplay?, loop?, muted? }` |
| `updateAudio(payload)` | `audioUpdate` `{ src?, title? }` |
| `caption()`, `align(...)`, `display(...)`, `wrapText(...)`, `replace(src)`, `remove()` | `captionAudio`, `alignAudio`, `displayAudio`, `wrapTextAudio`, `replaceAudio`, `removeAudio` |
| `playback(options)` | `playbackAudio` `{ autoplay?, loop?, muted?, preload?: 'none' \| 'metadata' \| 'auto', start?: number \| null }` |

### Insert content

| Chain | Setter | Extension |
| --- | --- | --- |
| `insertContent().content(html).apply()` | `content(content: string \| object)`: an HTML string or a JSON node or document object | core |

Inserts at the selection (replacing selected content). The HTML is parsed with the editor schema and `AllowedCssProperties`; markup that the loaded extensions cannot represent is dropped.

```javascript
editor.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
```

---

## Builder method to reported command name

`args.command` in `BeforeCommandExecute` / `CommandExecuted` (and `result.command`):

| Builder | Reported command |
| --- | --- |
| `fontSize().size()` | `setFontSize` |
| `fontName().family()` | `setFontFamily` |
| `lineHeight().lineHeight()` | `setLineHeight` |
| `toggleTaskList()` | `checklist` |
| `setTextAlign()`, `setListStyle()` | same name |
| `table().insertTable()` / `insertColumnLeft()` / `insertColumnRight()` / `remove()` / `cellBackground()` / `verticalAlign()` / `horizontalAlign()` | `insertTable` / `insertColumnBefore` / `insertColumnAfter` / `deleteTable` / `tableCellBackground` / `setTableCellVerticalAlign` / `setTableCellHorizontalAlign` |
| `image().insertImage()` / `updateImage()` / `align()` / `display()` / `wrapText()` / `dimension()` / `replace()` / `remove()` | `imageInsert` / `imageUpdate` / `alignImage` / `displayImage` / `wrapTextImage` / `dimensionImage` / `replaceImage` / `removeImage` |
| `video().insertVideo()` ... `remove()` | `videoInsert`, `videoUpdate`, `captionVideo`, `alignVideo`, `displayVideo`, `wrapTextVideo`, `dimensionVideo`, `replaceVideo`, `playbackVideo`, `removeVideo` |
| `audio().insertAudio()` ... `remove()` | `audioInsert`, `audioUpdate`, `captionAudio`, `alignAudio`, `displayAudio`, `wrapTextAudio`, `replaceAudio`, `playbackAudio`, `removeAudio` |
| everything else | same name as the builder method |

---

## Features without a commands() builder

| Need | Use |
| --- | --- |
| Print | `editor.ui.print()` (`EditorExtension.Print`) |
| Source code view | `ui.sourceCode.show() / hide() / toggle()` (`EditorExtension.SourceCode`) |
| Full screen | `ui.fullScreen.enter() / exit() / toggle()` (`EditorExtension.FullScreen`) |
| Export | `ui.importExport.exportPdf() / exportWord() / exportHtml() / exportMarkdown()` (`EditorExtension.ImportExport`) |
| Import Word / HTML / Markdown | Toolbar items `ImportWord`, `ImportHTML`, `ImportMarkdown`; or set `value` yourself |
| Comments | `ui.comment.*` (`EditorExtension.Comments`) |
| Track changes | `ui.trackChanges.*` (`EditorExtension.TrackChanges`) |
| Version history | `ui.versionHistory.*` (`EditorExtension.VersionHistory`) |
| Word / character count | `ui.counter.getWordCount() / getCharacterCount()` (`EditorExtension.Counter`) |
| AI prompt | `executeAIPrompt()` (`EditorExtension.AiAssist`) |
| Open the Insert Link / Image / Table dialog | The toolbar item or its keyboard binding |
| Find and replace, emoji picker, mention | Toolbar items and typing |
| Merge / split cells, table styles | Table quick toolbar |

---

## editor.ui feature APIs

Each getter is `undefined` when its extension is not loaded, so check it before use.

| API | Members | Extension |
| --- | --- | --- |
| `ui.print()` | Prints the content. Throws `Error` if the editor is not initialized or `EditorExtension.Print` is not loaded | `Print` (S) |
| `ui.sourceCode` | `show()`, `hide()`, `toggle()` | `SourceCode` (S) |
| `ui.fullScreen` | `enter()`, `exit()`, `toggle()` | `FullScreen` (S) |
| `ui.importExport` | `exportPdf()`, `exportWord()` (post to `ImportExportSettings.ExportPDF` / `ExportWord` `serviceUrl`, download the result), `exportHtml()`, `exportMarkdown()` (local download) | `ImportExport` (S) |
| `ui.counter` | `getCharacterCount(): number`, `getWordCount(): number` | `Counter` (S) |
| `ui.comment` | `getThreads(status?)`, `addThread(content)`, `reply(threadId, content)`, `editMessage(threadId, messageId, content)`, `deleteMessage(threadId, messageId)`, `resolve(threadId)`, `reopen(threadId)`, `selectThread(threadId, setSelection = true)`, `unselectThread()`; `content` is `{ format: 'text' \| 'html', value: string }` | `Comments` |
| `ui.trackChanges` | `enableTrackChanges()`, `disableTrackChanges()`, `getTrackedChanges(filter?)`, `acceptTrackedChanges(ids)`, `rejectTrackedChanges(ids)`, `acceptAllTrackedChanges()`, `rejectAllTrackedChanges()`, `acceptSelectedTrackedChanges()`, `rejectSelectedTrackedChanges()`, `showChangesPanel()`, `hideChangesPanel()` | `TrackChanges` |
| `ui.versionHistory` | `showPanel()`, `hidePanel()`, `togglePanel()`, `createVersion({ name? })`, `getVersions(query?)`, `viewVersion(id)`, `closeVersionView()`, `getVersionHtml(id)`, `restoreVersion(id)`, `renameVersion(id, name)`, `setVersionPinned(id, pinned)`, `deleteVersions(ids)`, `pruneVersions()`, `exportVersion(id)`, `importVersion(data)`, `refresh()` (most return promises) | `VersionHistory` |

`Comments`, `TrackChanges`, `VersionHistory` and `Collaboration` are not in any preset; add them explicitly in `.Extensions(...)`. Details: [collaboration.md](collaboration.md).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button type="button" onclick="toggleFullScreen()">Full screen</button>
<button type="button" onclick="exportPdf()">PDF</button>
<span id="wordCount">0 words</span>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .Render()

<script>
    function getEditor() {
        return document.getElementById('editor').ej2_instances[0];
    }

    function toggleFullScreen() {
        var fullScreen = getEditor().ui.fullScreen;
        if (fullScreen) { fullScreen.toggle(); }
    }

    function exportPdf() {
        var importExport = getEditor().ui.importExport;
        if (importExport) { importExport.exportPdf(); }
    }

    function updateWordCount() {
        var counter = getEditor().ui.counter;
        document.getElementById('wordCount').textContent = (counter ? counter.getWordCount() : 0) + ' words';
    }
</script>
```

---

## Content: getHtml, getDocument, getText, getMarkdown, save, reset, value

| Member | Returns | Notes |
| --- | --- | --- |
| `getHtml()` | `string` | Always current, regardless of `ValueFormat` |
| `getDocument()` | `EditorDocument \| null` | JSON document |
| `getText()` | `string` | Plain text (for empty checks and previews) |
| `getMarkdown()` | `string` | Needs `EditorExtension.Markdown` (S) |
| `value` | `string \| EditorDocument` | Updated when `Change` fires or after `save()`; can lag behind typing |
| `save()` | `void` | Syncs `value` now, no `Change` event |
| `reset()` | `void` | Restores the initial value (also used by form reset when `EnableFormSupport` is on) |

Set content programmatically by assigning `value` in the configured `ValueFormat`. This replaces the whole document.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.value = '<p>Loaded from server</p>';   // ValueFormat.Html
```

See [editor-value.md](editor-value.md) for formats and the `Change` event.

---

## Focus and selection: focusIn, focusOut, selectRange

```javascript
// Select the first paragraph and make it bold.
var editor = document.getElementById('editor').ej2_instances[0];
var paragraph = editor.element.querySelector('p');
if (paragraph) {
    var range = document.createRange();
    range.selectNodeContents(paragraph);
    editor.selectRange(range);
    editor.commands().bold().apply();
}
```

- `selectRange(range: Range)` maps a DOM range inside the editable area to an editor selection. Ranges outside the editor are ignored.
- `focusIn()` focuses the editor and raises `Focus` with `source: 'Method'`; `focusOut()` blurs it, raises a pending `Change`, and raises `Blur`.
- To read the selection, use the `SelectionChanged` event (`from`, `to`, `text`, `empty`).

---

## Dialogs: closeDialog and DialogType

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.closeDialog(ej.richtexteditorui.DialogType.InsertImage);
```

`DialogType` enum values: `InsertLink`, `InsertImage`, `InsertAudio`, `InsertVideo`, `InsertTable` (string values equal the names). Prevent a dialog from opening with `BeforeDialogOpen` (`args.source`), see [events.md](events.md).

---

## Toolbar: updateToolbarItems

`updateToolbarItems(updates: ToolbarItemUpdate[])` changes the toolbar without re-rendering the editor.

| `action` | Fields | Effect |
| --- | --- | --- |
| `'add'` | `index: number`, `item: ToolbarItem` | Inserts a built-in name or custom item at `index` |
| `'remove'` | `index: number`, `itemId: string` | Removes the item |
| `'show'` / `'hide'` | `itemId: string` | Shows / hides |
| `'enable'` / `'disable'` | `itemId: string` | Enables / disables |

`itemId` is the built-in item name (for example `'Bold'`) or the `id` / `actionId` of a custom item. An added item needs its extension loaded.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.updateToolbarItems([
    { action: 'add', index: 0, item: 'Table' },
    { action: 'disable', itemId: 'Bold' },
    { action: 'hide', itemId: 'Italic' }
]);
```

See [toolbar.md](toolbar.md).

---

## AI: executeAIPrompt

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.executeAIPrompt('Summarize this document in three bullet points', 'Document');
```

`context`: `'Auto'` (default: the selection when text is selected, otherwise the document), `'Selection'`, `'Document'`, `'None'`. Raises `BeforeAIPromptSend`. Requires `EditorExtension.AiAssist` and an `AiAssistSettings` provider. See [ai-assist.md](ai-assist.md).

---

## destroy and inherited methods

- `destroy()` removes the editor and releases listeners; `Destroyed` fires afterwards.
- After `destroy()`, `reset()` and other calls return without effect; `ui.print()` throws.

---

## Common recipes

### Insert content at the cursor from an external button

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button type="button" onmousedown="event.preventDefault()" onclick="insertPlaceholder('firstName')">firstName</button>
<button type="button" onmousedown="event.preventDefault()" onclick="insertPlaceholder('orderId')">orderId</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .Render()

<script>
    function insertPlaceholder(name) {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.commands().insertContent().content('<span>{{' + name + '}}</span>').apply();
    }
</script>
```

### Set content programmatically (load a document)

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        fetch('/Home/Article/1').then(function (r) { return r.text(); }).then(function (html) {
            editor.value = html;   // replaces the document
        });
    }
</script>
```

### Toggle bold from an external button with active state

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button type="button" id="boldButton" aria-pressed="false" onmousedown="event.preventDefault()" onclick="toggleBold()">B</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.UpdatedToolbarStatus("onUpdatedToolbarStatus"))
    .Render()

<script>
    function toggleBold() {
        document.getElementById('editor').ej2_instances[0].commands().bold().apply();
    }

    function onUpdatedToolbarStatus(args) {
        document.getElementById('boldButton').setAttribute('aria-pressed', String(args.activeMarks.bold));
    }
</script>
```

To hide the built-in toolbar and keep your own buttons, track the state with `SelectionChanged` or hide the toolbar element with CSS while `UpdatedToolbarStatus` keeps firing; the behavior of `UpdatedToolbarStatus` with `ToolbarSettings.Enable(false)` was not verified.

### Export HTML on save

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .Render()

<button type="button" id="saveButton" onclick="onSave()">Save</button>

<script>
    function onSave() {
        var editor = document.getElementById('editor').ej2_instances[0];
        var saveButton = document.getElementById('saveButton');
        saveButton.disabled = true;
        fetch('/Home/SaveDocument', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ html: editor.getHtml(), text: editor.getText() })
        }).then(function () {
            editor.save();               // sync value without raising Change
            saveButton.disabled = false;
        });
    }
</script>
```

For a downloadable file, call `editor.ui.importExport.exportHtml()` (needs `EditorExtension.ImportExport`; the file name comes from `ImportExportSettings.ExportHTML.fileName`).

### Apply several formats in sequence

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().heading2().apply()
    .then(function () { return editor.commands().setTextAlign().align('center').apply(); })
    .then(function () { return editor.commands().fontColor().color('#0F766E').apply(); });
```

### Insert a table, then style the current cell

```javascript
editor.commands().table().insertTable({ rows: 2, columns: 2, withHeaderRow: true }).apply()
    .then(function () { return editor.commands().table().cellBackground('#E0F2FE').apply(); });
```

### Count words before submit

```javascript
var counter = editor.ui.counter;
var words = counter ? counter.getWordCount() : editor.getText().split(/\s+/).filter(Boolean).length;
```

---

## Pitfalls and troubleshooting

- Forgot `.apply()`: the builder only configures; nothing runs until `apply()`.
- Command does nothing: its extension is not in `.Extensions(...)`, the editor is `ReadOnly` or disabled (`status: 'failed'`, `reason: 'disabled'`), or the selection was lost (an external button took focus; add `onmousedown="event.preventDefault()"`).
- Pass values as strings: `commands().fontSize().size('18px')`.
- Use `toggleTaskList()` for checklists and `fontName().family()` for the font family.
- Configure `table()` and `image()` with a method such as `insertTable({...})` or `insertImage({...})` before `apply()`; without one, `insertTable` / `imageInsert` is dispatched with no payload.
- `ui.fullScreen`, `ui.importExport` and the other feature APIs are `undefined` without their extension; `ui.print()` throws without `EditorExtension.Print`.
- `value` can be stale between `Change` events; read `getHtml()` / `getDocument()` for current content.
- `getMarkdown()` returns `''` without `EditorExtension.Markdown`.
- Get the instance with `document.getElementById('editor').ej2_instances[0]` after the editor is rendered (for example inside an event function, or after `Created`).
