# Callouts in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Available Types](#available-types)
- [Configuring Callouts](#configuring-callouts)
- [Commands Support](#commands-support)
- [API Reference](#api-reference)

Callouts highlight a block of text with a status indicator. The Modern Rich Text Editor ships five callout variants: `Info`, `Success`, `Warning`, `Error` and `Note`. Load `EditorExtension.Callout` (also part of `EditorExtension.Standard`). Each variant is available through:

- the `Callout` split-button toolbar item, which shows all five variants in one dropdown;
- the individual toolbar items `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError` and `CalloutNote`;
- the slash-command popup, where each variant is its own entry.

## Available Types

| Variant | Toolbar item | Slash-command entry |
| --- | --- | --- |
| Info | `CalloutInfo` | `Info` |
| Success | `CalloutSuccess` | `Success` |
| Warning | `CalloutWarning` | `Warning` |
| Error | `CalloutError` | `Error` |
| Note | `CalloutNote` | `Note` |

All five variants use the same `callout` command with a `CalloutCommand` payload (`{ callout: 'info' | 'success' | 'warning' | 'error' | 'note' }`).

## Configuring Callouts

Add the `Callout` split-button to expose all five variants through a single toolbar control, or add the variant items you need.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "Callout" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Callout })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

To add only some variants as separate toolbar buttons:

```csharp
ViewBag.toolbarSettingsItems = new string[] { "CalloutInfo", "CalloutWarning", "CalloutNote" };
```

To surface the variants through the slash-command popup, load `EditorExtension.SlashCommand` and list the matching entries in `SlashCommandSettings` `Items`:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new string[] { "Info", "Success", "Warning", "Error", "Note" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Callout, EditorExtension.SlashCommand })
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Placeholder("Type / for slash commands...")
    .Render()
```

## Commands Support

The `callout` command accepts a `CalloutCommand` payload (`{ callout: 'info' | 'success' | 'warning' | 'error' | 'note' }`). The following table shows how every public surface dispatches the same command with the matching variant.

| Public surface | Identifier | Dispatched command | Payload `callout` |
| --- | --- | --- | --- |
| Toolbar split-button | `Callout` (child: `CalloutInfo`) | `callout` | `'info'` |
| Toolbar split-button | `Callout` (child: `CalloutSuccess`) | `callout` | `'success'` |
| Toolbar split-button | `Callout` (child: `CalloutWarning`) | `callout` | `'warning'` |
| Toolbar split-button | `Callout` (child: `CalloutError`) | `callout` | `'error'` |
| Toolbar split-button | `Callout` (child: `CalloutNote`) | `callout` | `'note'` |
| Slash command | `Info` | `callout` | `'info'` |
| Slash command | `Success` | `callout` | `'success'` |
| Slash command | `Warning` | `callout` | `'warning'` |
| Slash command | `Error` | `callout` | `'error'` |
| Slash command | `Note` | `callout` | `'note'` |

Call the command from script:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().callout().callout('warning').apply();
```

The callout-variant items `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError` and `CalloutNote` are also accepted as identifiers in the Text Quick Toolbar array; see [toolbar.md](toolbar.md#quick-toolbars).

Slash commands load through `EditorExtension.SlashCommand`. See `features.md` for the full slash command setup.

For the other block formats see [block-quote.md](block-quote.md), [codeblock.md](codeblock.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md#built-in-toolbar-items-and-the-extension-each-needs).

## API Reference

### CalloutCommandBuilder

**Builder class**: sets the callout variant (`info`, `warning`, `error`, `success` or `note`) before dispatching the toggle to the headless editor. Get it with `editor.commands().callout()`.

#### Methods

##### `callout(variant: string)`
Set the callout variant.
**Returns:** `this`

##### `apply()`
Execute the callout command with the set options.
**Returns:** `void`

---
