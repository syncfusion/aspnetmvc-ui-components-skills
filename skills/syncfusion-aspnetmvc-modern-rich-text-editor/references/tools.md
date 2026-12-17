# Editor Tools: Find and Replace, Print, Source Code, Word Count, Full Screen, Resize, Import and Export

Utility features of the ASP.NET MVC Modern Rich Text Editor. Each tool is a separate extension (all of them are inside `EditorExtension.Standard`, none are in `EditorExtension.Basic`) plus, usually, a toolbar item string. Loading an extension does not add its toolbar item: add the item to `ToolbarSettings.Items` yourself.

## Table of Contents
- [Quick Reference](#quick-reference)
- [Find and Replace](#find-and-replace)
- [Print](#print)
- [Source Code View](#source-code-view)
- [Word and Character Count](#word-and-character-count)
- [Full-Screen Mode](#full-screen-mode)
- [Resizable Editor](#resizable-editor)
- [Import and Export](#import-and-export)
- [Combined Example](#combined-example)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

N> The samples assume the `Syncfusion.AspNetMvc.RichTextEditorUI` package, a theme and `@Html.EJS().ScriptManager()` are set up, and `@using Syncfusion.EJ2.RichTextEditorUI` in views that use `EditorExtension` or other enums.

---

## Quick Reference

| Tool | `EditorExtension` | Toolbar item(s) | Settings | Client API (`editor.ui...`) | Command names (for `BeforeCommandExecute`) | Default shortcut (`KeyBindings` key) |
| --- | --- | --- | --- | --- | --- | --- |
| Find and replace | `FindReplace` | `FindReplace` | none | none | none (use `BeforeDialogOpen`, `source: 'FindReplace'`) | Ctrl+F (`find`), Ctrl+H (`replace`) |
| Print | `Print` | `Print` | none | `ui.print()` | `print` | none |
| Source code view | `SourceCode` | `SourceCode` | follows `ValueFormat` | `ui.sourceCode.show() / hide() / toggle()` | `showSourceCode`, `hideSourceCode` | Ctrl+Shift+H (`source-code`) |
| Word / character count | `Counter` | none (footer status) | `CounterSettings` | `ui.counter.getCharacterCount() / getWordCount()` | none | none |
| Full screen | `FullScreen` | `FullScreen` | `FullScreenMode` | `ui.fullScreen.enter() / exit() / toggle()` | `enterFullScreen`, `exitFullScreen` | Ctrl+Shift+F (`full-screen`), Esc exits |
| Resize | `Resize` | none (resize handle) | `ResizeSettings` | none | none | none |
| Import / export | `ImportExport` | `Import`, `Export`, `ImportWord`, `ImportHTML`, `ImportMarkdown`, `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | `ImportExportSettings` | `ui.importExport.exportPdf() / exportWord() / exportHtml() / exportMarkdown()` | `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown` | none |

The client API is reached from the editor instance: `var editor = document.getElementById('editor').ej2_instances[0];`. On macOS, `ctrl` in a binding maps to Cmd automatically.

These tools run through `editor.ui.*`; the `commands()` builder has no print or full-screen methods. The command names above appear as `args.command` values in `BeforeCommandExecute` / `CommandExecuted`.

`ui.sourceCode`, `ui.fullScreen`, `ui.importExport` and `ui.counter` are `undefined` when their extension is not loaded; check before calling. `ui.print()` throws an `Error` when `EditorExtension.Print` is not loaded or the editor is not initialized.

---

## Find and Replace

Searches the content, highlights every match, and replaces one match or all matches.

- Extension: `EditorExtension.FindReplace`
- Toolbar item: `FindReplace`
- Open: toolbar button, Ctrl+F (find) or Ctrl+H (replace). A short single-line selection pre-fills the Find box.
- Configured only through the toolbar item, the shortcuts and the dialog events.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "FindReplace" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FindReplace })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Keyboard inside the dialog:

| Action | Keys |
| --- | --- |
| Next match | Enter or Down Arrow |
| Previous match | Shift+Enter or Up Arrow |
| Close | Esc |
| Match case toggle | Alt+C |
| Whole word toggle | Alt+W |
| Find in selection toggle | Alt+L |

Behavior:
- The counter shows "1 of 5"; search wraps from the end back to the start.
- **Replace** replaces the active match and moves to the next; **Replace All** replaces every match as one undo step.
- In a read-only editor the dialog opens and search works, but the Replace box and buttons are disabled.

Change the shortcuts:

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.keyBindings = new { find = "ctrl+shift+f", replace = "ctrl+shift+h" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FindReplace })
    .KeyBindings(ViewBag.keyBindings)
    .Render()
```

Caution: `ctrl+shift+f` is the default `full-screen` key and `ctrl+shift+h` the default `source-code` key. If you load those extensions, reassign or clear the conflicting action too (a duplicate binding among the formatting actions raises `Duplicate editor key binding detected`).

Prevent opening or closing: handle `BeforeDialogOpen` / `BeforeDialogClose` and set `args.cancel = true` when `args.source === 'FindReplace'`.

---

## Print

- Extension: `EditorExtension.Print`
- Toolbar item: `Print`
- API: `editor.ui.print()` (works in read-only and disabled editors; call it from a user action because browsers only open print windows in response to user actions)
- Command: `print` (cancel in `BeforeCommandExecute`)
- The editor cannot tell whether the user printed or canceled in the browser dialog.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Print" };
}

<button id="printButton">Print</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Print })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    // Block printing an empty document.
    function onBeforeCommandExecute(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.command === 'print' && editor.getText().trim() === '') {
            args.cancel = true;
        }
    }

    document.getElementById('printButton').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].ui.print();
    });
</script>
```

---

## Source Code View

Replaces the editing area with the source of the content so users can inspect or edit it.

- Extension: `EditorExtension.SourceCode`
- Toolbar item: `SourceCode`
- Shortcut: Ctrl+Shift+H (`source-code`), press again to return
- API: `editor.ui.sourceCode.show()`, `.hide()`, `.toggle()`
- Commands: `showSourceCode`, `hideSourceCode` (value `{ source: string }`, the edited source)

Source format follows `ValueFormat`:

| `ValueFormat` | Source shown |
| --- | --- |
| `Json` (default) | Formatted JSON of the document |
| `Html` | Formatted HTML |
| `Markdown` | Markdown (requires `EditorExtension.Markdown`; without it, HTML is shown) |

Applying changes:
- When the view closes, the edited source is parsed and applied; undo reverts the whole edit in one step.
- Unsupported or unsafe content (`<script>`, `on*` attributes, `javascript:` links) is removed and the user sees a notice.
- Invalid source (for example a JSON syntax error) keeps the view open and shows the error with its location; content is unchanged.
- In a read-only editor the view opens read-only.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "SourceCode" };
}

<button id="toggleSource">Toggle source</button>

@Html.EJS().RichTextEditorUI("editor")
    .ValueFormat(ValueFormat.Html)
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.SourceCode })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    // Reject source edits that contain an <iframe>.
    function onBeforeCommandExecute(args) {
        if (args.command === 'hideSourceCode' && /<iframe/i.test(args.value.source)) {
            args.cancel = true;
        }
    }

    document.getElementById('toggleSource').addEventListener('click', function () {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (editor.ui.sourceCode) { editor.ui.sourceCode.toggle(); }
    });
</script>
```

---

## Word and Character Count

Shows a live word and character count at the bottom right of the editor.

- Extension: `EditorExtension.Counter`
- No toolbar item
- API: `editor.ui.counter.getCharacterCount()`, `.getWordCount()`

### CounterSettings

| Property | Default | Description |
| --- | --- | --- |
| `Characters` | `{ enable: true, limit: -1, autoTrim: true }` | Character counter |
| `Words` | `{ enable: true, limit: -1, autoTrim: true }` | Word counter |

Each unit takes these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `bool` | `true` | Shows this count in the footer |
| `limit` | `int` | `-1` | Maximum count; negative means no limit. When set, the footer shows `count / limit` |
| `autoTrim` | `bool` | `true` | Trims content that exceeds the limit |

The count turns to a warning state above 85% of the limit and to an error state above 90%. When both units are disabled, the footer is hidden but the API still returns counts.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.counterSettingsCharacters = new { limit = 500, autoTrim = true };
    ViewBag.counterSettingsWords = new { limit = 100 };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Counter })
    .CounterSettings(e => { e.Characters(ViewBag.counterSettingsCharacters); e.Words(ViewBag.counterSettingsWords); })
    .Render()
