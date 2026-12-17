# Use-Case Recipes for the ASP.NET MVC Modern Rich Text Editor

Complete, copy-ready Razor view and script samples for the editor configurations people build most often. Each recipe lists the extensions it needs, the toolbar / slash items it uses, the view and controller code, a short "Why this config" list and "Variations". Combine recipes freely: every feature is an `EditorExtension` value plus its settings.

## Table of Contents
- [Ground rules for every recipe](#ground-rules-for-every-recipe)
- [1. Minimal comment / chat input](#1-minimal-comment--chat-input)
- [2. Blog / CMS article editor](#2-blog--cms-article-editor)
- [3. Email composer](#3-email-composer)
- [4. Notes / knowledge-base app (Markdown, auto-save)](#4-notes--knowledge-base-app-markdown-auto-save)
- [5. Full document editor](#5-full-document-editor)
- [6. Collaborative review editor (comments, track changes, version history)](#6-collaborative-review-editor-comments-track-changes-version-history)
- [7. Real-time collaborative editor with Yjs](#7-real-time-collaborative-editor-with-yjs)
- [8. AI writing assistant editor](#8-ai-writing-assistant-editor)
- [9. Read-only viewer / edit-preview toggle](#9-read-only-viewer--edit-preview-toggle)
- [10. Form field with validation and reset](#10-form-field-with-validation-and-reset)
- [11. Custom toolbar button, custom slash item, custom command](#11-custom-toolbar-button-custom-slash-item-custom-command)
- [12. Restricted / locked-down editor](#12-restricted--locked-down-editor)
- [13. Localized RTL editor (Arabic)](#13-localized-rtl-editor-arabic)
- [14. Editor inside a modal or tab](#14-editor-inside-a-modal-or-tab)
- [Quick decision table](#quick-decision-table)

## Ground rules for every recipe

- Package: `Syncfusion.AspNetMvc.RichTextEditorUI` (NuGet). Render with `@Html.EJS().RichTextEditorUI("editor").Render()`. Add `@using Syncfusion.EJ2.RichTextEditorUI` to any view that uses enums such as `EditorExtension`, `ValueFormat` or `ToolbarType`. The theme `<link>` and `ej2.min.js` go in the `<head>` of `_Layout.cshtml`, and `@Html.EJS().ScriptManager()` goes before `</body>`.
- Features load through `.Extensions(new EditorExtension[] { ... })`. Omitting `Extensions` (or passing an empty array) loads `EditorExtension.Basic` only (bold, italic, underline, strikethrough, formats/headings, quote, link, lists, inline code, horizontal rule; undo/redo is always on). When you pass `Extensions`, list **everything** you need, for example `new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image }`.
- `EditorExtension.Standard` = basic + emoji, AI Assist, subscript, superscript, font color, background color, alignment, image, video, audio, table, clear format, lower/upper case, font family, font size, line height, code block, callout, checklist, collapsible, indent/outdent, markdown, slash command, import/export, paste cleanup, counter, resize, source code, full screen, print, find & replace, format painter, mention. The optional extensions `EditorExtension.Comments`, `EditorExtension.TrackChanges`, `EditorExtension.VersionHistory` and `EditorExtension.Collaboration` are added on top of a preset.
- A preset does **not** change the toolbar. The default toolbar is `Undo, Redo | Bold, Italic, Underline, Strikethrough | Formats, Quote | NumberFormatList, BulletFormatList | Link | HorizontalLine, InlineCode`. Add every other item to `ToolbarSettings.Items` yourself. An item whose extension is not loaded is dropped with a console warning.
- Complex settings use lambdas: `.ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))`, `.SlashCommandSettings(e => { e.Items(...); e.ItemSelect("fn"); })`. Declare item arrays and objects in the view in a `@{ }` block and pass them with `ViewBag`.
- `ValueFormat` defaults to JSON. Set `.ValueFormat(ValueFormat.Html)` or `ValueFormat.Markdown` (Markdown needs `EditorExtension.Markdown`) whenever you pass or read string content through `Value` / `Change`.
- `Change` fires after `SaveInterval` ms of inactivity (default `10000`) or on blur. To read the latest content at any moment use `getHtml()`, `getText()`, `getMarkdown()` or `getDocument()` on the instance; they include edits that have not raised `Change` yet.
- Client API: `var editor = document.getElementById('editor').ej2_instances[0];` then `editor.commands().bold().apply()`, `editor.ui.print()`, and so on. `apply()` returns a `Promise`.
- **Write the whole helper chain on one line** (`@Html.EJS().RichTextEditorUI("editor").Extensions(...).Render()`). A line that starts with `.Property(...)` after a closed `)` ends the Razor expression, and the rest of the chain is printed on the page as text. Line breaks are safe only inside an open parenthesis or lambda brace. Multi-line chains shown elsewhere in these references must be joined onto one line before use.
- Size properties take **strings with a unit**, not integers: `.Height("500px")`, `.Width("100%")`, `PopupHeight("400px")`. `.Height(500)` fails to compile ("best overloaded method"). When the value comes from `ViewBag`, store a string (`ViewBag.height = "400px";`).
- Events are bound by JavaScript function **name**: `.Change("onChange")`, `.BeforeCommandExecute("onBeforeCommandExecute")`. Declare the function in a `<script>` block in the view.
- Treat the editor as **uncontrolled**: pass an initial `Value`, then read content through the instance or `Change`. Writing `value` back on every change replaces the whole document (and the caret).
- Command hooks are `BeforeCommandExecute` / `CommandExecuted`.
- `Extensions` is read when the editor is created. To switch feature sets, render a different editor (for example, a different view or partial).
- Properties that take JavaScript objects (providers, callbacks such as `canPerform`) are assigned in the `Created` event: `editor.commentSettings.canPerform = ...; editor.dataBind();`.

---

## 1. Minimal comment / chat input

**Extensions:** `Bold`, `Italic`, `Link`, `Emoji`, `Mention`, `Counter`
**Toolbar:** hidden (`ToolbarSettings.Enable(false)`); text quick toolbar `['Bold', 'Italic', '|', 'Link', 'EmojiPicker']` appears on selection.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.quickToolbarSettingsText = new string[] { "Bold", "Italic", "|", "Link", "EmojiPicker" };
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Selma Rose" },
        new { id = "u2", name = "Maria Garcia" },
        new { id = "u3", name = "Robert Chen" }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id" };
    // 500-character hard limit, word counter hidden.
    ViewBag.counterSettingsCharacters = new { enable = true, limit = 500, autoTrim = true };
    ViewBag.counterSettingsWords = new { enable = false };
}

<div class="chat-input">
    @Html.EJS().RichTextEditorUI("editor")
        .Extensions(new EditorExtension[] {
            EditorExtension.Bold, EditorExtension.Italic, EditorExtension.Link,
            EditorExtension.Emoji, EditorExtension.Mention, EditorExtension.Counter
        })
        .ValueFormat(ValueFormat.Html)
        .Placeholder("Write a message. Type @ to mention someone.")
        .Height("120px")
        .ToolbarSettings(e => e.Enable(false))
        .QuickToolbarSettings(e => e.Text(ViewBag.quickToolbarSettingsText))
        .MentionSettings(e => { e.DataSource(ViewBag.mentionSettingsDataSource); e.Fields(ViewBag.mentionSettingsFields); })
        .CounterSettings(e => { e.Characters(ViewBag.counterSettingsCharacters); e.Words(ViewBag.counterSettingsWords); })
        .BeforeKeyAction("onBeforeKeyAction")
        .Render()
    <button type="button" onclick="sendMessage()">Send</button>
</div>

<script>
    function sendMessage() {
        var editor = document.getElementById('editor').ej2_instances[0];
        var text = editor.getText().trim();
        if (!text) { return; }
        fetch('/Chat/Send', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ html: editor.getHtml(), text: text })
        });
        editor.reset();          // restores the initial (empty) value
        editor.focusIn();
    }

    // Enter sends, Shift+Enter keeps the default (new line).
    function onBeforeKeyAction(args) {
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            args.cancel = true;
            sendMessage();
        }
    }
</script>
```

**Why this config**
- Loading individual extensions (no preset) keeps headings, lists, quotes and inline code out of chat messages: their keyboard shortcuts and input rules are not even registered.
- `BeforeKeyAction` fires for `'Enter' | 'Backspace' | 'Delete'` and is cancelable; `args.originalEvent` is the `KeyboardEvent`, so modifiers decide send vs. new line.
- `reset()` restores the value the editor was created with (empty here), so it doubles as "clear after send".
- `CounterSettings.Characters` with `limit` + `autoTrim` enforces the length limit in the editor; validate again on the server.
- `getText()` gives plain text for empty-message checks and notifications; `getHtml()` gives the message body.

**Variations**
- Ctrl/Cmd+Enter to send instead: `if (args.key === 'Enter' && (args.originalEvent.ctrlKey || args.originalEvent.metaKey))`.
- Visible mini toolbar at the bottom: `.ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.Position(ToolbarPosition.Bottom); })` with `ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "Link", "EmojiPicker" };`.
- Read mention IDs for notifications with `MentionSettings.MentionInserted`; use `MentionChar` to change the trigger.
- When a mention or emoji popup is open, verify in your app that Enter selects the popup item before your send logic runs.

---

## 2. Blog / CMS article editor

**Extensions:** `EditorExtension.Standard` (images, tables, code blocks, callouts, slash commands, paste cleanup are all in it).
**Toolbar:** `Formats, Bold, Italic, Underline, InlineCode, Link, NumberFormatList, BulletFormatList, Quote, CodeBlock, Callout, Image, Table, HorizontalLine`.
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Blockquote, Table, Image, Info, Warning, Note`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.articleId = "42";
    ViewBag.initialHtml = "<p>Draft article</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "|", "Bold", "Italic", "Underline", "InlineCode", "|",
        "Link", "|", "NumberFormatList", "BulletFormatList", "|",
        "Quote", "CodeBlock", "Callout", "|", "Image", "Table", "HorizontalLine"
    };
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg", ".webp" };
    ViewBag.codeBlockSettingsLanguages = new object[] {
        new { language = "plaintext", label = "Plain text" },
        new { language = "typescript", label = "TypeScript" },
        new { language = "bash", label = "Bash" },
        new { language = "json", label = "JSON" }
    };
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph", "Heading 1", "Heading 2", "Heading 3", "BulletList", "NumberedList",
        "Blockquote", "Table", "Image", "Info", "Warning", "Note"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .Value(ViewBag.initialHtml)
    .Height("600px")
    .Placeholder("Start writing, or type / for blocks")
    .SaveInterval(1500)
    .ToolbarSettings(e => { e.Type(ToolbarType.Expanded); e.Items(ViewBag.toolbarSettingsItems); })
    .ImageSettings(e => {
        e.UploadUrl("/Images/Upload");       // POST target
        e.RemoveUrl("/Images/Remove");       // called when an uploaded image is removed/replaced
        e.ImageUrl("/uploads/");             // base URL used to build src from the returned file name
        e.AllowedTypes(ViewBag.imageSettingsAllowedTypes);
        e.MaxFileSize(5000000);
        e.Display(ImageDisplayMode.Break);
    })
    .CodeBlockSettings(e => { e.DefaultLanguage("typescript"); e.Languages(ViewBag.codeBlockSettingsLanguages); })
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .FileUploading("onFileUploading")
    .FileUploadFailed("onFileUploadFailed")
    .Change("onChange")
    .Render()

<button type="button" id="saveButton" onclick="saveArticle()">Saved</button>

<script>
    var dirty = false;

    function getToken() { return sessionStorage.getItem('token') || ''; }

    function onFileUploading(args) {
        args.currentRequest.setRequestHeader('Authorization', 'Bearer ' + getToken());
    }

    function onFileUploadFailed(args) {
        console.error(args.source + ' upload failed');
    }

    function onChange() {
        dirty = true;
        document.getElementById('saveButton').textContent = 'Save';
    }

    function saveArticle() {
        var editor = document.getElementById('editor').ej2_instances[0];
        var html = editor.getHtml();
        fetch('/Articles/Save/@ViewBag.articleId', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + getToken() },
            body: JSON.stringify({ html: html })
        }).then(function () {
            dirty = false;
            document.getElementById('saveButton').textContent = 'Saved';
        });
    }
</script>
```

**Why this config**
- `EditorExtension.Standard` already loads image, table, code block, callout, slash command and paste cleanup; only the toolbar and slash lists decide what users see.
- `ValueFormat.Html` is required because `Value` is an HTML string (the default is JSON).
- With `UploadUrl` set, images are POSTed to the server; `ImageUrl` + the returned file name becomes the image `src`. Without `UploadUrl`, images are kept as Blob URLs (lost on reload); set `UploadUrl` for a CMS.
- `FileUploading` exposes `args.currentRequest` (the `XMLHttpRequest`) for auth headers; `BeforeFileUpload` can cancel.
- Save reads `getHtml()` directly, so unsaved edits inside the `SaveInterval` window are included. Sanitize HTML on the server before publishing.

**Variations**
- Store the structured document instead: leave `ValueFormat` at its JSON default and save `editor.getDocument()`.
- Prevent losing work: call `editor.getHtml()` in a `beforeunload` handler when `dirty` is `true`.
- Restrict callout variants in the toolbar: use `'CalloutInfo'`, `'CalloutWarning'`, `'CalloutNote'` as separate items.
- Insert a block programmatically: `editor.commands().callout().callout('warning').apply()`.

---

## 3. Email composer

**Extensions:** `Basic`, `FontFamily`, `FontSize`, `FontColor`, `BackgroundColor`, `Alignment`, `Image`, `PasteCleanup`
**Toolbar:** `FontName, FontSize, FontColor, BackgroundColor | Bold, Italic, Underline | Alignment | NumberFormatList, BulletFormatList | Link, Image | custom "insertSignature"`

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.initialHtml = "<p></p><p>Best regards,<br>Alex Morgan<br>Customer Success</p>";
    ViewBag.toolbarSettingsItems = new object[] {
        "FontName", "FontSize", "FontColor", "BackgroundColor", "|",
        "Bold", "Italic", "Underline", "|", "Alignment", "|",
        "NumberFormatList", "BulletFormatList", "|", "Link", "Image", "|",
        new { actionId = "insertSignature", tooltipText = "Insert signature", text = "Signature" }
    };
    // Email-safe font list.
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Arial", value = "Arial" },
        new { text = "Georgia", value = "Georgia" },
        new { text = "Tahoma", value = "Tahoma" },
        new { text = "Verdana", value = "Verdana" }
    };
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg", ".gif" };
    // Keep formatting from Word/Outlook but drop scripts and embeds.
    ViewBag.pasteCleanupSettingsDeniedTags = new string[] { "script", "iframe", "object", "embed" };
}

<div class="composer">
    <input id="to" placeholder="To" />
    <input id="subject" placeholder="Subject" />
    @Html.EJS().RichTextEditorUI("editor")
        .Extensions(new EditorExtension[] {
            EditorExtension.Basic, EditorExtension.FontFamily, EditorExtension.FontSize,
            EditorExtension.FontColor, EditorExtension.BackgroundColor, EditorExtension.Alignment,
            EditorExtension.Image, EditorExtension.PasteCleanup
        })
        .ValueFormat(ValueFormat.Html)
        .Value(ViewBag.initialHtml)
        .Height("400px")
        .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("onToolbarSettingsItemClicked"); })
        .FontFamily(e => e.Items(ViewBag.fontFamilyItems))
        .ImageSettings(e => {
            e.SaveFormat(ImageSaveFormat.Base64);     // embed images as data URIs (no upload server)
            e.AllowedTypes(ViewBag.imageSettingsAllowedTypes);
            e.MaxFileSize(1048576);
        })
        .PasteCleanupSettings(e => { e.KeepFormat(true); e.DeniedTags(ViewBag.pasteCleanupSettingsDeniedTags); })
        .Render()
    <button type="button" onclick="sendMail()">Send</button>
</div>

<script>
    var signatureHtml = '<p>Best regards,<br>Alex Morgan<br>Customer Success</p>';

    function onToolbarSettingsItemClicked(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.item && args.item.id === 'insertSignature') {
            editor.commands().insertContent().content(signatureHtml).apply();
        }
    }

    function sendMail() {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (!editor.getText().trim()) { return; }
        fetch('/Mail/Send', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                to: document.getElementById('to').value,
                subject: document.getElementById('subject').value,
                html: editor.getHtml(),
                text: editor.getText()
            })
        });
    }
</script>
```

**Why this config**
- `insertContent().content(html).apply()` inserts HTML at the cursor; it is the API for signatures, templates and snippets.
- Custom toolbar items are objects with `actionId`; the editor uses `actionId` as the item `id` when you don't set one, so `ToolbarSettings.ItemClicked` matches on `args.item.id`.
- `ImageSettings.SaveFormat(ImageSaveFormat.Base64)` embeds images without a server (the default, Blob, produces object URLs that are useless in an email).
- Send both `getHtml()` and `getText()` so the mail service can build a multipart (HTML + plain text) message.

**Variations**
- Inline CSS for email clients on the server, with your mail library, before sending.
- Templates dropdown: add several custom items (`actionId = "tplWelcome"`, `"tplFollowUp"`) and switch on `args.item.id`.
- Limit colors: the `FontColor` / `BackgroundColor` properties configure the color picker (see the font-and-color reference).
- Reply mode: set `Value` to `"<p></p><blockquote>" + originalHtml + "</blockquote>"`.

---

## 4. Notes / knowledge-base app (Markdown, auto-save)

**Extensions:** `Basic`, `Checklist`, `Collapsible`, `Markdown`, `SlashCommand`, `Emoji`
**Toolbar:** `Formats, Bold, Italic, InlineCode, Link, BulletFormatList, NumberFormatList, Checklist, Collapsible, Quote, HorizontalLine`
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Checklist, Blockquote, Collapsible Paragraph, Collapsible Heading 2, Emoji`

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.noteId = Request.QueryString["id"] ?? "welcome";
    ViewBag.initialMarkdown = "# Untitled\n\n";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "InlineCode", "Link", "|",
        "BulletFormatList", "NumberFormatList", "Checklist", "|", "Collapsible", "Quote", "HorizontalLine"
    };
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph", "Heading 1", "Heading 2", "Heading 3", "BulletList", "NumberedList", "Checklist",
        "Blockquote", "Collapsible Paragraph", "Collapsible Heading 2", "Emoji"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] {
        EditorExtension.Basic, EditorExtension.Checklist, EditorExtension.Collapsible,
        EditorExtension.Markdown, EditorExtension.SlashCommand, EditorExtension.Emoji
    })
    .ValueFormat(ValueFormat.Markdown)
    .Value(ViewBag.initialMarkdown)
    .SaveInterval(1000)
    .Height("calc(100vh - 80px)")
    .Placeholder("Type / for commands")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .ListSettings(e => e.ChecklistType("Circle"))
    .Change("onChange")
    .Created("onCreated")
    .Render()

<small id="status">Not saved yet</small>

<script>
    var storageKey = 'note:@ViewBag.noteId';

    function onChange(args) {
        localStorage.setItem(storageKey, args.value);   // markdown string
        document.getElementById('status').textContent = 'Saved ' + new Date().toLocaleTimeString();
    }

    function onCreated() {
        var saved = localStorage.getItem(storageKey);
        if (saved) {
            var editor = document.getElementById('editor').ej2_instances[0];
            editor.value = saved;
            editor.dataBind();
        }
    }

    // Flush edits still inside the SaveInterval window when the page closes.
    window.addEventListener('beforeunload', function () {
        var editor = document.getElementById('editor').ej2_instances[0];
        localStorage.setItem(storageKey, editor.getMarkdown());
    });
</script>
```

**Why this config**
- `ValueFormat.Markdown` requires `EditorExtension.Markdown`; `Change` then delivers `args.value` as a Markdown string and `getMarkdown()` returns the same.
- `SaveInterval(1000)` makes `Change` fire one second after typing stops (default is 10 s); blur flushes immediately; `beforeunload` covers the rest.
- Slash items only appear when their extension is loaded: `Checklist` needs `EditorExtension.Checklist`, `Collapsible ...` needs `EditorExtension.Collapsible`, `Emoji` needs `EditorExtension.Emoji`.
- Each note URL renders its own editor, so each note gets its own initial value and undo history.

**Variations**
- Markdown has no standard syntax for collapsible blocks; confirm in your app that collapsible sections round-trip through `getMarkdown()` before relying on it. To keep every node, store `getDocument()` JSON instead (leave `ValueFormat` at its JSON default).
- Server sync: debounce a `fetch` in `onChange` to save to your server, with or without localStorage.
- Built-in persistence: `.EnablePersistence(true)` with a stable editor `id` keeps the value across reloads.
- Add tables / code blocks: append `EditorExtension.Table`, `EditorExtension.CodeBlock` and their `Table` / `CodeBlock` items.

---

## 5. Full document editor

**Extensions:** `EditorExtension.Standard` (covers everything below, including print, find & replace, source code, full screen, counter, import/export).
**Toolbar:** MultiRow with every major group, plus `ImportWord`, `ExportWord`, `ExportPDF`, `Print`, `FindReplace`, `SourceCode`, `FullScreen`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "FontName", "FontSize", "LineHeight", "|",
        "Bold", "Italic", "Underline", "Strikethrough", "Subscript", "Superscript", "InlineCode", "|",
        "FontColor", "BackgroundColor", "FormatPainter", "ClearFormat", "|",
        "Alignment", "Indent", "Outdent", "|", "NumberFormatList", "BulletFormatList", "Checklist", "|",
        "Link", "Image", "Video", "Audio", "Table", "|", "CodeBlock", "Quote", "Callout", "HorizontalLine", "|",
        "ImportWord", "ExportWord", "ExportPDF", "Print", "|", "FindReplace", "SourceCode", "FullScreen"
    };
}

<div class="app-actions">
    <button onclick="exportPdf()">Download PDF</button>
    <button onclick="printDocument()">Print</button>
    <button onclick="toggleFullScreen()">Full screen</button>
    <button onclick="toggleSource()">HTML source</button>
    <button onclick="showCounts()">Count</button> <span id="counts"></span>
</div>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .Value("<h1>Quarterly report</h1><p>Start typing...</p>")
    .Height("720px")
    .FullScreenMode(FullScreenMode.Document)
    .ToolbarSettings(e => { e.Type(ToolbarType.MultiRow); e.Items(ViewBag.toolbarSettingsItems); })
    .ImportExportSettings(e => {
        e.ImportWord(new { serviceUrl = "https://example.com/api/document/import" });
        e.ExportWord(new { serviceUrl = "https://example.com/api/document/exportword", fileName = "Report.docx" });
        e.ExportPDF(new { serviceUrl = "https://example.com/api/document/exportpdf", fileName = "Report.pdf" });
    })
    .ImageSettings(e => { e.UploadUrl("/Images/Upload"); e.ImageUrl("/uploads/"); })
    .DocumentExporting("onDocumentExporting")
    .Render()

<script>
    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    // Word / PDF export request: add an auth header.
    function onDocumentExporting(args) {
        args.currentRequest = [{ Authorization: 'Bearer ' + (sessionStorage.getItem('token') || '') }];
    }

    function exportPdf() { getEditor().ui.importExport.exportPdf(); }
    function printDocument() { getEditor().ui.print(); }
    function toggleFullScreen() { getEditor().ui.fullScreen.toggle(); }
    function toggleSource() { getEditor().ui.sourceCode.toggle(); }

    function showCounts() {
        var counter = getEditor().ui.counter;
        document.getElementById('counts').textContent =
            counter.getWordCount() + ' words, ' + counter.getCharacterCount() + ' characters';
    }
</script>
```

**Why this config**
- `ToolbarType.MultiRow` wraps a long toolbar onto several rows so every item stays visible (`Auto` is the default; `Expanded` and `Scrollable` are the others).
- Word import and Word/PDF export need conversion services (`ImportExportSettings.*.serviceUrl`); HTML/Markdown import/export (`ImportHTML`, `ExportHTML`, `ImportMarkdown`, `ExportMarkdown`) run in the browser. Use `Import` / `Export` for a single dropdown each.
- `editor.ui.*` members (`importExport`, `fullScreen`, `sourceCode`, `counter`) are available when their extension is loaded. `ui.print()` needs `EditorExtension.Print`.
- `EditorExtension.Counter` (in the standard preset) shows word/character counts in the footer automatically.
- `FullScreenMode`: `FullScreenMode.FullView` or `FullScreenMode.Document`.

**Variations**
- Cancel or log Word import: `.WordImporting("fn")` (set `args.cancel = true`); add form fields to exports with `args.customFormData`.
- Paged look: combine with `.CssClass("...")` and your own CSS for the content area.
- Smaller bundle: replace `EditorExtension.Standard` with the exact list (`Basic, Table, Image, ImportExport, Print, FindReplace, SourceCode, FullScreen, Counter, ...`).
- Open find & replace from the `FindReplace` toolbar item; its shortcut is configurable through `KeyBindings`.

---

## 6. Collaborative review editor (comments, track changes, version history)

**Extensions:** `Standard`, `Comments`, `TrackChanges`, `VersionHistory` (the three review extensions are opt-in).
**Toolbar:** `AddComment`, `ViewComments`, `TrackChanges`, `VersionHistory`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI
@using Newtonsoft.Json.Linq

@{
    ViewBag.documentId = Request.QueryString["documentId"] ?? "article-42";
    ViewBag.userId = "u1";
    ViewBag.role = "author";                      // or "reviewer"
    ViewBag.initialHtml = "<p>Draft text to review.</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "Underline", "|", "BulletFormatList",
        "NumberFormatList", "Link", "Table", "|", "AddComment", "ViewComments", "TrackChanges", "VersionHistory"
    };
    // One identity, passed to every review feature.
    ViewBag.commentSettingsUser = new { id = "u1", name = "Alex Morgan" };
    ViewBag.trackChangesSettingsUser = new { id = "u1", name = "Alex Morgan", color = "#2563EB" };
    ViewBag.versionHistorySettingsAutoSnapshot = new { enable = true, debounceMs = 5000 };
    ViewBag.versionHistorySettingsRetention = new { enable = true, maxCount = 100 };
    // Author names / colors can also come from the mention data source.
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Alex Morgan", color = "#2563EB" },
        new { id = "u2", name = "Maria Garcia", color = "#16A34A" }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id", color = "color" };
}

<div class="review-actions">
    <button onclick="acceptAll()">Accept all</button>
    <button onclick="rejectAll()">Discard all</button>
    <button onclick="saveVersion()">Save version</button>
</div>

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments, EditorExtension.TrackChanges, EditorExtension.VersionHistory }).ValueFormat(ValueFormat.Html).Value(ViewBag.initialHtml).Height("700px").ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems)).CommentSettings(e => { e.User(ViewBag.commentSettingsUser); e.DocumentId(ViewBag.documentId); e.CommentChange("onCommentChange"); }).TrackChangesSettings(e => { e.User(ViewBag.trackChangesSettingsUser); e.ChangeResolved("onChangeResolved"); }).VersionHistorySettings(e => { e.Storage(new JRaw("new ej.richtexteditorui.IndexedDbVersionHistoryStorage('review-app')")); e.DocumentId(ViewBag.documentId); e.User(ViewBag.commentSettingsUser); e.AutoSnapshot(ViewBag.versionHistorySettingsAutoSnapshot); e.Retention(ViewBag.versionHistorySettingsRetention); }).MentionSettings(e => { e.DataSource(ViewBag.mentionSettingsDataSource); e.Fields(ViewBag.mentionSettingsFields); }).Created("onCreated").Render()

<script>
    var currentUser = { id: '@ViewBag.userId', role: '@ViewBag.role' };

    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function onCommentChange(args) { console.log('comment', args.action, args.threadId); }
    function onChangeResolved(args) { console.log(args.action, args.resolvedIds); }

    function onCreated() {
        var editor = getEditor();
        // Replace IndexedDb storage with a server-backed provider / RemoteVersionHistoryStorage in production.
        editor.commentSettings.provider = new ej.richtexteditorui.IndexedDbCommentProvider('review-app');
        editor.commentSettings.canPerform = function (action, actor) {
            return action === 'create' || actor.id === currentUser.id || currentUser.role === 'reviewer';
        };
        editor.trackChangesSettings.canResolve = function () { return currentUser.role === 'reviewer'; };
        editor.versionHistorySettings.canPerform = function (action) {
            return action !== 'delete' || currentUser.role === 'reviewer';
        };
        editor.dataBind();
        // Authors start in suggesting mode.
        if (currentUser.role === 'author') { editor.ui.trackChanges.enableTrackChanges(); }
    }

    function acceptAll() { getEditor().ui.trackChanges.acceptAllTrackedChanges(); }
    function rejectAll() { getEditor().ui.trackChanges.rejectAllTrackedChanges(); }
    function saveVersion() { getEditor().ui.versionHistory.createVersion({ name: 'Review round' }); }
</script>
```

**Why this config**
- Comments, track changes and version history are never part of a preset; add each extension and its toolbar item(s).
- Each feature has its own `User` (`CommentSettings.User`, `TrackChangesSettings.User`, `VersionHistorySettings.User`); use the same stable app user ID everywhere. Comment changes require `CommentSettings.User`.
- `commentSettings.canPerform(action, actor)` (`'create' | 'edit' | 'delete' | 'resolve' | 'reopen'`), `trackChangesSettings.canResolve(change, action)` and `versionHistorySettings.canPerform(action)` implement roles. Callback and provider properties are JavaScript objects, so assign them in `Created` and call `editor.dataBind()`.
- Track changes starts off; users toggle it from the `TrackChanges` menu (Ctrl+Shift+Y) or you call `ui.trackChanges.enableTrackChanges()` (here in `Created`).
- `IndexedDbCommentProvider` / `IndexedDbVersionHistoryStorage` keep data in one browser profile only. For multi-user review implement a `CommentProvider` against your server and use `RemoteVersionHistoryStorage`.

**Variations**
- Programmatic comments: `editor.ui.comment.addThread({ format: 'text', value: 'Please check this figure.' })` (the selection is the anchor), `resolve(threadId)`, `getThreads('open')`.
- Reviewers who may still comment: comment changes are refused when the editor is read-only, so keep `ReadOnly` off and use `canPerform` / `BeforeCommandExecute` to restrict editing.
- Changes panel: `ui.trackChanges.showChangesPanel()`; versions panel: `ui.versionHistory.showPanel()`.
- Live co-editing: add recipe 7 (`EditorExtension.Collaboration`); then use `RemoteVersionHistoryStorage` (browser-only storage is rejected in collaborative mode).

---

## 7. Real-time collaborative editor with Yjs

**Extensions:** `Standard`, `Collaboration` (opt-in). Requires `npm install yjs y-websocket` (Yjs `>=13.5.38 <14`), a script bundle that exposes `Y` and `WebsocketProvider` to the page, and a y-websocket (or other provider) server.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.room = Request.QueryString["room"] ?? "article-42";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "Underline", "|",
        "BulletFormatList", "NumberFormatList", "Checklist", "|", "Link", "Image", "Table"
    };
    ViewBag.collaborationSettingsCursor = new { user = new { id = "u1", name = "Alex Morgan", color = "#2563EB" } };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Collaboration })
    .Height("600px")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .CollaborationSettings(e => {
        e.Cursor(ViewBag.collaborationSettingsCursor);
        e.AvatarPosition("Right");
        e.MaxVisibleUsers(4);
    })
    .Created("onCreated")
    .Render()

