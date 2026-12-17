# Code Block in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Overview](#overview)
- [Configuring Languages](#configuring-languages)
- [Default Language](#default-language)
- [Commands Support](#commands-support)
- [Syntax Highlighting](#syntax-highlighting)
- [Keyboard Shortcut](#keyboard-shortcut)
- [Custom Key Binding](#custom-key-binding)

A code block shows multi-line code in a monospace font, with a header that holds a language picker and a copy button. Load `EditorExtension.CodeBlock` (also part of `EditorExtension.Standard`) and add the `CodeBlock` toolbar item. Place the cursor in a paragraph and click **Code Block** to turn it into a code block. Click the copy button in the header to copy the code to the clipboard.

## Overview

| Public surface | Identifier | Dispatched command |
| --- | --- | --- |
| Toolbar item | `CodeBlock` | `codeBlock` |
| Keyboard | Ctrl+Shift+B (Cmd+Shift+B on macOS) | `codeBlock` |
| Auto-format | Three backticks at the start of a paragraph | `codeBlock` |

The `CodeBlock` toolbar item is also accepted in the Text Quick Toolbar array; see [toolbar.md](toolbar.md#quick-toolbars).

## Configuring Languages

`CodeBlockSettings` `Languages` sets the options of the language dropdown in each code block header. Each option has a `label` shown to the user and a `language` value stored in the content. When `Languages` is empty, the header shows the current language without a dropdown. A language value that is not in the list, for example from loaded content, is kept.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.codeBlockSettingsLanguages = new object[] {
        new { language = "plaintext", label = "Plain text" },
        new { language = "c", label = "C" },
        new { language = "csharp", label = "C#" },
        new { language = "cpp", label = "C++" },
        new { language = "css", label = "CSS" },
        new { language = "diff", label = "Diff" },
        new { language = "html", label = "HTML" },
        new { language = "java", label = "Java" },
        new { language = "javascript", label = "JavaScript" },
        new { language = "php", label = "PHP" },
        new { language = "python", label = "Python" },
        new { language = "ruby", label = "Ruby" },
        new { language = "sql", label = "SQL" },
        new { language = "typescript", label = "TypeScript" },
        new { language = "xml", label = "XML" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "CodeBlock" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .CodeBlockSettings(e => e.Languages(ViewBag.codeBlockSettingsLanguages))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

The `codeBlockList` export of the editor package holds this ready-made list of 15 languages. A shorter list works the same way:

```csharp
ViewBag.codeBlockSettingsLanguages = new object[] {
    new { language = "plaintext", label = "Plain text" },
    new { language = "typescript", label = "TypeScript" },
    new { language = "json", label = "JSON" }
};
```

## Default Language

`CodeBlockSettings` `DefaultLanguage` sets the language of new code blocks. The default is `'plaintext'`. Changing it does not affect existing code blocks.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .CodeBlockSettings(e => { e.DefaultLanguage("typescript"); e.Languages(ViewBag.codeBlockSettingsLanguages); })
    .Render()
```

## Commands Support

The `codeBlock` command accepts a `CodeBlockCommand` payload (`{ language: string }`). The `language` value is the language identifier applied to the block, such as `"javascript"`, `"typescript"`, `"html"`, `"css"`, `"python"` and `"plaintext"`. An empty string applies a plain code block with no specific language annotation.

| Command | Payload | Toolbar item | Keyboard shortcut |
| --- | --- | --- | --- |
| `codeBlock` | `CodeBlockCommand` (`{ language: string }`) | `CodeBlock` | `Ctrl+Shift+B` (Windows) / `⌘ ⇧ B` (macOS) |

Insert a code block or change its language from script:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().codeBlock().language('python').apply();
```

## Syntax Highlighting

The editor does not color code itself. Use `CodeBlockSettings` `LanguageChange` to run a highlighting library, such as Prism or highlight.js, when a code block's language changes. The event fires after a change made from the dropdown, from code or by undo and redo.

| Argument | Description |
| --- | --- |
| `language` | The new language |
| `previousLanguage` | The previous language |
| `code` | The plain text of the code block |
| `codeBlock` | The code block element |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .CodeBlockSettings(e => { e.Languages(ViewBag.codeBlockSettingsLanguages); e.LanguageChange("onCodeBlockSettingsLanguageChange"); })
    .Render()

<script>
    function onCodeBlockSettingsLanguageChange(args) {
        console.log("Code block changed from " + args.previousLanguage + " to " + args.language);
    }
</script>
```

## Keyboard Shortcut

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Code Block** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Converts the block into a preformatted code snippet. |

## Custom Key Binding

Override the shortcut with the component-level `KeyBindings` property. The action key is `code-block`. Because the key contains a hyphen, build the value as a dictionary in the view (a published sample covers simple keys such as `bold`; the hyphenated form follows the same pattern).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.keyBindings = new Dictionary<string, object> {
        { "link", "ctrl+alt+k" },
        { "image", "ctrl+alt+i" },
        { "code-block", "ctrl+shift+c" }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.CodeBlock })
    .KeyBindings(ViewBag.keyBindings)
    .Render()
```

Modifiers and key values are separated with a `+` symbol. Supported modifier tokens are `ctrl`, `shift`, `alt`, `meta` and `cmd`. The editor updates the matching toolbar tooltips to the custom bindings. See `editor-configuration.md` for the full list of built-in shortcuts.

For the other block formats see [block-quote.md](block-quote.md), [callout.md](callout.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md#built-in-toolbar-items-and-the-extension-each-needs).