```

Read the counts from code, for example before saving:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
var characters = editor.ui.counter.getCharacterCount();
var words = editor.ui.counter.getWordCount();
```

Show only the character count:

```cshtml
@{
    ViewBag.counterSettingsWords = new { enable = false };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Counter })
    .CounterSettings(e => e.Words(ViewBag.counterSettingsWords))
    .Render()
```

---

## Full-Screen Mode

Expands the editor to fill the browser window. Content, selection and undo history are kept; the page behind does not scroll while active.

- Extension: `EditorExtension.FullScreen`
- Toolbar item: `FullScreen`
- Shortcut: Ctrl+Shift+F (`full-screen`) to enter, Esc to leave
- API: `editor.ui.fullScreen.enter()`, `.exit()`, `.toggle()` (enter and exit do nothing if already in that state)
- Commands: `enterFullScreen`, `exitFullScreen`

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `FullScreenMode` | `FullScreenMode` = `FullView`, `Document` | `FullView` | `FullView`: content uses the full window width. `Document`: content shown as a centered page. Can change while in full screen |

**Layout and toolbar item**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "FullScreen" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FullScreen })
    .FullScreenMode(FullScreenMode.Document)
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

**Change the shortcut**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.keyBindings = new Dictionary<string, object> { { "full-screen", "ctrl+shift+g" } };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FullScreen })
    .KeyBindings(ViewBag.keyBindings)
    .Render()
