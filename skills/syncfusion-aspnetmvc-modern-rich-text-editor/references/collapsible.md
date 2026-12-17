# Collapsible Sections in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Available Types](#available-types)
- [Configuring Collapsible Headings](#configuring-collapsible-headings)
- [Commands Support](#commands-support)
- [Indentation Shortcuts](#indentation-shortcuts)
- [API Reference](#api-reference)

Collapsible sections wrap a block of text in an expandable container that the user can expand or collapse. The Modern Rich Text Editor ships five collapsible variants: `Collapsible Paragraph` and `Collapsible Heading 1` through `Collapsible Heading 4`. Load `EditorExtension.Collapsible` (also part of `EditorExtension.Standard`). Collapsible sections are reached through the `Collapsible` toolbar item (a dropdown with Paragraph and Heading 1 to Heading 4) and through the slash-command popup.

## Available Types

| Type | Slash-command entry | Dispatched payload |
| --- | --- | --- |
| Collapsible Paragraph | `Collapsible Paragraph` | `{ triggerType: 'paragraph' }` |
| Collapsible Heading 1 | `Collapsible Heading 1` | `{ triggerType: 'heading', level: 1 }` |
| Collapsible Heading 2 | `Collapsible Heading 2` | `{ triggerType: 'heading', level: 2 }` |
| Collapsible Heading 3 | `Collapsible Heading 3` | `{ triggerType: 'heading', level: 3 }` |
| Collapsible Heading 4 | `Collapsible Heading 4` | `{ triggerType: 'heading', level: 4 }` |

All five entries use the `collapsible` command with a `ToggleCollapsiblePayload` (`{ triggerType: 'paragraph' | 'heading', level?: 1 | 2 | 3 | 4 }`).

A newly inserted collapsible block starts collapsed. Click the toggle arrow next to the heading or paragraph to show or hide the body. The toolbar icon shows the type of the collapsible block that contains the cursor.

## Configuring Collapsible Headings

**Toolbar item**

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

**Slash command**

Load `EditorExtension.SlashCommand` and list the five collapsible entries in `SlashCommandSettings` `Items`. Each entry is a string identifier.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new string[] {
        "Collapsible Paragraph",
        "Collapsible Heading 1",
        "Collapsible Heading 2",
        "Collapsible Heading 3",
        "Collapsible Heading 4"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Collapsible, EditorExtension.SlashCommand })
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Placeholder("Type / for collapsible sections...")
    .Render()
```

## Commands Support

The `collapsible` command accepts a `ToggleCollapsiblePayload` (`{ triggerType: 'paragraph' | 'heading', level?: 1 | 2 | 3 | 4 }`). The `triggerType` selects between a collapsible paragraph and a collapsible heading; when `triggerType` is `'heading'`, `level` selects the heading level (1-4).

| Slash-command entry | Command | Payload |
| --- | --- | --- |
| `Collapsible Paragraph` | `collapsible` | `{ triggerType: 'paragraph' }` |
| `Collapsible Heading 1` | `collapsible` | `{ triggerType: 'heading', level: 1 }` |
| `Collapsible Heading 2` | `collapsible` | `{ triggerType: 'heading', level: 2 }` |
| `Collapsible Heading 3` | `collapsible` | `{ triggerType: 'heading', level: 3 }` |
| `Collapsible Heading 4` | `collapsible` | `{ triggerType: 'heading', level: 4 }` |

Call the command from script:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().collapsible().triggerType('heading').level(2).apply();
editor.commands().collapsible().triggerType('paragraph').apply();
```

Slash commands load through `EditorExtension.SlashCommand`. See `features.md` for the full slash command setup and its `ItemSelect` event.

## Indentation Shortcuts

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Indent** | <kbd>Tab</kbd> | <kbd>Tab</kbd> | Increases the indentation level of a list item or text. |
| **Outdent** | <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Decreases the indentation level of a list item or text. |

For the other block formats see [block-quote.md](block-quote.md), [callout.md](callout.md), [codeblock.md](codeblock.md), and [toolbar.md](toolbar.md#built-in-toolbar-items-and-the-extension-each-needs).

## API Reference

### CollapsibleCommandBuilder

**Builder class**: sets the trigger type and heading level before dispatching the `collapsible` command. Get it with `editor.commands().collapsible()`.

#### Methods

##### `triggerType(type: 'heading' | 'paragraph')`
Set whether the block is a collapsible heading or paragraph.
**Returns:** `this`

##### `level(level: 1 | 2 | 3 | 4)`
Set the heading level (used with `triggerType('heading')`).
**Returns:** `this`

##### `apply()`
Execute the collapsible command with the set options.
**Returns:** `void`

---
