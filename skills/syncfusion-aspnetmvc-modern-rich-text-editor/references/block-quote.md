# Block Quote in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Overview](#overview)
- [Commands Support](#commands-support)
- [Exposing Block Quote Through the Slash Command](#exposing-block-quote-through-the-slash-command)

A block quote wraps the current block in a `<blockquote>` element to visually set it apart from surrounding text. The Modern Rich Text Editor exposes the block quote through the `Quote` toolbar item and through the `Blockquote` slash-command entry. The `Quote` item is part of `EditorExtension.Basic`.

## Overview

| Public surface | Identifier | Dispatched command |
| --- | --- | --- |
| Toolbar item | `Quote` | `blockQuote` |
| Slash command | `Blockquote` | `blockQuote` |
| Auto-format | `> ` at the start of a paragraph | `blockQuote` |

## Commands Support

The `blockQuote` command needs no payload. It toggles a blockquote on the current selection: invoking it on a plain paragraph wraps it in a blockquote, and invoking it again on the resulting blockquote turns it back into a paragraph.

| Command | Payload | Toolbar item | Slash-command entry |
| --- | --- | --- | --- |
| `blockQuote` | none | `Quote` | `Blockquote` |

Add the `Quote` toolbar item next to the other block-format buttons, and add `Blockquote` to the slash-command items to expose it through the `/` popup as well.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "|",
        "Formats", "|",
        "Quote", "|",
        "Undo", "Redo"
    };
    ViewBag.slashCommandSettingsItems = new string[] { "Blockquote" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.SlashCommand })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Placeholder("Quote a passage...")
    .Render()
```

With [auto-format](editor-configuration.md#interaction-settings) on (the default), typing `> ` at the start of a paragraph creates a blockquote.

Call the command from script:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().blockQuote().apply();
```

## Exposing Block Quote Through the Slash Command

To expose the block formats through the slash-command popup, load `EditorExtension.SlashCommand` (also part of `EditorExtension.Standard`) and list the matching entries in `SlashCommandSettings` `Items`. The popup reuses the toolbar identifiers for formats that share a name and adds dedicated entries for the callout variants and collapsible headings.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "Alignment", "Quote", "CodeBlock", "HorizontalLine", "Callout" };
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph",
        "Heading 1", "Heading 2", "Heading 3", "Heading 4",
        "Blockquote",
        "Info", "Success", "Warning", "Error", "Note",
        "Collapsible Paragraph",
        "Collapsible Heading 1", "Collapsible Heading 2",
        "Collapsible Heading 3", "Collapsible Heading 4"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Placeholder("Type something...")
    .Render()
```

Slash commands load through `EditorExtension.SlashCommand`. See `features.md` for the full slash command setup and its `ItemSelect` event.

For the other block formats see [codeblock.md](codeblock.md), [callout.md](callout.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md#built-in-toolbar-items-and-the-extension-each-needs).
