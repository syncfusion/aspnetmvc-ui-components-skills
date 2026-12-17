# Block Formatting in ASP.NET MVC Modern Rich Text Editor

Paragraph-level formatting for `@Html.EJS().RichTextEditorUI(...)`: headings and paragraphs (`Formats`), blockquote, callouts, code blocks, collapsible blocks, text alignment, indent/outdent and horizontal lines. Each block feature is an extension; its toolbar item is dropped (with a console warning) when the extension is not loaded. Lists are covered in `lists.md`; line height in `text-formatting.md`.

## Table of Contents
- [Setup Rules](#setup-rules)
- [Feature Map](#feature-map)
- [Headings and Paragraphs (Formats)](#headings-and-paragraphs-formats)
- [Blockquote](#blockquote)
- [Callout Blocks](#callout-blocks)
- [Code Blocks](#code-blocks)
- [Collapsible Blocks](#collapsible-blocks)
- [Text Alignment](#text-alignment)
- [Indent and Outdent](#indent-and-outdent)
- [Horizontal Line](#horizontal-line)
- [Slash Command Items for Blocks](#slash-command-items-for-blocks)
- [Markdown Auto-Format Triggers](#markdown-auto-format-triggers)
- [Block Commands from Code](#block-commands-from-code)
- [Intercepting Block Commands](#intercepting-block-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup Rules

- Install `Syncfusion.AspNetMvc.RichTextEditorUI`, add the theme `<link>` and `ej2.min.js` to the `_Layout.cshtml` head, and call `@Html.EJS().ScriptManager()` before `</body>` (see `getting-started.md`).
- Add `@using Syncfusion.EJ2.RichTextEditorUI` to views that use `EditorExtension`.
- Without a `.Extensions(...)` call (or an empty array) loads `EditorExtension.Basic`. A non-empty array **replaces** it, so always include `EditorExtension.Basic` (or `EditorExtension.Standard`) when you add individual extensions.
- Loading an extension does not add its toolbar item; add the item string to `ToolbarSettings.Items`.
- Item arrays and objects are declared in the view in a `@{ }` block and passed with `ViewBag`.

## Feature Map

| Feature | Toolbar item(s) | `EditorExtension` value | Preset | Command builder |
| --- | --- | --- | --- | --- |
| Headings / paragraph | `Formats` (dropdown), `Paragraph`, `Heading 1`..`Heading 4` | `Formats` | basic | `paragraph()`, `heading1()`..`heading4()` |
| Blockquote | `Quote` | `Quote` | basic | `blockQuote()` |
| Horizontal line | `HorizontalLine` | `HorizontalRule` | basic | `horizontalRule()` |
| Callout | `Callout` (split button), `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | `Callout` | standard | `callout().callout(variant)` |
| Code block | `CodeBlock` | `CodeBlock` | standard | `codeBlock().language(lang)` |
| Collapsible | `Collapsible` (dropdown) | `Collapsible` | standard | `collapsible().triggerType(...).level(...)` |
| Alignment | `Alignment` (dropdown), `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | `Alignment` | standard | `setTextAlign().align(...)` |
| Indent / outdent | `Indent`, `Outdent` | `IndentOutdent` | standard | `indent()`, `outdent()` |

Heading levels are 1 to 4: the items are `Heading 1` to `Heading 4` and the commands are `heading1()` to `heading4()`. Use these names: `Quote` as the blockquote toolbar item (`Blockquote` is the slash item), `Alignment` for the alignment dropdown, `CodeBlock` for the code block, `HorizontalLine` as the horizontal line toolbar item.

## Headings and Paragraphs (Formats)

`Formats` is a dropdown that turns the current block into a paragraph or Heading 1-4. The single items `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` can be placed directly on the toolbar (note the space in `"Heading 1"`).

### Format property

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Width` | string | `'75px'` | Width of the Formats dropdown |
| `Items` | item array | Paragraph, Heading 1, Heading 2, Heading 3, Heading 4 | Dropdown entries |

Each item: `{ id, text, command }` where `command` is `"paragraph"`, `"heading1"`, `"heading2"`, `"heading3"` or `"heading4"`. The default items are:

```csharp
ViewBag.formatItems = new object[] {
    new { id = "Paragraph", text = "Paragraph", command = "paragraph" },
    new { id = "Heading 1", text = "Heading 1", command = "heading1" },
    new { id = "Heading 2", text = "Heading 2", command = "heading2" },
    new { id = "Heading 3", text = "Heading 3", command = "heading3" },
    new { id = "Heading 4", text = "Heading 4", command = "heading4" }
};
```

**View (Index.cshtml)**

```cshtml
@{
    // Rename entries and limit to three levels.
    ViewBag.formatItems = new object[] {
        new { id = "Paragraph", text = "Body text", command = "paragraph" },
        new { id = "Heading 1", text = "Title", command = "heading1" },
        new { id = "Heading 2", text = "Section", command = "heading2" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "Bold", "Italic", "|", "Heading 1", "Heading 2" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Format(e => { e.Width("140px"); e.Items(ViewBag.formatItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Heading commands: `editor.commands().heading2().apply()`, `editor.commands().paragraph().apply()`.

## Blockquote

`Quote` (basic preset) toggles the current block between a blockquote and a paragraph. Command: `blockQuote()` (capital Q). Slash item: `Blockquote`. Auto-format: `> ` at the start of a paragraph.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "Quote", "|", "Bold", "Italic" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Value("<blockquote><p>Simplicity is the soul of efficiency.</p></blockquote><p>Body text</p>")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Callout Blocks

A callout is a highlighted block for tips, warnings and notes. Extension: `EditorExtension.Callout` (standard).

| Variant (`callout()` arg) | Toolbar item | Slash item |
| --- | --- | --- |
| `'info'` | `CalloutInfo` | `Info` |
| `'success'` | `CalloutSuccess` | `Success` |
| `'warning'` | `CalloutWarning` | `Warning` |
| `'error'` | `CalloutError` | `Error` |
| `'note'` | `CalloutNote` | `Note` |

`Callout` is a split button whose dropdown lists all five variants (Info, Warning, Error, Success, Note). The five variants are fixed; style them with CSS if needed.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    // Either the dropdown, or individual variants (or both).
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "Callout", "|", "CalloutInfo", "CalloutWarning", "CalloutNote" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Callout })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

From code: `editor.commands().callout().callout('warning').apply();` The builder uses `'info'` when `.callout()` is not chained.

## Code Blocks

Multi-line code in a monospace block with a header holding a language dropdown and a copy button. Extension: `EditorExtension.CodeBlock` (standard). Toolbar item: `CodeBlock`. Shortcut: Ctrl + Shift + B. Auto-format: three backticks at the start of a paragraph. Insert it from a custom slash item that calls `codeBlock()`.

### CodeBlockSettings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `DefaultLanguage` | string | `'plaintext'` | Language of new code blocks. Existing blocks keep their language |
| `Languages` | item array | `[]` (the built-in list is used) | Options in each code block's language dropdown: `{ language, label }` |
| `LanguageChange` | JS function name | - | Raised once after a block's language changed (dropdown, API, undo/redo). Cancel the change through `BeforeCommandExecute` |

When `Languages` is empty, the code block module uses the built-in list of 15 languages: Plain text, C, C#, C++, CSS, Diff, HTML, Java, JavaScript, PHP, Python, Ruby, SQL, TypeScript, XML. To extend it, pass the full list plus your own entries declared in the view. A language value in loaded content that is not in the list is kept.

`LanguageChange` event arguments:

| Field | Type | Description |
| --- | --- | --- |
| `language` | string | New language |
| `previousLanguage` | string | Previous language (`null` when the block had none) |
| `code` | string | Plain text of the block (whitespace preserved) |
| `codeBlock` | HTMLElement | The code block element |
| `isInteracted` | boolean (optional) | `true` for a dropdown selection, `false` for API/undo/redo/initial sync |

### Basic code block with selected languages

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.codeBlockSettingsLanguages = new object[] {
        new { language = "plaintext", label = "Plain text" },
        new { language = "csharp", label = "C#" },
        new { language = "javascript", label = "JavaScript" },
        new { language = "typescript", label = "TypeScript" },
        new { language = "json", label = "JSON" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "InlineCode", "CodeBlock" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .CodeBlockSettings(e => { e.DefaultLanguage("typescript"); e.Languages(ViewBag.codeBlockSettingsLanguages); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Syntax highlighting

The editor does not color code. Use `LanguageChange` to run a highlighter (Prism, highlight.js) or to tag the block. The editor owns the editable DOM, so markup you inject is not part of the document and is not saved; the safest patterns are decorating `args.codeBlock` (attributes/CSS classes) or highlighting a read-only preview of the saved HTML.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.codeBlockSettingsLanguages = new object[] {
        new { language = "plaintext", label = "Plain text" },
        new { language = "javascript", label = "JavaScript" },
        new { language = "python", label = "Python" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "CodeBlock" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .CodeBlockSettings(e => { e.Languages(ViewBag.codeBlockSettingsLanguages); e.LanguageChange("onCodeBlockSettingsLanguageChange"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    function onCodeBlockSettingsLanguageChange(args) {
        console.log('Code block changed from ' + args.previousLanguage + ' to ' + args.language, args.isInteracted);
        args.codeBlock.setAttribute('data-highlight', args.language);
    }
</script>
```

From code: `editor.commands().codeBlock().language('python').apply();` inserts a code block (or changes the language of the block at the cursor).

## Collapsible Blocks

A toggle line (paragraph or heading) with a body that readers expand or collapse; useful for FAQs and optional details. Extension: `EditorExtension.Collapsible` (standard). Toolbar item: `Collapsible`, a dropdown with Collapsible Paragraph and Collapsible Heading 1-4. A new collapsible block starts collapsed; click the arrow to toggle. The toolbar icon reflects the type of the collapsible block at the cursor. The block has no settings property.

Slash items: `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "Collapsible" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Collapsible })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

From code:

```javascript
editor.commands().collapsible().triggerType('heading').level(2).apply();   // level: 1 | 2 | 3 | 4
editor.commands().collapsible().apply();                                   // triggerType defaults to 'paragraph'
```

## Text Alignment

Extension: `EditorExtension.Alignment` (standard). Toolbar items: `Alignment` (dropdown with Left, Center, Right, Justify) or the single items `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "AlignLeft", "AlignCenter", "AlignRight", "AlignJustify" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Alignment })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

From code: `editor.commands().setTextAlign().align('center').apply();` (`'left' | 'center' | 'right' | 'justify'`; the builder uses `'left'` by default).

## Indent and Outdent

Extension: `EditorExtension.IndentOutdent` (standard). Toolbar items: `Indent`, `Outdent`. Shortcuts: Tab (`indents`) and Shift + Tab (`outdents`); in lists, Tab nests the item and Shift + Tab lifts it.

`InteractionSettings.EnableTabKeyIndent` (default `true`): Tab at the start of a supported block indents it, Tab in the middle of a block inserts tab spacing. Set `false` to let Tab move focus out of the editor. Tab at the start of a list item still nests it when `EnableTabKeyIndent` is `false`, because list indentation uses the `indents` / `outdents` key bindings; to change that, rebind or clear `KeyBindings` `indents` / `outdents`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "NumberFormatList", "BulletFormatList", "|", "Indent", "Outdent" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.IndentOutdent })
    .InteractionSettings(e => e.EnableTabKeyIndent(true))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

From code: `editor.commands().indent().apply();` / `editor.commands().outdent().apply();`

Changing `InteractionSettings` at runtime rebuilds the editor (content is kept, undo history restarts):

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.interactionSettings = { enableAutoFormat: true, enableTabKeyIndent: false };
```

## Horizontal Line

`HorizontalLine` (basic preset, in the default toolbar) inserts a divider. Extension: `EditorExtension.HorizontalRule`. Command: `horizontalRule()`. It has no slash item and no default shortcut.

```csharp
ViewBag.toolbarSettingsItems = new string[] { "Formats", "Quote", "|", "HorizontalLine" };
```

```javascript
editor.commands().horizontalRule().apply();
```

## Slash Command Items for Blocks

With `EditorExtension.SlashCommand` loaded (standard), typing `/` opens a popup. Built-in block item strings for `SlashCommandSettings.Items`:

| Slash item | Needs extension |
| --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | `EditorExtension.Formats` |
| `Blockquote` | `EditorExtension.Quote` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | `EditorExtension.Callout` |
| `Collapsible Paragraph`, `Collapsible Heading 1`..`Collapsible Heading 4` | `EditorExtension.Collapsible` |
| `NumberedList`, `BulletList`, `Checklist` | `EditorExtension.List` (+ `EditorExtension.Checklist`), see `lists.md` |

Code block, alignment, indent and horizontal line are available through custom slash items that call the command builder (see the slash-command reference).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph", "Heading 1", "Heading 2", "Blockquote", "Info", "Warning", "Collapsible Heading 2"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Render()
```

## Markdown Auto-Format Triggers

With `InteractionSettings.EnableAutoFormat` (default `true`), typing at the start of a block:

| Typed | Result |
| --- | --- |
| `# `, `## `, `### `, `#### ` | Heading 1-4 |
| `> ` | Blockquote |
| three backticks | Code block (requires `EditorExtension.CodeBlock`) |

Use `.InteractionSettings(e => e.EnableAutoFormat(false))` to keep these characters literal.

## Block Commands from Code

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button id="h2Btn" type="button" onmousedown="return false;">H2</button>
<button id="warningBtn" type="button" onmousedown="return false;">Warning</button>
<button id="jsBtn" type="button" onmousedown="return false;">JS code</button>
<button id="centerBtn" type="button" onmousedown="return false;">Center</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .Render()

<script>
    function getEditor() {
        return document.getElementById('editor').ej2_instances[0];
    }
    document.getElementById('h2Btn').addEventListener('click', function () { getEditor().commands().heading2().apply(); });
    document.getElementById('warningBtn').addEventListener('click', function () { getEditor().commands().callout().callout('warning').apply(); });
    document.getElementById('jsBtn').addEventListener('click', function () { getEditor().commands().codeBlock().language('javascript').apply(); });
    document.getElementById('centerBtn').addEventListener('click', function () { getEditor().commands().setTextAlign().align('center').apply(); });
</script>
```

The `onmousedown="return false;"` on each button keeps the editor selection.

All block builder calls:

```javascript
editor.commands().paragraph().apply();
editor.commands().heading1().apply();   // heading2(), heading3(), heading4()
editor.commands().blockQuote().apply();
editor.commands().callout().callout('info').apply();           // 'info' | 'warning' | 'error' | 'success' | 'note'
editor.commands().codeBlock().language('python').apply();
editor.commands().collapsible().triggerType('heading').level(3).apply();
editor.commands().setTextAlign().align('justify').apply();
editor.commands().indent().apply();
editor.commands().outdent().apply();
editor.commands().horizontalRule().apply();
```

Each `apply()` returns a promise that resolves with the command result.

## Intercepting Block Commands

Command names in `BeforeCommandExecute` / `CommandExecuted`: `paragraph`, `heading1`..`heading4`, `blockQuote`, `callout` (value `{ callout }`), `codeBlock` (value `{ language }`), `collapsible` (value `{ triggerType, level? }`), `setTextAlign` (value `{ align }`), `indent`, `outdent`, `horizontalRule`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        // Disallow Heading 1 (reserved for the page title).
        if (args.command === 'heading1') {
            args.cancel = true;
        }
        // Force every new code block to TypeScript.
        if (args.command === 'codeBlock' && !args.value.language) {
            args.value = { language: 'typescript' };
        }
    }
</script>
```

## Keyboard Shortcuts

| `KeyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `code-block` | Ctrl + Shift + B | Code block | `EditorExtension.CodeBlock` |
| `indents` | Tab | Indent / nest list item | `EditorExtension.IndentOutdent` |
| `outdents` | Shift + Tab | Outdent / lift list item | `EditorExtension.IndentOutdent` |

Headings, blockquote, callouts, collapsible, alignment and horizontal line have no default editor key bindings. On macOS `ctrl` maps to Cmd. Rebind with `.KeyBindings(ViewBag.keyBindings)`; remove a shortcut with an empty string.

```csharp
ViewBag.keyBindings = new { indents = "ctrl+]", outdents = "ctrl+[" };
```

From the client, the hyphenated `code-block` key can be set on the instance: `editor.keyBindings = { 'code-block': 'ctrl+alt+c' };`.

## Common Use Cases

**Documentation editor**: `EditorExtension.Standard`, toolbar `Formats, |, Bold, Italic, InlineCode, |, CodeBlock, Callout, Collapsible, |, NumberFormatList, BulletFormatList, |, Link, HorizontalLine`, and `.CodeBlockSettings(e => { e.DefaultLanguage("typescript"); e.Languages(ViewBag.codeBlockSettingsLanguages); })`.

**Only H2/H3 allowed (page already has an H1)**: set `ViewBag.formatItems` to `Paragraph` (`paragraph`), `Heading 2` (text `Heading`, `heading2`) and `Heading 3` (text `Subheading`, `heading3`), pass it with `.Format(e => e.Items(ViewBag.formatItems))`, and add a `BeforeCommandExecute` handler that cancels `heading1` and `heading4`. Markdown auto-format (`# `) is reported as a separate command, `autoFormat` (value `{ rule }`, source `'inputRule'`); use `.InteractionSettings(e => e.EnableAutoFormat(false))` if typed `# ` must not create headings (the exact `rule` strings were not verified).

**FAQ builder**: `EditorExtension.Collapsible` + toolbar `Collapsible`, slash item `Collapsible Heading 3`, and a "New question" button calling `editor.commands().collapsible().triggerType('heading').level(3).apply()`.

**Release notes with warnings**: toolbar `CalloutWarning`, `CalloutNote` only; slash items `Warning`, `Note`.

**Code snippets restricted to a few languages**: `Languages` with `{ language = "bash", label = "Bash" }` and `{ language = "javascript", label = "JavaScript" }`, `DefaultLanguage("bash")`.

**Centered title button**: `heading1()` then `setTextAlign().align('center')`.

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item silently missing / console warning `... extension is not loaded` | Add the extension (`EditorExtension.Callout`, `EditorExtension.CodeBlock`, ...) to `.Extensions(...)` |
| Basic items vanished after adding an extension | Include `EditorExtension.Basic` or `EditorExtension.Standard` in the array |
| `"Heading1"` or `"H1"` item not recognized | Item strings contain a space: `"Heading 1"` |
| Heading levels beyond 4 needed | Levels are 1 to 4 |
| `commands().blockquote()` is undefined | The method is `blockQuote()` |
| `commands().alignCenter()` / `textAlign()` undefined | Use `setTextAlign().align('center')` |
| `commands().callout('info')` fails | The variant is set by chaining: `callout().callout('info')` |
| Empty `Languages` still shows 15 languages | The module uses the built-in 15-language list when `Languages` is empty |
| Tab moves focus instead of indenting | `InteractionSettings.EnableTabKeyIndent` is `false`, or `EditorExtension.IndentOutdent` is not loaded |
| Cancelling a language change in `LanguageChange` | The event is raised after the change; cancel the `codeBlock` command in `BeforeCommandExecute` |
| Event handler not called | Pass the function name as a string (`.BeforeCommandExecute("onBeforeCommandExecute")`) and declare the function globally in a `<script>` block |
