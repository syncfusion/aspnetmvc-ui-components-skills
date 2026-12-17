# Slash Command in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Enabling the Slash Command](#enabling-the-slash-command)
- [Available Items](#available-items)
- [Configure Slash Command Items](#configure-slash-command-items)
- [Set the Popup Size](#set-the-popup-size)
- [Add Custom Slash Command Items](#add-custom-slash-command-items)
- [Use the ItemSelect Event](#use-the-itemselect-event)
- [Selection and Lifecycle Behavior](#selection-and-lifecycle-behavior)
- [API Reference](#api-reference)

The slash command gives users a quick way to apply formatting, insert elements and run custom commands by typing the `/` character. A popup lists commands for headings, lists, callouts, tables, images and more. The user filters the list by typing and picks a command with the mouse or the keyboard.

N> The samples assume the `Syncfusion.AspNetMvc.RichTextEditorUI` package, a theme and `@Html.EJS().ScriptManager()` are set up. Add `@using Syncfusion.EJ2.RichTextEditorUI` to views that use `EditorExtension`. Item arrays are declared in the view in a `@{ }` block and passed with `ViewBag`.

## Enabling the Slash Command

Load `EditorExtension.SlashCommand`, which is also part of `EditorExtension.Standard`. Once loaded, the popup appears when the user types `/` in the editor.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.SlashCommand })
    .Render()
```

Each built-in item needs the extension of its feature. An item appears only when its extension is loaded; otherwise the editor leaves it out and logs a console warning that names the missing extension.

## Available Items

When `Items` is not set, the following items are available (those whose extension is loaded):

| Item | Type | Dispatches | Extension |
| --- | --- | --- | --- |
| `Paragraph` | `Basic Block` | `paragraph` | Basic preset |
| `Emoji` | `Inline` | opens the emoji picker | `EditorExtension.Emoji` |
| `Heading 1` – `Heading 4` | `Basic Block` | `heading1` – `heading4` | Basic preset |
| `NumberedList` | `Basic Block` | `numberedList` | Basic preset |
| `BulletList` | `Basic Block` | `bulletList` | Basic preset |
| `Checklist` | `Basic Block` | `checklist` | `EditorExtension.Checklist` |
| `Blockquote` | `Basic Block` | `blockQuote` | Basic preset |
| `Info` | `Basic Block` | `calloutInfo` | `EditorExtension.Callout` |
| `Warning` | `Basic Block` | `calloutWarning` | `EditorExtension.Callout` |
| `Error` | `Basic Block` | `calloutError` | `EditorExtension.Callout` |
| `Success` | `Basic Block` | `calloutSuccess` | `EditorExtension.Callout` |
| `Note` | `Basic Block` | `calloutNote` | `EditorExtension.Callout` |
| `Collapsible Paragraph` | `Basic Block` | `collapsible` with `triggerType: 'paragraph'` | `EditorExtension.Collapsible` |
| `Collapsible Heading 1` – `Collapsible Heading 4` | `Basic Block` | `collapsible` with `level: 1` – `4` | `EditorExtension.Collapsible` |
| `Link` | `Inline` | opens the link dialog | Basic preset |
| `Image` | `Media` | opens the insert image dialog | `EditorExtension.Image` |
| `Table` | `Basic Block` | opens the insert table dialog | `EditorExtension.Table` |

The `Dispatches` column shows the editor command the item routes through. Built-in items run their default action themselves; `ItemSelect` is raised for them as well, and `args.cancel = true` stops the default action.

## Configure Slash Command Items

`SlashCommandSettings.Items` controls which items appear in the popup. By default, every built-in item is included. Set `Items` to:

- **Restrict** the popup to a subset of built-ins.
- **Reorder** items. The array order is the popup order.
- **Add** custom items alongside or in place of built-ins.
- **Remove** specific groups, for example to hide all `Media` items.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph",
        "Heading 1",
        "Heading 2",
        "BulletList",
        "NumberedList",
        "Table",
        "Image"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Render()
```

Items are filtered as the user types after `/`. The popup narrows to items whose `text` or `description` matches the typed query. Backspace restores the full list.

## Set the Popup Size

`PopupWidth` (default `"300px"`) and `PopupHeight` (default `"320px"`) accept pixel strings, numbers (treated as pixels) or percentages.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsPopupHeight = "400px";
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => { e.PopupWidth("360px"); e.PopupHeight(ViewBag.slashCommandSettingsPopupHeight); })
    .Render()
```

## Add Custom Slash Command Items

Custom items extend the popup with commands the built-in set does not cover. Each custom item is an object with these fields:

| Property | Type | Description |
| --- | --- | --- |
| `text` | `string` | Label shown in the popup. |
| `command` | `string` | Logical name of the command. Used for grouping, identification in the `ItemSelect` event, and routing. |
| `iconCss` | `string` | CSS class for the leading icon (for example, `e-icons e-link`). |
| `description` | `string` | Optional secondary text shown beneath the label. |
| `type` | `string` | Group used to classify the item in the popup. Built-in values are `'Inline'`, `'Basic Block'` and `'Media'`. Custom strings are allowed. |

A custom item is any element of `Items` that is not one of the built-in names. Mixing built-ins and custom items in the same array is supported; declare the array as `object[]`.

When a custom item is selected, the editor does not run any command on its own. Your `ItemSelect` handler performs the action.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new object[] {
        "Paragraph",
        "Heading 1",
        "BulletList",
        new {
            text = "Signature",
            command = "signature",
            iconCss = "e-icons e-signature",
            type = "Custom",
            description = "Insert your signature"
        }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => { e.Items(ViewBag.slashCommandSettingsItems); e.ItemSelect("onSlashCommandSettingsItemSelect"); })
    .Render()

<script>
    function onSlashCommandSettingsItemSelect(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.itemData.command === 'signature') {
            editor.commands().insertContent().content('<p>Best regards,<br>Alex</p>').apply();
        }
    }
</script>
```

## Use the ItemSelect Event

`SlashCommandSettings.ItemSelect` fires when the user picks an item from the popup. Bind it with the name of a JavaScript function. The handler receives these arguments:

| Property | Type | Description |
| --- | --- | --- |
| `isInteracted` | `boolean` | `true` when the selection was triggered by user interaction (mouse, keyboard or touch); `false` for programmatic selection. |
| `item` | `HTMLLIElement` | The selected DOM list item. |
| `itemData` | object | The data of the selected item, matching the entry declared in `Items` (`text`, `command`, `iconCss`, `type`, `description`). |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | The original event. |
| `cancel` | `boolean` | Set to `true` to stop the default action of a built-in item. |

Branch on `args.itemData.command` so one handler serves many custom items. Run the action through the `commands()` builder:

```cshtml
@{
    ViewBag.slashCommandSettingsItems = new object[] {
        "Paragraph",
        new { text = "Inline code", command = "inlineCode", iconCss = "e-icons e-code", type = "Inline", description = "Format as code" }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => { e.Items(ViewBag.slashCommandSettingsItems); e.ItemSelect("onItemSelect"); })
    .Render()

<script>
    function onItemSelect(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.itemData.command === 'inlineCode') {
            editor.commands().inlineCode().apply();
        }
    }
</script>
```

## Selection and Lifecycle Behavior

- **Caret restoration**: the popup saves the editor's selection when filtering and restores it before the item is selected, so the chosen command applies to the position where `/` was typed.
- **Filtering**: items are filtered as the user types after `/`. The match is against the item's `text` and `description` fields.
- **Read-only and disabled editors**: when `ReadOnly` is `true` or `Enabled` is `false`, the slash command popup does not appear.
- **Destroy**: when the editor instance is destroyed, the slash command module removes its listeners and tears down the popup. No manual cleanup is required.
- **Default labels**: the popup's text and descriptions come from the editor's locale.

For the block formats this popup can insert, see the callout, collapsible, block quote and lists references. For the `commands()` builder used in a custom `ItemSelect` handler, see the methods reference.

## API Reference

### SlashCommandSettings

Configures the slash command through `.SlashCommandSettings(e => { ... })`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Items` | `string[]` / `object[]` | `Paragraph`, `Emoji`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4`, `NumberedList`, `BulletList`, `Checklist`, `Blockquote`, `Table`, `Link`, `Image`, `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`, `Info`, `Warning`, `Error`, `Success`, `Note` | Defines the items shown in the popup. |
| `PopupHeight` | `string` / `int` | `"320px"` | Height of the popup. Pixels, numbers (treated as pixels) or percentages. |
| `PopupWidth` | `string` / `int` | `"300px"` | Width of the popup. Pixels, numbers (treated as pixels) or percentages. |
| `ItemSelect` | event, JS function name | - | Raised when an item is selected. Set `args.cancel` to `true` to prevent the default command. |

### Built-in item names

`Paragraph`, `Emoji`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4`, `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`, `Blockquote`, `Info`, `Warning`, `Error`, `Success`, `Note`, `NumberedList`, `BulletList`, `Checklist`, `Table`, `Image`, `Link`.

### Item types

Built-in group values for `type`: `Inline`, `Basic Block`, `Media`. Custom strings are allowed and create their own group.

### ItemSelect arguments

`cancel`, `isInteracted`, `item`, `itemData`, `originalEvent` (see [Use the ItemSelect Event](#use-the-itemselect-event)).

### Custom item fields

`text`, `command`, `iconCss`, `description`, `type` (see [Add Custom Slash Command Items](#add-custom-slash-command-items)).