<script>
    // One Yjs doc and provider per room; the room name must match on every client.
    var doc = new Y.Doc();
    var provider = new WebsocketProvider('wss://example.com/collab', '@ViewBag.room', doc);

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.collaborationSettings.yjs = Y;
        editor.collaborationSettings.fragment = doc.getXmlFragment('prosemirror');   // same name on every client
        editor.collaborationSettings.awareness = provider.awareness;
        editor.collaborationSettings.synced = new Promise(function (resolve) {
            provider.once('sync', function () { resolve(); });
        });
        editor.dataBind();
    }

    window.addEventListener('beforeunload', function () {
        provider.destroy();
        doc.destroy();
    });
</script>
```

**Why this config**
- Do **not** set `Value`: the shared Yjs fragment is the source of truth. Persist content on the Yjs server.
- `Yjs`, `Fragment`, `Awareness` and `Synced` are JavaScript objects, so they are assigned in `Created` followed by `editor.dataBind()`.
- `Awareness` + `Cursor.user` drive remote cursors and the collaborators bar (`AvatarPosition`: `'Left' | 'Center' | 'Right'`; `MaxVisibleUsers` default 3).
- Every client must load the **same extensions**, server URL, room name and `Fragment` name; a client with fewer extensions becomes read-only and stops syncing.
- Undo/redo only affect the local user's edits.

**Variations**
- Shared comments: add `EditorExtension.Comments`, call `e.Comments(true)` in `CollaborationSettings` and **don't** set `CommentSettings.Provider` (a provider takes precedence and disables Yjs sharing). `Synced` must resolve before comments can change.
- Track changes: add `EditorExtension.TrackChanges`; pending changes sync with the content, nothing else to configure.
- Version history: add `EditorExtension.VersionHistory` and set the storage at initial render (never in `Created`): `.VersionHistorySettings(v => v.Storage(new JRaw("new ej.richtexteditorui.OfflineQueueVersionHistoryStorage({ remote: new ej.richtexteditorui.RemoteVersionHistoryStorage({ baseUrl: 'https://example.com/api/history' }) })")))` with `@using Newtonsoft.Json.Linq` (browser-only storage fails with `operationFailed`, `operation: 'init'`).
- Two copies of Yjs on the page cause "fragment comes from another Yjs copy"; make sure the bundle contains a single `yjs`.

---

## 8. AI writing assistant editor

**Extensions:** `Basic`, `AiAssist` (also part of `Standard`). Provider classes come from `@syncfusion/ej2-interactive-chat` (`ej.interactivechat`).
**Toolbar:** `AIAssist` (chat panel in the sidebar), `AIQuickActions` (menu of one-click prompts).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "AIQuickActions", "AIAssist", "|", "Undo", "Redo", "|", "Formats", "Bold", "Italic", "|",
        "BulletFormatList", "NumberFormatList", "Link"
    };
    ViewBag.aiAssistSettingsModels = new object[] {
        new { id = "gpt-4o", name = "GPT-4o" },
        new { id = "gpt-4o-mini", name = "GPT-4o mini" }
    };
    ViewBag.aiAssistSettingsPromptSuggestions = new string[] {
        "Summarize this document", "Suggest a title", "Fix grammar and spelling"
    };
    ViewBag.aiAssistSettingsQuickActions = new object[] {
        new { id = "improve", text = "Improve writing", prompt = "Improve the writing of the text", context = "Selection" },
        new {
            id = "tone",
            text = "Change tone",
            items = new object[] {
                new { id = "formal", text = "Formal", prompt = "Rewrite the text in a formal tone", context = "Selection" },
                new { id = "friendly", text = "Friendly", prompt = "Rewrite the text in a friendly tone", context = "Selection" }
            }
        },
        new { separator = true },
        new { id = "summary", text = "Summarize document", prompt = "Summarize this document", context = "Document" }
    };
    ViewBag.aiAssistSettingsAttachmentSettings = new { enable = false };
}

<button onclick="fixGrammar()">Fix grammar</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.AiAssist })
    .ValueFormat(ValueFormat.Html)
    .Value("<p>Draft your text here, select it and pick an AI action.</p>")
    .Height("560px")
    .AiAssistSettings(e => {
        e.Models(ViewBag.aiAssistSettingsModels);
        e.SelectedModel("gpt-4o-mini");
        e.PromptPlaceholder("Ask AI to write, rewrite or summarize...");
        e.PromptSuggestions(ViewBag.aiAssistSettingsPromptSuggestions);
        e.QuickActions(ViewBag.aiAssistSettingsQuickActions);
        e.AttachmentSettings(ViewBag.aiAssistSettingsAttachmentSettings);
    })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .BeforeAIPromptSend("onBeforeAIPromptSend")
    .AiResponseError("onAiResponseError")
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        // The URL is YOUR server route; it adds the API key and forwards to the AI service. Never ship keys to the browser.
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/chat' });
        editor.dataBind();
    }

    function fixGrammar() {
        document.getElementById('editor').ej2_instances[0].executeAIPrompt('Fix grammar and spelling', 'Selection');
    }

    function onBeforeAIPromptSend(args) {
        if (args.context.content.length > 20000) { args.cancel = true; }   // guard token cost
    }

    function onAiResponseError(args) {
        console.error('AI error', args.code, args.error);
    }

    function onBeforeCommandExecute(args) {
        if (args.command === 'insertAIContent') {
            console.log('Inserting AI response, mode:', args.value.mode);   // 'Insert' | 'Replace'
        }
    }
</script>
```