```

**Expand from your own button and block full screen on narrow screens**

```cshtml
<button id="expand">Expand</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FullScreen })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        if (args.command === 'enterFullScreen' && window.innerWidth < 600) {
            args.cancel = true;
        }
    }

    document.getElementById('expand').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].ui.fullScreen.toggle();
    });
</script>
```

The full-screen shortcut does nothing while the editor is disabled or read-only.

---

## Resizable Editor

Shows a resize handle so users can drag the editor to a new size.

- Extension: `EditorExtension.Resize`
- No toolbar item

### ResizeSettings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Direction` | `ResizeDirection` = `Vertical`, `Horizontal`, `Both` | `Vertical` | Axes the user can resize |
| `MinWidth` | number or CSS length | `null` | Minimum width (px number or CSS length) |
| `MaxWidth` | number or CSS length | `null` | Maximum width |
| `MinHeight` | number or CSS length | `null` | Minimum height |
| `MaxHeight` | number or CSS length | `null` | Maximum height |

### Resize events

| Event | Fields | Notes |
| --- | --- | --- |
| `ResizeStart` | `element`, `width`, `height`, `cancel` | Set `args.cancel = true` to stop the resize |
| `Resizing` | `element`, `width`, `height`, `originalWidth`, `originalHeight` | Fires continuously while dragging |
| `ResizeStop` | `element`, `width`, `height`, `originalWidth`, `originalHeight` | After the drag ends |

`width` and `height` are the current pixel size; `original*` the size when the resize began. The same events are also raised when the user resizes an image or video in the content; check `args.element` if you only care about the editor.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.resizeSettingsMinHeight = 200;
    ViewBag.resizeSettingsMaxHeight = 800;
    ViewBag.resizeSettingsMinWidth = 400;
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Resize })
    .ResizeSettings(e => {
        e.Direction(ResizeDirection.Both);
        e.MinHeight(ViewBag.resizeSettingsMinHeight);
        e.MaxHeight(ViewBag.resizeSettingsMaxHeight);
        e.MinWidth(ViewBag.resizeSettingsMinWidth);
        e.MaxWidth("100%");
    })
    .ResizeStop("onResizeStop")
    .Render()

<script>
    function onResizeStop(args) {
        localStorage.setItem('editorHeight', String(args.height));
    }
