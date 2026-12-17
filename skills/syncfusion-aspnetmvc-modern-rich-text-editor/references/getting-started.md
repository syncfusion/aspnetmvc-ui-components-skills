# Getting Started with ASP.NET MVC Modern Rich Text Editor

How to install `Syncfusion.AspNetMvc.RichTextEditorUI` in an ASP.NET MVC app, render the `RichTextEditorUI` helper,
size and style it, and call its client API.
Applies to version `36.1.1` and later (the first version with the `Extensions` property).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Create an ASP.NET MVC app](#create-an-aspnet-mvc-app)
- [Install the package](#install-the-package)
- [Add the namespace](#add-the-namespace)
- [Add the theme and script](#add-the-theme-and-script)
- [Register the script manager](#register-the-script-manager)
- [First editor](#first-editor)
- [Run the app](#run-the-app)
- [Mental model: extensions + toolbar items](#mental-model-extensions--toolbar-items)
- [Full-featured starter](#full-featured-starter)
- [Client API access](#client-api-access)
- [Basic setup properties](#basic-setup-properties)
- [Appearance](#appearance)
- [Common use cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Visual Studio with the ASP.NET and web development workload.
- An ASP.NET MVC Web App (Razor views).

## Create an ASP.NET MVC app

Create an **ASP.NET MVC Web App** in Visual Studio with the Microsoft template or the Syncfusion ASP.NET MVC Extension.

## Install the package

Open the NuGet package manager (*Tools → NuGet Package Manager → Manage NuGet Packages for Solution*), search for
`Syncfusion.AspNetMvc.RichTextEditorUI` and install it. Or use the Package Manager Console:

```cmd
Install-Package Syncfusion.AspNetMvc.RichTextEditorUI
```

The package installs the other Syncfusion packages the editor uses.

## Add the namespace

Open **~/Views/Web.config** and import the `Syncfusion.EJ2` namespace:

```xml
<namespaces>
    <add namespace="Syncfusion.EJ2"/>
</namespaces>
```

## Add the theme and script

Add the theme stylesheet and the script to the `<head>` of **~/Views/Shared/_Layout.cshtml**:

```cshtml
<head>
    ...
    <!-- Syncfusion ASP.NET MVC controls styles -->
    <link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/{version}/fluent2.css" />
    <!-- Syncfusion ASP.NET MVC controls scripts -->
    <script src="https://cdn.syncfusion.com/ej2/{version}/dist/ej2.min.js"></script>
</head>
```

Replace `{version}` with the Syncfusion version you use. The theme stylesheet already includes the styles of every control the editor uses (toolbar, dialogs, dropdowns, ...).

## Register the script manager

Add the script manager at the end of the `<body>` in **_Layout.cshtml**:

```cshtml
<body>
    ...
    <!-- ASP.NET MVC Script Manager -->
    @Html.EJS().ScriptManager()
</body>
```

## First editor

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|",
        "Formats", "FontName", "FontSize", "LineHeight", "|",
        "Bold", "Italic", "Underline", "Strikethrough", "Subscript", "Superscript", "InlineCode", "|",
        "FontColor", "BackgroundColor", "ClearFormat", "FormatPainter", "|",
        "Alignment", "NumberFormatList", "BulletFormatList", "Checklist", "Indent", "Outdent", "|",
        "Link", "Image", "Video", "Audio", "Table", "CodeBlock", "Quote", "Callout", "HorizontalLine", "EmojiPicker", "|",
        "FindReplace", "SourceCode", "Print", "FullScreen"
    };
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg", ".webp" };
    ViewBag.value = "<h2>Welcome</h2><p>Start writing here.</p>";
}

@Html.EJS().RichTextEditorUI("editor").Render()
```

The editor needs a valid ID (here `"editor"`); without it the control does not render.

With no options the editor loads `EditorExtension.Basic` (bold, italic, underline, strikethrough, headings/paragraph formats, quote,
link, numbered/bulleted lists, inline code, horizontal rule) and shows the default toolbar:

```text
Undo, Redo, |, Bold, Italic, Underline, Strikethrough, |, Formats, Quote, |,
NumberFormatList, BulletFormatList, |, Link, |, HorizontalLine, InlineCode
```

## Run the app

Press <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS). The editor appears in the browser.

## Mental model: extensions + toolbar items

Every feature (table, image, font color, emoji, find and replace, ...) is an **extension**. To use a feature you do two things:

1. Load its extension with `.Extensions(...)`: a preset such as `EditorExtension.Standard`, or individual values such as `EditorExtension.Table`.
2. Add its item to `ToolbarSettings` `Items` (and/or the quick toolbar or slash menu). A preset does **not** change the toolbar.

If a toolbar item's extension is not loaded, the item is dropped and the browser console warns:
`RichTextEditorUI: toolbar item "Table" was ignored because the "table" extension is not loaded.`
`Extensions` is read once when the editor renders; changing it later has no effect. See `extensions.md` for the full map.

Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view when you use enums such as `EditorExtension`, `ValueFormat`, `ModalMode` or `SidebarMode`.

## Full-featured starter

A typical "everything" editor: `EditorExtension.Standard`, a rich toolbar, HTML value, image settings, sizing. Item arrays and objects are declared in the view in a `@{ }` block and passed with `ViewBag`.

The samples are complete views: add the code to **~/Views/Home/Index.cshtml**, with the `ViewBag` values declared in the `@{ }` block at the top. No change to `HomeController.cs` is needed. A controller class is used only where a sample receives data from the editor, such as an upload endpoint, or builds a view model.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard }).ToolbarSettings(e => { e.Type(ToolbarType.Auto); e.EnableFloating(true); e.Items(ViewBag.toolbarSettingsItems); }).ImageSettings(e => { e.AllowedTypes(ViewBag.imageSettingsAllowedTypes); e.MaxFileSize(2000000); e.SaveFormat(ImageSaveFormat.Base64); }).ValueFormat(ValueFormat.Html).Value(ViewBag.value).Placeholder("Type something...").Height("500px").SaveInterval(1000).Change("onChange").Render()

<script>
    function onChange(args) {
        // args.value is in the ValueFormat format (an HTML string here).
        console.log(args.action, args.value);
    }
</script>
```

`EditorExtension.Standard` also loads: slash command (`/` menu), markdown, paste cleanup, counter (word/character footer), resize,
mention, AI Assist, import/export, print. Comments, Track Changes, Version History and Collaboration are **not** in any preset.

For a lighter bundle, list only what you need:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "Formats", "|", "Link", "Image", "Table" };
}

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table, EditorExtension.Image }).ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems)).Render()
```

N> Keep the whole helper chain on one line. A new line that starts with `.Property(...)` after a closed `)` makes Razor print the chain as plain text instead of rendering the editor.

## Client API access

Get the component instance from the host element, then call its methods:

```cshtml
@Html.EJS().RichTextEditorUI("editor").Render()

<button id="bold">Bold</button>
<button id="signature">Signature</button>
<button id="logHtml">Log HTML</button>

<script>
    var editor = document.getElementById('editor').ej2_instances[0];

    document.getElementById('bold').addEventListener('click', function () {
        editor.commands().bold().apply();
    });
    document.getElementById('signature').addEventListener('click', function () {
        editor.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
    });
    document.getElementById('logHtml').addEventListener('click', function () {
        console.log(editor.getHtml());
    });
</script>
```

- `commands()` returns a builder; every chain ends with `.apply()`, which returns a `Promise<CommandExecutedEventArgs>`.
- Value getters: `getHtml()`, `getText()`, `getMarkdown()` (needs `EditorExtension.Markdown`), `getDocument()`.
- Focus: `focusIn()`, `focusOut()`. UI actions: `editor.ui.print()`, `editor.ui.fullScreen.enter()`,
  `editor.ui.sourceCode.show()`, `editor.ui.counter.getWordCount()` (each getter is `undefined` when its extension is not loaded).

## Basic setup properties

Helper method names are the PascalCase form of the property names (`Width`, `ReadOnly`, `EnableRtl`, ...). Client-side instance properties use camelCase.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Width` | `string \| number` | `'100%'` | Editor width; number = pixels, or any CSS unit |
| `Height` | `string` (helper) | `'auto'` | Editor height; `'auto'` grows with content. In the MVC helper, `.Height()` takes a string such as `"500px"`, `"50%"` or `"auto"`; an integer (`.Height(500)`) fails to compile. |
| `Enabled` | `bool` | `true` | `false` disables input and all toolbar items |
| `ReadOnly` | `bool` | `false` | Content can be read/selected but not changed; content-changing toolbar items are disabled |
| `Placeholder` | `string` | `''` | Hint text shown while the editor is empty (always-on core feature) |
| `CssClass` | `string` | `''` | Space-separated classes added to the root element |
| `HtmlAttributes` | `Dictionary<string, object>` | `{}` | Attributes set on the root element (`title`, `aria-label`, `name`, ...) |
| `EnableRtl` | `bool` | `false` | Right-to-left layout, toolbar and content |
| `Locale` | `string` | `'en-US'` | Culture for UI strings (translations: see the globalization section of `editor-configuration.md`) |
| `Value` | `string \| object` | `null` | Content in the format named by `ValueFormat` |
| `ValueFormat` | `ValueFormat` (`Html`, `Json`, `Markdown`) | `Json` | Format of `Value` and `Change` args; `Markdown` needs `EditorExtension.Markdown` |
| `SaveInterval` | `int` | `10000` | ms after the last edit before `Change` fires (blur flushes immediately) |
| `UndoRedoSteps` | `int` | `30` | Undo history depth (always-on core) |
| `UndoRedoTimer` | `int` | `300` | ms window that groups adjacent edits into one undo step |
| `EnablePersistence` | `bool` | `false` | Persist editor state in local storage across reloads |
| `EnableFormSupport` | `bool` | `false` | Renders a hidden `<textarea>` that carries the value in HTML form submit; enables `reset()` |
| `Extensions` | `EditorExtension[]` | `[]` (loads `EditorExtension.Basic`) | Features to load; read once at render |

### Size

```cshtml
@{
    ViewBag.height = "400px";
}

@Html.EJS().RichTextEditorUI("editor").Width("800px").Height(ViewBag.height).Render()
```

### Disabled and read-only

```cshtml
@Html.EJS().RichTextEditorUI("readOnlyEditor").ReadOnly(true).ValueFormat(ValueFormat.Html).Value("<p>This content cannot be edited.</p>").Render()

@Html.EJS().RichTextEditorUI("disabledEditor").Enabled(false).Placeholder("Disabled editor").Render()
```

Add `@using Syncfusion.EJ2.RichTextEditorUI` for `ValueFormat`. Switch the state at runtime with `document.getElementById('readOnlyEditor').ej2_instances[0].readOnly = false;`.

In read-only mode tools that do not change content still work: source code view opens read-only, find and replace can
search but not replace.

### CSS classes and HTML attributes

```cshtml
@{
    ViewBag.htmlAttributes = new Dictionary<string, object> { { "title", "Article editor" }, { "name", "article" } };
}

<style>
    .e-custom-editor { border: 2px solid #4f46e5; }
</style>

@Html.EJS().RichTextEditorUI("editor").CssClass("e-custom-editor e-compact").HtmlAttributes(ViewBag.htmlAttributes).Render()
```

### Placeholder and RTL

```cshtml
@Html.EJS().RichTextEditorUI("editor").Placeholder("Start typing your release notes...").Render()

@Html.EJS().RichTextEditorUI("rtlEditor").EnableRtl(true).Locale("ar").Render()
```

## Appearance

### Built-in themes

The editor ships with the Syncfusion themes (Tailwind 3, Fluent 2, Material 3, Bootstrap 5.3, ...). Reference the theme stylesheet in the `<head>` of **_Layout.cshtml**, followed by the editor script:

```cshtml
<link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/{version}/tailwind3.css" />
<script src="https://cdn.syncfusion.com/ej2/{version}/dist/ej2.min.js"></script>
```

Some popups (for example the emoji picker) are placed on the page body. Reference the theme in the layout page so they are styled too.

### Theme Studio

Use Syncfusion Theme Studio to change theme colors and download a custom theme that includes the Modern Rich Text Editor.

### Custom CSS

Scope your overrides with `CssClass`:

```cshtml
<style>
    .e-article-editor { border-radius: 8px; }
</style>

@Html.EJS().RichTextEditorUI("editor").CssClass("e-article-editor").Render()
```

### Tailwind CSS Preflight

Tailwind's Preflight resets list markers, heading sizes and other element styles the editor content relies on. If lists or
headings render unstyled inside the editor, exclude the editor content from Preflight or restore those styles inside the
editor (for example under your `CssClass`).

## Common use cases

| Need | How |
| --- | --- |
| Comment box, no toolbar | `.ToolbarSettings(e => e.Enable(false))` with default `EditorExtension.Basic` |
| Fixed-height scrolling editor | `.Height("400px")` (number = px) |
| Store HTML in a database | `.ValueFormat(ValueFormat.Html)`, read `args.value` in `Change`, or `editor.getHtml()` on save |
| Store/round-trip Markdown | `.Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Markdown })` + `.ValueFormat(ValueFormat.Markdown)` |
| Faster `Change` notifications | Lower `SaveInterval` (e.g. `1000`) |
| Submit inside an HTML `<form>` | `.EnableFormSupport(true)`; the hidden textarea takes its `name` from `HtmlAttributes` `name` |
| Show word/char count | Load `EditorExtension.Counter` (or `Standard`); configure `CounterSettings` |
| Arabic/Hebrew UI | `.EnableRtl(true).Locale("ar")` (with translations loaded) |

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Editor renders without styles | The theme stylesheet is not referenced in `_Layout.cshtml` | Add the theme `<link>` to the `<head>` |
| `Html.EJS()` is not recognized in the view | The `Syncfusion.EJ2` namespace is not added | Add `<add namespace="Syncfusion.EJ2"/>` to **~/Views/Web.config** |
| Editor does not render | The script reference or the script manager is missing, or no ID is passed to `RichTextEditorUI()` | Add the script to the `<head>`, `@Html.EJS().ScriptManager()` at the end of the `<body>` and an ID to `RichTextEditorUI("editor")` |
| `EditorExtension` or `ValueFormat` is not recognized | The enum namespace is not imported | Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view |
| A toolbar item is missing; console says "toolbar item ... was ignored" | Its extension is not loaded | Add the extension (or `EditorExtension.Standard`) to `Extensions` |
| HTML `Value` shows as raw text / nothing | `ValueFormat` defaults to `Json` | Set `.ValueFormat(ValueFormat.Html)` |
| Changing `Extensions` at runtime has no effect | `Extensions` is read once at render | Decide the list up front and re-render the editor |
| Popups (emoji picker) unstyled | Theme stylesheet is not global | Reference the theme in `_Layout.cshtml` |
| Lists/headings unstyled with Tailwind | Tailwind Preflight resets | Restore the styles inside the editor's `CssClass` |