**Why this config**
- `AiAssistSettings.Provider` is required for prompts to work. Assign it in `Created` and point it at your own server route that holds the API key (backend proxy).
- Quick actions use `context`: `'Selection' | 'Document' | 'None' | 'Auto'`; `items` makes a submenu, `{ separator = true }` a divider.
- `executeAIPrompt(prompt, context?)` opens AI Chat and sends a prompt from your own UI (context defaults to `'Auto'`).
- Inserting a response is a normal command (`'insertAIContent'`); inspect or cancel it in `BeforeCommandExecute`; it is undoable.
- `BeforeAIPromptSend` (cancelable; `prompt`, `context`, `skill`, `connectors`, `quickAction`) is the place for quotas and PII checks.

**Variations**
- Fully custom backend protocol: assign a `CallbackTransport` subclass from `@syncfusion/ej2-interactive-chat` as `provider`; its callback receives `(req, sink)` and streams with `sink.started(id)`, `sink.text(chunk)`, `sink.finish('complete')`, honoring `sink.cancelled` / `sink.onCancel` (see the interactive-chat docs for the full contract).
- Store chat history on your server with `persistenceAdapter` (default stores in local storage; `LocalPersistence` from interactive-chat takes a key).
- Hide history / enable dictation: `e.EnableHistory(false)`, `e.EnableSpeechToText(true)`.
- Using `EditorExtension.Standard`? AI Assist is already loaded; still set the provider and add the two toolbar items.

