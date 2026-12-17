# Editor Value, Content Safety and Paste Cleanup

How to load, read, save and submit content in the ASP.NET MVC Modern Rich Text Editor (`Html.EJS().RichTextEditorUI`), how the `Change` event works, and how content is sanitized on load, paste and source edit.

## Table of Contents
- [Value Formats (ValueFormat)](#value-formats-valueformat)
- [The EditorDocument JSON Shape](#the-editordocument-json-shape)
- [Setting the Value](#setting-the-value)
- [Reading the Content](#reading-the-content)
- [The Change Event and SaveInterval](#the-change-event-and-saveinterval)
- [save()](#save)
- [SelectionChanged Event](#selectionchanged-event)
- [Keeping Server and Client Content in Sync](#keeping-server-and-client-content-in-sync)
- [HTML Form Submission (EnableFormSupport, reset)](#html-form-submission-enableformsupport-reset)
- [Persistence Across Reloads (EnablePersistence)](#persistence-across-reloads-enablepersistence)
- [Placeholder, ReadOnly, Enabled](#placeholder-readonly-enabled)
- [Security and Sanitization](#security-and-sanitization)
- [Paste Cleanup](#paste-cleanup)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view for `ValueFormat` and `EditorExtension`. Client code gets the instance with `document.getElementById('editor').ej2_instances[0]`.

---

## Value Formats (ValueFormat)

`ValueFormat` decides the type of the `Value` property, of `args.value` in the `Change` event, and what `save()` writes.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Value` | `string \| object` | `null` | Editor content in the format named by `ValueFormat` |
| `ValueFormat` | `ValueFormat` (`Html`, `Json`, `Markdown`) | `Json` | Format of `Value`. Any other string throws `EditorConfigurationError` |
| `SaveInterval` | `int` | `10000` | Milliseconds of inactivity after the latest edit before `Change` fires. `0`, negative or `null` falls back to `10000` |
| `Placeholder` | `string` | `''` | Hint text shown while the editor is empty |
| `EnableFormSupport` | `bool` | `false` | Renders a hidden `<textarea>` that carries the value for native form submit/reset |
| `EnablePersistence` | `bool` | `false` | Persists `Value` in `localStorage` (keyed by the host `id`) and restores it on reload |
| `AllowedCssProperties` | `string[]` | long allowlist (see [Security](#security-and-sanitization)) | Inline CSS properties kept when parsing `Value`, `insertContent` and pasted content |

| `ValueFormat` | Type of `Value` | Extension required |
| --- | --- | --- |
| `Json` (default) | `EditorDocument` object | none |
| `Html` | HTML string | none |
| `Markdown` | Markdown string | `EditorExtension.Markdown` (also included in `EditorExtension.Standard`) |

The default is `Json`, not `Html`. When you pass an HTML string, set `.ValueFormat(ValueFormat.Html)`.

Changing `ValueFormat` at runtime converts the current `Value` to the new format.

### HTML

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.value = "<h2>Release notes</h2><p>The editor stores content as <strong>HTML</strong>.</p>";
}

@Html.EJS().RichTextEditorUI("editor").ValueFormat(ValueFormat.Html).Value(ViewBag.value).Render()
```

### Markdown

When you set `Extensions`, list every extension you need. `EditorExtension.Basic` keeps the default formatting tools; `EditorExtension.Markdown` enables Markdown parsing and serialization.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.value = "## Release notes\n\nThe editor stores content as **Markdown**.";
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Markdown })
    .ValueFormat(ValueFormat.Markdown)
    .Value(ViewBag.value)
    .Render()
```

With `EditorExtension.Markdown` loaded, Markdown text pasted into the editor is also converted to formatted content.

---

## The EditorDocument JSON Shape

`EditorDocument` is the editor's structured document. With `ValueFormat.Json` it is what `Value`, `args.value` and `getDocument()` hold.

```typescript
interface EditorDocument {
    type: 'document';
    attrs: Record<string, unknown>;
    marks: EditorMark[];
    schemaVersion: number;   // currently 1
    children: BlockNode[];
}
```

Built-in node and mark types:

| Kind | `type` values | Notes |
| --- | --- | --- |
| Block nodes | `paragraph`, `heading` (`attrs.level` 1-4), `blockquote`, `codeBlock` (`attrs.language`), `orderedList` (`attrs.start`), `bulletList`, `listItem` | Text blocks accept `attrs.align` (`'left' \| 'center' \| 'right' \| 'justify'`), `attrs.indent`, `attrs.lineHeight` |
| Inline nodes | `text` (`text`, `marks`), `hardBreak` | |
| Marks | `bold`, `italic`, `underline`, `strike`, `subscript`, `superscript`, `code`, `link` (`attrs.href`, `target`, `rel`), `textColor` (`attrs.color`), `backgroundColor` (`attrs.color`) | |

Extensions (tables, images, callouts, checklists, etc.) register more node types at runtime. Generate those nodes with the editor (load HTML, then call `getDocument()`).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.value = new {
        type = "document",
        schemaVersion = 1,
        attrs = new { },
        marks = new object[] { },
        children = new object[] {
            new {
                type = "heading",
                attrs = new { level = 2 },
                children = new object[] { new { type = "text", text = "Release notes" } }
            },
            new {
                type = "paragraph",
                children = new object[] {
                    new { type = "text", text = "The editor stores content as a " },
                    new {
                        type = "text",
                        text = "JSON document",
                        marks = new object[] { new { type = "bold" } }
                    },
                    new { type = "text", text = "." }
                }
            }
        }
    };
}

@Html.EJS().RichTextEditorUI("editor").ValueFormat(ValueFormat.Json).Value(ViewBag.value).Render()
```

Tip: to obtain valid JSON for existing content, load it once with `ValueFormat.Html` and read it back with `getDocument()`.

---

## Setting the Value

- Initial content: the `Value` property.
- Replace content later: assign `editor.value = ...`. The editor replaces the whole document (caret and selection are reset).

```javascript
var editor = document.getElementById('editor').ej2_instances[0];

async function loadFromServer() {
    var res = await fetch('/api/article/42');
    editor.value = await res.text(); // ValueFormat is 'html'
}
```

To insert content at the caret without replacing the document, use the command API: `editor.commands().insertContent().content('<p>Snippet</p>').apply()` (`content()` accepts a string or an object). Inserted HTML is parsed with the same schema and CSS allowlist as `Value`.

---

## Reading the Content

All getters read the live document. They do not depend on `ValueFormat` and include edits that have not yet raised `Change`.

| Method | Returns |
| --- | --- |
| `getDocument()` | `EditorDocument \| null` (`null` before the editor is rendered) |
| `getHtml()` | HTML string (`''` before render) |
| `getText()` | Plain text without markup (`''` before render) |
| `getMarkdown()` | Markdown string. Requires `EditorExtension.Markdown`; returns `''` without it |
| `value` (property) | Last committed value in `ValueFormat`. Updated only by `Change` or `save()` |

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
// Needs a <button id="getContent"></button> element on the page.
document.getElementById('getContent').addEventListener('click', function () {
    console.log(editor.getHtml());
    console.log(editor.getText());
    console.log(editor.getDocument());
});
```

Rule of thumb: when the user clicks Save, read `getHtml()` / `getDocument()` / `getMarkdown()` directly rather than relying on `value`, which may lag by up to `SaveInterval`.

---

## The Change Event and SaveInterval

`Change` is debounced:

- It fires `SaveInterval` ms (default `10000`) after the latest document edit. Every new edit restarts the timer, so a burst of typing raises one event.
- When the editor loses focus (blur), a pending change is raised immediately.
- A new `SaveInterval` applies from the next edit; an already scheduled change keeps its delay.
- Before firing, the editor writes the content to `value` (and to the hidden textarea when `EnableFormSupport` is on).

`ChangeEventArgs`:

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'change'` | Event name |
| `value` | `string \| EditorDocument` | Current content in `ValueFormat`; identical to `editor.value` at that moment |
| `action` | `'Insertion' \| 'Deletion' \| 'Moved' \| 'Replaced' \| 'Update' \| 'Unknown'` | Kind of the latest change |
| `affectedNodes` | `EditorNode[]` | Headless-editor nodes touched by the latest change |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .ValueFormat(ValueFormat.Html)
    .SaveInterval(2000)
    .Change("onChange")
    .Render()

<script>
    function onChange(args) {
        console.log(args.action, args.value);
    }
</script>
```

Related: `Focus` / `Blur` events (`FocusEventArgs` / `BlurEventArgs` with `isInteracted`, `event`, `source: 'Event' | 'Method'`), and `focusIn()` / `focusOut()` methods.

---

## save()

`save()` writes the current content into `value` immediately, in the configured format, without raising `Change`.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.save();
console.log(editor.value);
```

Use it before reading `value` (for example before a manual submit) when you do not want to wait for the `Change` timer.

---

## SelectionChanged Event

Fires on every selection move, including caret moves without edits and in read-only mode.

| Field | Type | Description |
| --- | --- | --- |
| `from`, `to` | `number` | Flat document offsets (meaningful for text selections) |
| `empty` | `boolean` | `true` for a collapsed caret |
| `text` | `string` | Selected text, `''` for a caret |
| `selection` | `Selection` | Full model selection; check `selection.type` (text, node, cell, all) before using offsets |
| `docChanged` | `boolean` | `true` when the same transaction also edited the document |

```cshtml
@Html.EJS().RichTextEditorUI("editor").SelectionChanged("onSelectionChanged").Render()

<script>
    function onSelectionChanged(args) {
        if (!args.empty) {
            console.log('Selected: "' + args.text + '" (' + args.from + '-' + args.to + ')');
        }
    }
</script>
```

---

## Keeping Server and Client Content in Sync

The editor owns its document. Treat `Value` as the initial or replacement content.

### Load and save with a server endpoint

Render the saved HTML with `Value`, and post the live content on Save:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .ValueFormat(ValueFormat.Html)
    .Value(ViewBag.value)
    .SaveInterval(1000)
    .Render()

<button id="save">Save</button>

<script>
    var editor = document.getElementById('editor').ej2_instances[0];

    document.getElementById('save').addEventListener('click', async function () {
        // Read the live content: Change may not have fired yet.
        var html = editor.getHtml();
        await fetch('/Home/SaveArticle', {
            method: 'PUT',
            headers: { 'Content-Type': 'text/html' },
            body: html
        });
    });
</script>
```

### Loading a different document (switching records)

Assign through the instance (keeps the same editor and undo history):

```javascript
editor.value = doc.html; // only when the record changes, not on every keystroke
```

Or render a new editor for the record.

### Avoid writing `args.value` back into `value`

- Setting `value` replaces the whole document, so the caret jumps and the selection is lost.
- `Change` is debounced (`SaveInterval`, default 10 s), so a value you write back can be older than what the user typed.
- To accept external updates, compare first and assign only when the content differs: `if (incoming !== editor.getHtml()) { editor.value = incoming; }`.

---

## HTML Form Submission (EnableFormSupport, reset)

With `EnableFormSupport(true)` the editor appends a hidden `<textarea>` to its host element:

- The textarea `name` comes from `HtmlAttributes` `name`, else the host `name` attribute, else the host `id`.
- It is updated on every `Change`. Clicking a submit button blurs the editor, which flushes the pending change before the form posts.
- In JSON format the textarea contains the document as a JSON string.
- A native form `reset` restores the editor to its initial `Value`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.value = "<p>Draft article</p>";
    ViewBag.htmlAttributes = new Dictionary<string, object> { { "name", "article" } };
}

<form id="articleForm" action="/save" method="post">
    @Html.EJS().RichTextEditorUI("editor")
        .EnableFormSupport(true)
        .ValueFormat(ValueFormat.Html)
        .Value(ViewBag.value)
        .HtmlAttributes(ViewBag.htmlAttributes)
        .Render()
    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
</form>
```

`reset()` method: restores the initial `Value` from code (works with or without form support). If no initial value was set, it clears the editor.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
// Needs a <button id="resetContent"></button> element on the page.
document.getElementById('resetContent').addEventListener('click', function () {
    editor.reset();
});
```

For AJAX submits you do not need `EnableFormSupport`; read `getHtml()` in the submit handler. For validation such as "required", check `getText().trim() === ''`.

---

## Persistence Across Reloads (EnablePersistence)

`EnablePersistence(true)` stores `Value` in `localStorage` and restores it on reload. Give each editor a unique, stable `id`, because the storage key is derived from it.

```cshtml
@Html.EJS().RichTextEditorUI("editor").EnablePersistence(true).Render()
```

Only `Value` is persisted, and it is persisted as committed by `Change` / `save()`. For drafts you control (per user, per record, server-side), use your own storage from `Change`.

---

## Placeholder, ReadOnly, Enabled

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Placeholder` | `string` | `''` | Hint shown while empty; hidden once the user types |
| `ReadOnly` | `bool` | `false` | Content cannot be modified; toolbar items are disabled; selection and `SelectionChanged` still work |
| `Enabled` | `bool` | `true` | `false` disables the whole editor (no input, toolbar disabled) |

```cshtml
@Html.EJS().RichTextEditorUI("editor").Placeholder("Start typing your release notes...").Render()
```

---

## Security and Sanitization

The editor protects content in the browser, but a client can send anything. Always validate and sanitize on the server too.

### 1. Schema-limited content

Content is stored as a structured document. Only the nodes, marks and attributes defined by the loaded extensions are kept. Unknown elements and attributes in loaded, inserted or pasted HTML are dropped. Content edited in the source code view is parsed the same way: `<script>` tags, `on*` event attributes and `javascript:` links are removed and the user sees a notice.

Consequence: a content type survives a load only when its extension is loaded. For example, loading HTML containing `<table>` requires `EditorExtension.Table` (or `EditorExtension.Standard`).

### 2. AllowedCssProperties

Controls which inline `style` properties survive parsing of `Value`, `commands().insertContent()` and pasted content.

| Value | Effect |
| --- | --- |
| not set / `null` | Default allowlist (below) |
| array | Replaces the default allowlist |
| `[]` | Keeps only the structural `list-style-type` / `list-style` properties |

Default allowlist: `background`, `background-color`, `border` (and all `border-*` side/width/style/color variants, `border-radius`, `border-collapse`, `border-spacing`), `clear`, `color`, `direction`, `font`, `font-family`, `font-size`, `font-weight`, `font-style`, `font-variant`, `font-variant-caps`, `height`, `letter-spacing`, `word-spacing`, `line-height`, `list-style-type`, `margin` (+ sides), `max-height`, `max-width`, `min-height`, `min-width`, `padding` (+ sides), `table-layout`, `text-align`, `text-decoration`, `text-decoration-line`, `text-transform`, `text-indent`, `vertical-align`, `white-space`, `width`.

Keep layout properties such as `position`, `top`, `left`, `right`, `overflow`, `visibility`, `display` or `flex-direction` out of the list unless required: they can let content escape or alter the editing surface.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@* Keep only colors and alignment from incoming HTML. *@
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .AllowedCssProperties(new string[] { "color", "background-color", "text-align" })
    .Value("<p style=\"color:red; position:fixed; top:0\">Only the color survives</p>")
    .Render()
```

The `AllowedCssProperties` helper method follows the property naming convention; a published MVC sample for it is not available.

### 3. Link protocols

`LinkSettings.AllowedProtocols` (default `['http', 'https', 'mailto', 'tel']`) rejects other schemes such as `javascript:`.

```cshtml
@{
    ViewBag.linkSettingsAllowedProtocols = new string[] { "https" };
}

@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => e.AllowedProtocols(ViewBag.linkSettingsAllowedProtocols))
    .Render()
```

Video and audio URLs are validated by the editor before insertion.

### 4. Paste filtering

`PasteCleanupSettings` `DeniedTags` / `DeniedAttrs` remove extra markup from pasted content (see [Paste Cleanup](#paste-cleanup)).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.pasteCleanupSettingsDeniedTags = new string[] { "iframe", "object", "embed" };
    ViewBag.pasteCleanupSettingsDeniedAttrs = new string[] { "style" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.PasteCleanup })
    .PasteCleanupSettings(e => { e.DeniedTags(ViewBag.pasteCleanupSettingsDeniedTags); e.DeniedAttrs(ViewBag.pasteCleanupSettingsDeniedAttrs); })
    .Render()
```

### 5. Uploads

Restrict `AllowedTypes` and `MaxFileSize` in `ImageSettings`, `VideoSettings` and `AudioSettings`; re-check type and size on the upload endpoint; send auth tokens from `FileUploading`. See the media reference.

### 6. XSS guidance

- Sanitize stored editor HTML on the server (or with a trusted sanitizer) before you render it with `@Html.Raw(...)`; the editor's client-side schema is not a security boundary for content that did not pass through it.
- Storing `json` (`EditorDocument`) gives you a structured tree that is easier to validate server-side (allowed node types, `link` `href` schemes) than free-form HTML. Validate it anyway.
- Keep AI service keys on your server (AI Assist should point to your own endpoint).
- The editor's own `<script>` / `on*` / `javascript:` stripping applies to source-code edits and schema parsing; do not rely on it to clean data coming from other clients.

---

## Paste Cleanup

Paste cleanup detects the source (Word, Excel, PowerPoint, Outlook, OneNote, Google Docs/Sheets, Apple apps, IDEs, Markdown, plain text, web pages), removes unsupported or unsafe markup and keeps the formatting the editor supports.

Required extension: `EditorExtension.PasteCleanup` (included in `EditorExtension.Standard`, not in `EditorExtension.Basic`). No toolbar item.

### PasteCleanupSettings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Prompt` | `bool` | `false` | Shows a dialog on each paste: Keep formatting / Clean formatting / Plain text. A pasted web address is still inserted as a link |
| `PlainText` | `bool` | `false` | Always paste as plain text. Takes precedence over `KeepFormat` |
| `KeepFormat` | `bool` | `true` | Keep supported formatting. `false` removes font, color, size and other appearance styles but keeps paragraphs, headings, lists, tables, links, images, bold/italic. Ignored when `PlainText` is `true` |
| `DeniedTags` | `string[]` | `null` | Tags removed from pasted content (the text inside is kept). Supports `a[href]` (only links with href) and `a[!href]`. `b`/`strong` and `i`/`em` are treated as the same tag |
| `DeniedAttrs` | `string[]` | `null` | Attributes removed from pasted elements, such as `'style'`, `'class'`, `'id'` |

Keyboard: Ctrl+Shift+V (Cmd+Shift+V on macOS) pastes as plain text once, without the prompt.

Show the prompt:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.PasteCleanup })
    .PasteCleanupSettings(e => e.Prompt(true))
    .Render()
```

Always paste plain text:

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.PasteCleanup })
    .PasteCleanupSettings(e => e.PlainText(true))
    .Render()
```

Remove denied tags and attributes:

```cshtml
@{
    ViewBag.pasteCleanupSettingsDeniedTags = new string[] { "iframe", "object", "form" };
    ViewBag.pasteCleanupSettingsDeniedAttrs = new string[] { "class", "id", "title" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.PasteCleanup })
    .PasteCleanupSettings(e => { e.DeniedTags(ViewBag.pasteCleanupSettingsDeniedTags); e.DeniedAttrs(ViewBag.pasteCleanupSettingsDeniedAttrs); })
    .Render()
```

### Paste events

| Event | When | Args (`PasteCleanupArgs`) |
| --- | --- | --- |
| `BeforePasteCleanup` | Before cleanup. Assign `args.value` to replace the raw clipboard HTML | `value`, `pasteSource`, `mode` |
| `AfterPasteCleanup` | After cleanup, before insertion. Assign `args.value` to replace what is inserted | `value`, `pasteSource`, `mode`, `images`, `filesData` |

- `pasteSource`: `'word' | 'excel' | 'googleDocs' | 'googleSheets' | 'outlook' | 'oneNote' | 'apple' | 'ide' | 'markdown' | 'plainText' | 'browser' | 'generic' | 'internal'`.
- `mode`: `'keepFormat' | 'cleanFormat' | 'plainText'`.
- `images` (`PastedImageInfo[]`): `kind` (`'hosted' | 'local' | 'unresolved' | 'rejected'`), `src`, `action` (`'kept' | 'preview' | 'uploadQueued' | 'removed'`), `reason?`.
- `filesData`: local image `File[]` that will be uploaded or stored.
- Both events fire only for HTML pastes; a plain-text paste raises neither. To block content, set `args.value = ''`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.PasteCleanup })
    .AfterPasteCleanup("onAfterPasteCleanup")
    .Render()

<script>
    function onAfterPasteCleanup(args) {
        console.log('Pasted from ' + args.pasteSource + ' as ' + args.mode);
        args.value = args.value.replace(/Confidential/g, '');
        (args.images || [])
            .filter(function (img) { return img.action === 'removed'; })
            .forEach(function (img) { console.warn('Image removed:', img.src, img.reason); });
    }
</script>
```

### Pasted images

Web-hosted images (`http:` / `https:`) are kept. Local images (for example from Word) are uploaded to `ImageSettings.UploadUrl` or stored in the format set by `ImageSettings.SaveFormat`. Pasting a URL over selected text creates a link.

---

## Common Use Cases

### Autosave to the server while typing

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .ValueFormat(ValueFormat.Json)
    .SaveInterval(3000)
    .Change("onChange")
    .Render()

<script>
    function onChange(args) {
        fetch('/Home/SaveDraft/42', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ doc: args.value })   // EditorDocument in json format
        });
    }
</script>
```

### Store JSON, render HTML elsewhere

Keep `ValueFormat.Json` for storage, and call `getHtml()` when you need HTML for email or preview. Load stored JSON back by passing it to `Value`.

### Store Markdown

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })   // includes Markdown
    .ValueFormat(ValueFormat.Markdown)
    .Value(ViewBag.value)
    .Render()
@* read: editor.getMarkdown() *@
```

### Dirty flag and "unsaved changes" prompt

Set a flag in `Change`; also compare `getHtml()` with the last saved HTML on `beforeunload` since `Change` can lag by `SaveInterval`.

### Empty-content check

`editor.getText().trim().length === 0` (HTML of an empty editor is not an empty string).

### Paste only plain text in a comment box

`.PasteCleanupSettings(e => e.PlainText(true))` with `EditorExtension.PasteCleanup` loaded.

### Strip all inline styles from pasted Word content but keep structure

`.PasteCleanupSettings(e => e.KeepFormat(false))`, or `DeniedAttrs` of `style` and `class`.

### Remove links from pasted content

`.PasteCleanupSettings(e => e.DeniedTags(new string[] { "a[href]" }))` (the link text is kept).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| HTML string shows as raw text or fails to load | Default `ValueFormat` is `Json`. Set `.ValueFormat(ValueFormat.Html)` |
| `getMarkdown()` returns `''`, or `ValueFormat.Markdown` content is not parsed | Load `EditorExtension.Markdown` (or `EditorExtension.Standard`) |
| `value` / `args.value` lags behind typing | `Change` is debounced by `SaveInterval` (10 s default). Lower it, call `save()`, or read `getHtml()` |
| Caret jumps to start while typing | `args.value` is written back into `editor.value`. Keep the editor as the owner of its content |
| Tables / images / callouts vanish after loading HTML | Their extensions are not loaded, so the schema drops them. Load the extension or `EditorExtension.Standard` |
| Inline styles disappear on load or paste | Not in `AllowedCssProperties`. Add the property (avoid layout properties) |
| `BeforePasteCleanup` / `AfterPasteCleanup` never fire | `EditorExtension.PasteCleanup` not loaded, or the paste was plain text |
| Form posts empty or stale content | `EnableFormSupport` not set, or no `name` (`HtmlAttributes` `name` / host `name` / `id`) |
| Persistence does not restore | Missing or changing host `id`; `EnablePersistence` must be `true` |
| `EditorConfigurationError: Invalid valueFormat` | `ValueFormat` must be `Html`, `Json` or `Markdown` |