</script>
```

---

## Import and Export

- Extension: `EditorExtension.ImportExport`
- Toolbar items:

| Format | Import item | Export item | Server needed |
| --- | --- | --- | --- |
| Word | `ImportWord` | `ExportWord` | Yes (`serviceUrl`) |
| PDF | none | `ExportPDF` | Yes (`serviceUrl`) |
| HTML | `ImportHTML` (`.html`, `.htm`) | `ExportHTML` | No (browser) |
| Markdown | `ImportMarkdown` (`.md`, needs `EditorExtension.Markdown`) | `ExportMarkdown` | No (browser) |
| All formats in one dropdown | `Import` | `Export` | |

Word import accepts `.doc, .docx, .rtf, .dot, .dotx, .docm, .dotm`.

Imported HTML, Markdown and Word content is inserted at the current selection. To replace the whole document, select all first, or load the file yourself and assign `Value`.

### ImportExportSettings

| Sub-setting | Properties (default) |
| --- | --- |
| `ImportWord` | `serviceUrl` (`null`) |
| `ExportWord` | `serviceUrl` (`null`), `fileName` (`Sample.docx`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `ExportPDF` | `serviceUrl` (`null`), `fileName` (`Sample.pdf`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `ExportHTML` | `fileName` (`Sample.html`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `ExportMarkdown` | `fileName` (`Sample.md`) |

- `stylesheets`: CSS sources (CSS text, a local path or a CDN URL) written into the `style` attribute of each exported element, in order; later entries override earlier ones. `null` uses the built-in content styles.
- `inlineCss`: CSS text applied after all `stylesheets`.
- The file extension is appended to `fileName` if missing.
- Without a `serviceUrl`, Word import and Word and PDF export show a "not configured" message.

### Service contract (Word/PDF)

- Word import: the file is uploaded (multipart, EJ2 Uploader) to `ImportWord.serviceUrl`. The response may be JSON `{ "html": "..." }` or `{ "content": "..." }`, or a raw HTML string.
- Word/PDF export: a `POST` with `Content-Type: application/json` and body `{ html: string, formData?: object[] }` to the `serviceUrl`; the returned file is downloaded as `fileName`.

Point `serviceUrl` at an endpoint on your own server; the samples below use placeholder URLs.

### Events

| Event | Args | Use |
| --- | --- | --- |
| `WordImporting` | EJ2 Uploader uploading args: `fileData`, `customFormData`, `currentRequest` (XMLHttpRequest), `cancel` | Add auth headers to the Word upload, or set `cancel = true` |
| `DocumentExporting` | `name`, `exportType` (`'Word'` or `'PDF'`), `currentRequest` (array of header objects), `customFormData` (array of objects) | Add request headers and extra body data for Word/PDF export |
| `BeforeCommandExecute` | `command` is one of `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown` | Cancel, or change `args.value.html` / `args.value.markdown` / `args.value.fileName` for exports |

`args.value` per command: `importWord` `{ file }`; `importHtml` `{ file, html }`; `importMarkdown` `{ file, markdown }`; `exportWord` / `exportPdf` / `exportHtml` `{ html, fileName }`; `exportMarkdown` `{ markdown, fileName }`.

### Programmatic export

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.ui.importExport.exportPdf();
editor.ui.importExport.exportWord();
editor.ui.importExport.exportHtml();
editor.ui.importExport.exportMarkdown();
```

Imports are user-initiated through the toolbar items (they open a file picker). To import from code, read the file yourself and assign `Value` or call `editor.commands().insertContent().content(html).apply()`.

### Configure services

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.ImportExport })
    .ImportExportSettings(e => {
        e.ImportWord(new { serviceUrl = "https://example.com/api/document/import" });
        e.ExportWord(new {
            serviceUrl = "https://example.com/api/document/exportword",
            fileName = "Report.docx"
        });
        e.ExportPDF(new { serviceUrl = "https://example.com/api/document/exportpdf", fileName = "Report.pdf" });
    })
    .ToolbarSettings(e => e.Items(new string[] { "Bold", "Italic", "|", "Import", "Export" }))
    .Render()
```

### HTML export file name and styles

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.ImportExport })
    .ImportExportSettings(e => e.ExportHTML(new {
        fileName = "Article",
        stylesheets = new string[] { "https://example.com/css/article.css" },
        inlineCss = "body { font-family: Georgia; }"
    }))
    .ToolbarSettings(e => e.Items(new string[] { "ExportHTML" }))
    .Render()
```

### Authentication headers and file name change