---

## 9. Read-only viewer / edit-preview toggle

**Extensions:** whatever the content needs to render (content with tables needs `EditorExtension.Table`, etc.). Use the same set as the authoring editor, typically `EditorExtension.Standard`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.html = "<h2>Release notes</h2><p>This content is shown in preview mode.</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "Underline", "|", "Link", "Image", "Table"
    };
}

<button id="modeButton" type="button" onclick="toggleMode()">Edit</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .Value(ViewBag.html)
    .ReadOnly(true)
    .CssClass("article-preview")
    .ToolbarSettings(e => { e.Enable(false); e.Items(ViewBag.toolbarSettingsItems); })
    .Render()

<script>
    var editing = false;

    function toggleMode() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editing = !editing;
        editor.readOnly = !editing;
        editor.toolbarSettings.enable = editing;
        editor.cssClass = editing ? '' : 'article-preview';
        editor.dataBind();
        document.getElementById('modeButton').textContent = editing ? 'Preview' : 'Edit';
    }
</script>
```

**Why this config**
- `ReadOnly` keeps content selectable/copyable but not editable, and disables toolbar items; it can be toggled at runtime.
- Hiding the toolbar (`ToolbarSettings.Enable(false)`) gives a clean viewer; toggling both properties switches modes without re-rendering, so content and undo history stay.
- `.Enabled(false)` disables the whole component (greyed out, not focusable); use it for "form field disabled", not for previews.
- Load the same extensions as the authoring side; content nodes whose extension isn't loaded are not kept.

**Variations**
- Static rendering without an editor instance: output saved HTML into a `div` after sanitizing it on the server (for example with HtmlSanitizer) and include the theme's content CSS; cheaper for long lists.
- Pure viewer with no chrome and no quick toolbars: also set `.QuickToolbarSettings(e => e.Enable(false))`.
- Read-only for some users, comment-only for others: see recipe 6.

---

## 10. Form field with validation and reset

**Extensions:** `Basic`, `Counter` (for the length rule).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.htmlAttributes = new Dictionary<string, object> {
        { "name", "description" },
        { "aria-labelledby", "desc-label" }
    };
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "|", "BulletFormatList", "NumberFormatList", "|", "Link"
    };
    ViewBag.counterSettingsCharacters = new { limit = 2000 };
    ViewBag.counterSettingsWords = new { enable = false };
}

<form id="feedbackForm" action="/Feedback/Save" method="post" novalidate>
    <label>Title <input name="title" id="title" required /></label>
    <label id="desc-label">Description</label>
    @Html.EJS().RichTextEditorUI("editor")
        .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Counter })
        .EnableFormSupport(true)
        .ValueFormat(ValueFormat.Html)
        .SaveInterval(500)
        .Height("250px")
        .Placeholder("Describe the issue")
        .HtmlAttributes(ViewBag.htmlAttributes)
        .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
        .CounterSettings(e => { e.Characters(ViewBag.counterSettingsCharacters); e.Words(ViewBag.counterSettingsWords); })
        .Change("onChange")
        .Blur("onBlur")
        .Render()
    <div id="fieldError" role="alert" class="field-error"></div>
    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
</form>

<script>
    var touched = false;

    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function validate() {
        var text = getEditor().getText().trim();
        if (!text) { return 'Description is required.'; }
        if (text.length < 20) { return 'Please write at least 20 characters.'; }
        return null;
    }

    function showError() {
        var message = validate();
        var editorElement = document.getElementById('editor');
        document.getElementById('fieldError').textContent = message || '';
        editorElement.setAttribute('aria-invalid', String(!!message));
        editorElement.classList.toggle('e-error', !!message);
        return message;
    }

    function onChange() { if (touched) { showError(); } }
    function onBlur() { touched = true; showError(); }

    document.getElementById('feedbackForm').addEventListener('submit', function (e) {
        touched = true;
        if (showError()) {
            e.preventDefault();
            getEditor().focusIn();
        }
    });

    document.getElementById('feedbackForm').addEventListener('reset', function () {
        touched = false;
        document.getElementById('fieldError').textContent = '';
    });
</script>
```

**Why this config**
- Validate with `getText().trim()`: `getHtml()` of an "empty" editor still contains an empty paragraph.
- Read content at submit time from the instance; it includes edits not yet reported by `Change`.
- `EnableFormSupport(true)` + `htmlAttributes` `name` renders a hidden `<textarea name="description">` kept in sync on each `Change`, and binds the form's native `reset` to the editor, which restores the initial value. Use `ValueFormat.Html` so the submitted value is HTML.
- `Blur` flushes pending `Change` and is the natural "touched" moment.
- `CssClass` / `HtmlAttributes` carry error styling and ARIA state.
- On the server, bind the posted `description` field and validate again. ASP.NET MVC rejects potentially dangerous markup in posted values by default, so mark the action parameter or property with `[AllowHtml]` / `[ValidateInput(false)]` only for this field and sanitize the HTML before storing it.

**Variations**
- Submit with `fetch`: call `editor.getHtml()` and send it as JSON.
- Clear from code: `editor.reset()` restores the initial value (or clears the editor when none was given).
- Disable while submitting: `editor.enabled = false; editor.dataBind();` or `editor.readOnly = true; editor.dataBind();`.

---

## 11. Custom toolbar button, custom slash item, custom command

**Extensions:** `EditorExtension.Standard` (for slash commands). Custom items need no extension.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new object[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "|",
        new { actionId = "meetingTemplate", text = "Template", tooltipText = "Insert meeting template" },
        new { actionId = "insertDate", text = "Date", tooltipText = "Insert today's date" },
        new { actionId = "h2", text = "H2", tooltipText = "Heading 2" }
    };
    ViewBag.slashCommandSettingsItems = new object[] {
        "Paragraph", "Heading 1", "Heading 2", "BulletList", "Table",
        new {
            text = "Meeting notes",
            command = "meetingTemplate",
            iconCss = "e-icons e-description",
            type = "Templates",
            description = "Insert the meeting-notes template"
        },
        new {
            text = "Today",
            command = "insertDate",
            iconCss = "e-icons e-day",
            type = "Templates",
            description = "Insert today's date"
        }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ValueFormat(ValueFormat.Html)
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("onToolbarSettingsItemClicked"); })
    .SlashCommandSettings(e => { e.Items(ViewBag.slashCommandSettingsItems); e.ItemSelect("onSlashCommandSettingsItemSelect"); })
    .Render()