Read the token from your own source (for example a value your server renders into the page); `YOUR_ACCESS_TOKEN` is a placeholder.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.ImportExport })
    .ImportExportSettings(e => {
        e.ImportWord(new { serviceUrl = "https://example.com/api/document/import" });
        e.ExportPDF(new { serviceUrl = "https://example.com/api/document/exportpdf" });
    })
    .ToolbarSettings(e => e.Items(new string[] { "Bold", "Italic", "|", "Import", "Export" }))
    .WordImporting("onWordImporting")
    .DocumentExporting("onDocumentExporting")
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    function onWordImporting(args) {
        args.currentRequest.setRequestHeader('Authorization', 'Bearer YOUR_ACCESS_TOKEN');
    }

    function onDocumentExporting(args) {
        args.currentRequest = [{ Authorization: 'Bearer YOUR_ACCESS_TOKEN' }];
        args.customFormData = [{ userId: 'u1' }];
    }

    function onBeforeCommandExecute(args) {
        if (args.command === 'exportHtml') {
            args.value.fileName = 'Article-' + new Date().toISOString().slice(0, 10) + '.html';
        }
    }
</script>
```

---

## Combined Example

A "document editor" setup with all tools, using `EditorExtension.Standard` (which contains every extension in this file):

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "Formats", "BulletFormatList",
        "NumberFormatList", "|", "FindReplace", "SourceCode", "Print", "Import", "Export", "|", "FullScreen"
    };
    ViewBag.counterSettingsCharacters = new { limit = 20000 };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .CounterSettings(e => e.Characters(ViewBag.counterSettingsCharacters))
    .ResizeSettings(e => { e.Direction(ResizeDirection.Vertical); e.MinHeight(300); e.MaxHeight(1200); })
    .ImportExportSettings(e => {
        e.ExportPDF(new { serviceUrl = "/api/document/exportpdf" });
        e.ExportWord(new { serviceUrl = "/api/document/exportword" });
        e.ImportWord(new { serviceUrl = "/api/document/import" });
    })
    .FullScreenMode(FullScreenMode.Document)
    .Height("500px")
    .Render()
```

---

## Common Use Cases

- **Distraction-free writing**: `EditorExtension.FullScreen` + `FullScreenMode(FullScreenMode.Document)` + a "Focus mode" button calling `editor.ui.fullScreen.enter()`.
- **Tweet / SMS length limit**: `EditorExtension.Counter` with `Characters` `{ limit = 280 }` and `Words` `{ enable = false }`; check `editor.ui.counter.getCharacterCount()` before submit.
- **Power users edit raw HTML**: `EditorExtension.SourceCode` + `ValueFormat(ValueFormat.Html)` + `SourceCode` item; validate edits in `BeforeCommandExecute` for `hideSourceCode`.
- **Export to PDF with server auth**: `ExportPDF.serviceUrl` + `DocumentExporting` setting `args.currentRequest = [{ Authorization: ... }]`.
- **Branded HTML export**: `ExportHTML.stylesheets` / `inlineCss`, and rename via `BeforeCommandExecute` (`exportHtml`).
- **Print only non-empty documents**: cancel `print` in `BeforeCommandExecute` when `getText().trim() === ''`.
- **Remember editor height**: `EditorExtension.Resize` + save `args.height` in `ResizeStop`, restore with `.Height(...)`.
- **Keep Ctrl+F for the browser's own find**: clear it with `KeyBindings` `{ find = "" }` (see the editor configuration and keyboard shortcuts references).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item does not appear; console warns `toolbar item "X" was ignored because the "..." extension is not loaded` | Load the matching `EditorExtension` value (or `EditorExtension.Standard`) |
| Extension loaded but no button | Extensions do not add toolbar items; add the item string to `ToolbarSettings.Items` |
| `ui.fullScreen` / `ui.sourceCode` / `ui.counter` / `ui.importExport` is `undefined` | Extension not loaded |
| `ui.print()` throws | `EditorExtension.Print` not loaded, or editor not yet rendered |
| Word import / Word / PDF export shows "not configured" | Set the `serviceUrl` in `ImportExportSettings` |
| `ImportMarkdown` / `ExportMarkdown` does nothing useful | Load `EditorExtension.Markdown` |
| Imported file is inserted in the middle of existing text | Imports insert at the current selection; select all or assign `Value` to replace |
| Ctrl+Shift+F opens find instead of full screen (or vice versa) | Conflicting custom `KeyBindings`; give each action a unique key |
| `ResizeStop` fires when resizing an image | Same events are used for media resize; filter by `args.element` |
| A `KeyBindings` change after render is unreliable | Most shortcuts are registered when the editor renders; set them in the helper chain |
| `KeyBindings` key with a hyphen (`full-screen`) cannot be an anonymous-object member | Use `new Dictionary<string, object> { { "full-screen", "..." } }` |