<script>
    var meetingTemplate =
        '<h2>Meeting notes</h2><p><strong>Date:</strong> </p><h3>Attendees</h3><ul><li><p></p></li></ul>' +
        '<h3>Action items</h3><ul><li><p></p></li></ul>';

    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function insertTemplate() {
        getEditor().commands().insertContent().content(meetingTemplate).apply();
    }

    function insertDate() {
        getEditor().commands().insertContent().content(new Date().toLocaleDateString()).apply();
    }

    function onToolbarSettingsItemClicked(args) {
        switch (args.item && args.item.id) {
            case 'meetingTemplate': insertTemplate(); break;
            case 'insertDate': insertDate(); break;
            case 'h2': getEditor().commands().heading2().apply(); break;
        }
    }

    function onSlashCommandSettingsItemSelect(args) {
        if (args.itemData.command === 'meetingTemplate') { insertTemplate(); }
        if (args.itemData.command === 'insertDate') { insertDate(); }
    }
</script>
```

**Why this config**
- Custom toolbar items are `{ actionId, text?, tooltipText?, prefixIcon? }` (plus other ej2 toolbar `ItemModel` fields); the item id defaults to `actionId`; `ToolbarSettings.ItemClicked` reports clicks (use `BeforeCommandExecute` to cancel built-in commands).
- Custom slash items are `{ text, command, iconCss, type, description? }`; handle them in `SlashCommandSettings.ItemSelect` via `args.itemData.command` (`args.cancel` is available).
- `commands()` builders cover built-ins: `heading1()`-`heading4()`, `paragraph()`, `bold()`, `link().url(...).text(...)`, `fontColor().color('#d00')`, `setTextAlign().align('center')`, `table().insertTable({...})`, `insertContent().content(...)`, and so on. Always end with `.apply()`.
- A custom command is a function that runs one or more builders, as `insertTemplate()` does above; call it from a toolbar item, a slash item or a button on the page.

**Variations**
- Custom items in quick toolbars: add the same `{ actionId = ... }` objects to `QuickToolbarSettings.Text`, `Link`, `Image`, `Table`, `Video`, `Audio`.
- Enable/disable a custom item at runtime: `editor.updateToolbarItems([{ action: 'disable', itemId: 'meetingTemplate' }])` (`'add' | 'remove' | 'show' | 'hide' | 'enable' | 'disable'`).
- Reflect formatting state on your own buttons: `ToolbarSettings.UpdatedToolbarStatus` gives `activeMarks`, `blockFormats`, `styles`.
- Rebind built-in shortcuts with the `KeyBindings` property (see the keyboard-shortcuts reference).

---

## 12. Restricted / locked-down editor

**Extensions (allow-list):** `Bold`, `Italic`, `Underline`, `Link`, `List`, `PasteCleanup`. Nothing else is loaded, so nothing else can be created by shortcuts, input rules or paste.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "BulletList", "NumberedList", "|", "Link"
    };
    ViewBag.quickToolbarSettingsLink = new string[] { "Open", "Edit", "Remove" };
    // Paste as plain text and strip dangerous tags/attributes.
    ViewBag.pasteCleanupSettingsDeniedTags = new string[] { "script", "iframe", "object", "embed", "style" };
    ViewBag.pasteCleanupSettingsDeniedAttrs = new string[] { "style", "class", "id", "onclick", "onerror" };
    // Only https and mailto links; https is prefixed when the user types "example.com".
    ViewBag.linkSettingsAllowedProtocols = new string[] { "https", "mailto" };
    // Keep only these inline CSS properties in value / insertContent / paste.
    ViewBag.allowedCssProperties = new string[] { "text-align" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] {
        EditorExtension.Bold, EditorExtension.Italic, EditorExtension.Underline,
        EditorExtension.Link, EditorExtension.List, EditorExtension.PasteCleanup
    })
    .ValueFormat(ValueFormat.Html)
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.EnableFloating(false); })
    .QuickToolbarSettings(e => e.Link(ViewBag.quickToolbarSettingsLink))
    .PasteCleanupSettings(e => { e.PlainText(true); e.DeniedTags(ViewBag.pasteCleanupSettingsDeniedTags); e.DeniedAttrs(ViewBag.pasteCleanupSettingsDeniedAttrs); })
    .LinkSettings(e => {
        e.AllowedProtocols(ViewBag.linkSettingsAllowedProtocols);
        e.DefaultProtocol("https");
        e.AutoPrependProtocol(true);
        e.DefaultTarget("_blank");
    })
    .AllowedCssProperties(ViewBag.allowedCssProperties)
    .InteractionSettings(e => { e.EnableAutoFormat(false); e.EnableTabKeyIndent(false); })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    // Last line of defense: block anything not on the allow-list, whatever its source.
    var allowedCommands = ['bold', 'italic', 'underline', 'link', 'bulletList', 'numberedList', 'undo', 'redo'];

    function onBeforeCommandExecute(args) {
        if (args.source !== 'api' && allowedCommands.indexOf(args.command) === -1) {
            console.warn('Blocked command', args.command, 'from', args.source);
            args.cancel = true;
        }
    }
</script>
```

**Why this config**
- The extension list is the real allow-list: a feature whose extension isn't loaded has no toolbar item, no shortcut, no input rule, and its nodes are dropped from loaded/pasted content.
- `PasteCleanupSettings`: `PlainText(true)` pastes text only; `KeepFormat(false)` keeps structure but drops styling; `DeniedTags` / `DeniedAttrs` strip specific markup; `Prompt(true)` asks the user each time. Paste cleanup requires `EditorExtension.PasteCleanup`.
- `AllowedCssProperties` replaces the default CSS allow-list for the value, `insertContent()` and paste; an empty array keeps only `list-style-type` / `list-style`.
- `LinkSettings.AllowedProtocols` (default `['http', 'https', 'mailto', 'tel']`) rejects other schemes such as `javascript:`.
- `BeforeCommandExecute` sees `command`, `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`) and can cancel. Confirm the exact command names in the allow-list (`'bulletList'`, `'numberedList'`, `'link'`) by logging `args.command` in `CommandExecuted`.

**Variations**
- Restrict uploads: add `EditorExtension.Image` and `.ImageSettings(e => { e.AllowedTypes(new string[] { ".png" }); e.MaxFileSize(2097152); e.UploadUrl("/Images/Upload"); })`, with an auth header in `FileUploading`.
- Block drag-and-drop files: `.BeforeFileDrop("onBeforeFileDrop")` with `args.cancel = true`.
- Disable a single keyboard shortcut: `KeyBindings` (see the keyboard-shortcuts reference) or cancel in `BeforeCommandExecute` when `args.source === 'keyboard'`.
- Always sanitize again on the server; client restrictions are UX, not security.

---

## 13. Localized RTL editor (Arabic)

**Extensions:** any; here `EditorExtension.Basic`. Uses `L10n` from `ej.base` (key `'richtexteditor-ui'`).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "Strikethrough", "|",
        "Formats", "Quote", "|", "BulletList", "NumberedList", "|", "Link"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic })
    .Locale("ar")
    .EnableRtl(true)
    .Placeholder("اكتب هنا...")
    .ValueFormat(ValueFormat.Html)
    .Value("<p>مرحبا بكم في المحرر.</p>")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    // Load before the editor is created. Keys you don't translate fall back to English.
    ej.base.L10n.load({
        'ar': {
            'richtexteditor-ui': {
                undo: 'تراجع',
                redo: 'إعادة',
                bold: 'غامق',
                italic: 'مائل',
                underline: 'تسطير',
                strikethrough: 'يتوسطه خط',
                formats: 'التنسيقات',
                paragraph: 'فقرة',
                blockquote: 'اقتباس',
                link: 'رابط',
                bulletList: 'قائمة نقطية',
                numberedList: 'قائمة مرقمة',
                openLink: 'فتح الرابط',
                editLink: 'تعديل الرابط',
                removeLink: 'إزالة الرابط',
                copyLink: 'نسخ الرابط'
            }
        }
    });
</script>
```

**Why this config**
- `EnableRtl` mirrors the toolbar, popups and content direction; `Locale` selects the translation set loaded with `L10n.load` under `'richtexteditor-ui'`.
- Locale keys are camelCase tooltip/label names (for example `undo`, `bold`, `formats`, `bulletList`, `openLink`); slash menu labels use keys like `slashCommandItemHeadingOneText`. See the globalization reference for the full key list.
- `locale` and `enableRtl` can change at runtime; the toolbar and quick toolbars update.
- `Placeholder` is not localized automatically; pass the translated string.
- Place the `L10n.load` script so it runs before the editor initializes: the `<script>` after the helper runs before `@Html.EJS().ScriptManager()` in the layout creates the component.

**Variations**
- Language switcher: set `editor.locale = lang; editor.enableRtl = lang === 'ar'; editor.dataBind();`.
- Mixed-direction content inside an LTR editor: keep `EnableRtl(false)` and allow the `direction` CSS property (it is in the default `AllowedCssProperties`).
- Load CLDR data separately if you also format dates/numbers with other Syncfusion components.

---

## 14. Editor inside a modal or tab

**Extensions:** `EditorExtension.Standard` (any). Key settings: `DialogSettings`, `QuickToolbarSettings.EnableAppendToBody`, `ToolbarSettings.EnableFloating`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.html = "<p>Hello</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "|", "BulletFormatList", "NumberFormatList", "|", "Link", "Image", "Table"
    };
}

<div id="noteHtml">@Html.Raw(ViewBag.html)</div>
<button type="button" onclick="openModal()">Edit</button>

<div id="noteModal" class="modal-backdrop" style="display:none; position:fixed; inset:0; z-index:1000; background:rgba(0,0,0,.4);">
    <div role="dialog" aria-modal="true" class="modal" style="max-height:80vh; overflow:auto;">
        @Html.EJS().RichTextEditorUI("editor")
            .Extensions(new EditorExtension[] { EditorExtension.Standard })
            .ValueFormat(ValueFormat.Html)
            .Value(ViewBag.html)
            .Height("360px")
            .DialogSettings(e => { e.Target("body"); e.ModalMode(ModalMode.Modal); e.ZIndex(2000); })
            .QuickToolbarSettings(e => e.EnableAppendToBody(true))
            .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.EnableFloating(false); })
            .Render()
        <button type="button" onclick="saveNote()">Save</button>
        <button type="button" onclick="closeModal()">Cancel</button>
    </div>
</div>

<script>
    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function openModal() {
        document.getElementById('noteModal').style.display = 'block';
        getEditor().focusIn();
    }

    function closeModal() {
        document.getElementById('noteModal').style.display = 'none';
    }

    function saveNote() {
        var html = getEditor().getHtml();
        // Sanitize on the server before storing or rendering; this sample shows the saved text only.
        document.getElementById('noteHtml').textContent = html;
        closeModal();
    }
</script>
```

**Why this config**
- `DialogSettings.Target`: `null` (default) keeps editor dialogs inside the editor, where a small or scrolling modal clips them; `"body"`, a CSS selector or an element moves them. `ZIndex` (default `1005`) must exceed your modal's (1000 here); `ModalMode`: `Auto`, `Modal` or `NonModal`.
- `QuickToolbarSettings.EnableAppendToBody(true)` mounts quick toolbars on `document.body` so `overflow: auto` containers don't clip them.
- `EnableFloating(false)` keeps the toolbar from sticking to the page while the modal body scrolls.
- Read content through the instance before closing.
- No manual `refresh()` is needed when a hidden container becomes visible: the editor observes its own size (ResizeObserver) and recalculates toolbar overflow.

**Variations**
- Tabs: keep the editor rendered and hide inactive tabs with CSS so content and undo history survive tab switches, or save content on tab change via `getHtml()`.
- Syncfusion Dialog as the modal: same settings; set the editor `DialogSettings.ZIndex` above the dialog's z-index.
- Cancel the editor's own dialogs inside your modal: `.BeforeDialogOpen("fn")` (`args.source` names the feature, `args.cancel = true`); close one from code with `editor.closeDialog(ej.richtexteditorui.DialogType.InsertLink)`.
- Full screen from inside a modal: `.FullScreenMode(FullScreenMode.FullView)` covers the viewport.

---

## Quick decision table

| Requirement | Extension(s) | Toolbar / slash item | Setting / API |
| --- | --- | --- | --- |
| Images (server upload) | `EditorExtension.Image` | `Image` / slash `Image` | `ImageSettings.UploadUrl`, `ImageUrl`; `FileUploading` for headers |
| Images embedded | `EditorExtension.Image` | `Image` | `ImageSettings.SaveFormat(ImageSaveFormat.Base64)` |
| Tables | `EditorExtension.Table` | `Table` / slash `Table` | `TableSettings`; `commands().table().insertTable({...})` |
| Code blocks | `EditorExtension.CodeBlock` | `CodeBlock` | `CodeBlockSettings.Languages`, `DefaultLanguage` |
| Callouts | `EditorExtension.Callout` | `Callout`, `CalloutInfo`... / slash `Info`, `Warning`, `Error`, `Success`, `Note` | `commands().callout().callout('info')` |
| Checklists | `EditorExtension.Checklist` | `Checklist` / slash `Checklist` | `ListSettings.ChecklistType` |
| Collapsible | `EditorExtension.Collapsible` | `Collapsible` / slash `Collapsible ...` | `commands().collapsible()` |
| Slash menu | `EditorExtension.SlashCommand` | type `/` | `SlashCommandSettings.Items`, `ItemSelect` |
| Mentions | `EditorExtension.Mention` | type `@` | `MentionSettings.DataSource`, `Fields` |
| Emoji | `EditorExtension.Emoji` | `EmojiPicker` / slash `Emoji` | `EmojiSettings` |
| Word/char count, limits | `EditorExtension.Counter` | footer | `CounterSettings.Characters` / `Words` `limit` |
| Markdown value | `EditorExtension.Markdown` | - | `ValueFormat(ValueFormat.Markdown)`, `getMarkdown()` |
| Import/export | `EditorExtension.ImportExport` | `Import`, `Export`, `ImportWord`, `ExportPDF`... | `ImportExportSettings`; `ui.importExport.exportPdf()` |
| Print | `EditorExtension.Print` | `Print` | `ui.print()` |
| Find & replace | `EditorExtension.FindReplace` | `FindReplace` | `KeyBindings` for shortcuts |
| Source view | `EditorExtension.SourceCode` | `SourceCode` | `ui.sourceCode.toggle()` |
| Full screen | `EditorExtension.FullScreen` | `FullScreen` | `FullScreenMode`; `ui.fullScreen.toggle()` |
| Paste control | `EditorExtension.PasteCleanup` | - | `PasteCleanupSettings` |
| Comments | `EditorExtension.Comments` (opt-in) | `AddComment`, `ViewComments` | `CommentSettings.User`, `Provider`; `ui.comment` |
| Track changes | `EditorExtension.TrackChanges` (opt-in) | `TrackChanges` | `TrackChangesSettings.User`; `ui.trackChanges` |
| Version history | `EditorExtension.VersionHistory` (opt-in) | `VersionHistory` | `VersionHistorySettings.Storage`; `ui.versionHistory` |
| Real-time co-editing | `EditorExtension.Collaboration` (opt-in) | - | `CollaborationSettings.Yjs`, `Fragment`, `Awareness` |
| AI | `EditorExtension.AiAssist` | `AIAssist`, `AIQuickActions` | `AiAssistSettings.Provider`; `executeAIPrompt()` |
| Enter-to-send | any | - | `BeforeKeyAction` (`args.key === 'Enter'`, `args.cancel`) |
| Block/inspect commands | any | - | `BeforeCommandExecute` / `CommandExecuted` |
| Custom button | any | `{ actionId, ... }` | `ToolbarSettings.ItemClicked` |
| Read-only | any | - | `ReadOnly`, `ToolbarSettings.Enable(false)` |
| Form post / reset | any | - | `EnableFormSupport`, `HtmlAttributes` `name`, `reset()` |
| RTL / language | any | - | `EnableRtl`, `Locale` + `ej.base.L10n.load({ xx: { 'richtexteditor-ui': {...} } })` |
| Modal / clipped popups | any | - | `DialogSettings.Target`, `ZIndex`; `QuickToolbarSettings.EnableAppendToBody` |

