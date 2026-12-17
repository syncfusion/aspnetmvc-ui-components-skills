# Lists in ASP.NET MVC Modern Rich Text Editor

Numbered lists, bulleted lists, list style dropdowns, checklists (task lists) and nested lists in the `RichTextEditorUI` helper, configured with `ListSettings` and driven from code with `commands()`.

## Table of Contents
- [Setup and Required Extensions](#setup-and-required-extensions)
- [Toolbar Items](#toolbar-items)
- [ListSettings](#listsettings)
- [Numbered and Bulleted Lists](#numbered-and-bulleted-lists)
- [List Style Dropdowns (NumberFormatList / BulletFormatList)](#list-style-dropdowns-numberformatlist--bulletformatlist)
- [Customizing List Style Items](#customizing-list-style-items)
- [Checklists](#checklists)
- [Nested Lists](#nested-lists)
- [Slash Command and Markdown Triggers](#slash-command-and-markdown-triggers)
- [List Commands from Code](#list-commands-from-code)
- [Intercepting List Commands](#intercepting-list-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup and Required Extensions

| Feature | Extension | Preset |
| --- | --- | --- |
| Numbered / bulleted lists, list style dropdowns | `EditorExtension.List` | `EditorExtension.Basic` (default) |
| Checklist (task list) | `EditorExtension.Checklist` **plus** `EditorExtension.List` | `EditorExtension.Standard` |
| Tab / Shift+Tab nesting via key bindings, `Indent` / `Outdent` items | `EditorExtension.IndentOutdent` | `EditorExtension.Standard` |
| Slash command list items | `EditorExtension.SlashCommand` | `EditorExtension.Standard` |

`EditorExtension.Checklist` adds the task-list schema; the Checklist action is routed by the list plugin, so the list extension must be loaded too. `EditorExtension.Basic` and `EditorExtension.Standard` already include lists, so `{ EditorExtension.Basic, EditorExtension.Checklist }` works.

General rules:
- Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view when you use `EditorExtension`.
- Load the theme `<link>` and `ej2.min.js` in `_Layout.cshtml`, and call `@Html.EJS().ScriptManager()` before `</body>`.
- A non-empty `Extensions` array replaces the default `EditorExtension.Basic`; include a preset together with individual extensions.
- Loading an extension does not add toolbar items; add them to `ToolbarSettings.Items`. Items whose extension is missing are dropped with a console warning.

## Toolbar Items

| Item | Type | Description | Extension |
| --- | --- | --- | --- |
| `NumberedList` | button | Toggles a numbered list | List |
| `BulletList` | button | Toggles a bulleted list | List |
| `NumberFormatList` | split button | Numbered list + dropdown of number styles | List |
| `BulletFormatList` | split button | Bulleted list + dropdown of bullet styles | List |
| `Checklist` | button | Toggles a checklist | Checklist + List |

The default toolbar already contains `NumberFormatList` and `BulletFormatList`.

## ListSettings

Set it with `.ListSettings(e => { ... })`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `NumberFormatListItems` | array | 6 number styles (below) | Entries of the `NumberFormatList` dropdown |
| `BulletFormatListItems` | array | 3 bullet styles (below) | Entries of the `BulletFormatList` dropdown |
| `ChecklistType` | `"Circle"` \| `"Square"` | `"Square"` | Checkbox marker shape of checklist items |

Built-in style values:

- Number: `decimal`, `lower-alpha`, `lower-greek`, `upper-roman`, `lower-roman`, `upper-alpha`
- Bullet: `disc`, `circle`, `square`

Default dropdown entries:

| Dropdown | Text | `listType` |
| --- | --- | --- |
| Number | Number | `decimal` |
| Number | Lower Greek | `lower-greek` |
| Number | Lower Roman | `lower-roman` |
| Number | Upper Alpha | `upper-alpha` |
| Number | Lower Alpha | `lower-alpha` |
| Number | Upper Roman | `upper-roman` |
| Bullet | Disc | `disc` |
| Bullet | Circle | `circle` |
| Bullet | Square | `square` |

## Numbered and Bulleted Lists

Select one or more paragraphs and click the item to create the list; the commands are toggles, so clicking again inside the list turns it back into paragraphs.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "NumberedList", "BulletList" };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Value("<p>First step</p><p>Second step</p><p>Third step</p>")
    .Render()
```

## List Style Dropdowns (NumberFormatList / BulletFormatList)

`NumberFormatList` and `BulletFormatList` are split buttons: the main part toggles the list, the arrow opens a style dropdown (each entry runs the `setListStyle` command). The number dropdown offers Number, Lower Greek, Lower Roman, Upper Alpha, Lower Alpha and Upper Roman; the bullet dropdown offers Disc, Circle and Square.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "NumberFormatList", "BulletFormatList" };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Customizing List Style Items

Use `ListSettings.NumberFormatListItems` and `ListSettings.BulletFormatListItems` to choose the styles in each dropdown. Each item has an `id`, the `text` shown, the `command` (`"setListStyle"`) and the CSS `listType`.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.listSettingsNumberFormatListItems = new object[] {
        new { id = "NumberDecimal", text = "1, 2, 3", command = "setListStyle", listType = "decimal" },
        new { id = "NumberUpperRoman", text = "I, II, III", command = "setListStyle", listType = "upper-roman" }
    };
    ViewBag.listSettingsBulletFormatListItems = new object[] {
        new { id = "BulletDisc", text = "Disc", command = "setListStyle", listType = "disc" },
        new { id = "BulletSquare", text = "Square", command = "setListStyle", listType = "square" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "NumberFormatList", "BulletFormatList" };
}

@Html.EJS().RichTextEditorUI("editor")
    .ListSettings(e => { e.NumberFormatListItems(ViewBag.listSettingsNumberFormatListItems); e.BulletFormatListItems(ViewBag.listSettingsBulletFormatListItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

The list plugin applies the built-in styles listed in [ListSettings](#listsettings). Use them with custom labels to rename or reorder dropdown entries.

## Checklists

A checklist shows a checkbox before each item. Users click the checkbox to mark the item done; Enter adds a new unchecked item. Saved HTML uses `<li data-type="taskItem">` items.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "NumberFormatList", "BulletFormatList", "Checklist" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Checklist })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Checklist marker style

`ListSettings.ChecklistType` sets the checkbox shape: `"Square"` (default) or `"Circle"`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Checklist" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Checklist })
    .ListSettings(e => e.ChecklistType("Circle"))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Nested Lists

Press Tab at the start of a list item to nest it under the item above, and Shift + Tab to move it back out. These keys are the `indents` / `outdents` key bindings, registered by `EditorExtension.IndentOutdent` (part of `EditorExtension.Standard`). The `Indent` / `Outdent` toolbar items and `commands().indent()` / `outdent()` do the same from the toolbar or code. List nesting with Tab keeps working when `InteractionSettings.EnableTabKeyIndent` is `false`; to turn it off, clear the bindings with `.KeyBindings(new { indents = "", outdents = "" })`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "NumberFormatList", "BulletFormatList", "|", "Outdent", "Indent" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.IndentOutdent })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Value("<ol><li><p>Parent</p><ol><li><p>Child</p></li></ol></li></ol>")
    .Render()
```

## Slash Command and Markdown Triggers

Slash items (need `EditorExtension.SlashCommand`): `NumberedList`, `BulletList`, `Checklist` (the last also needs `EditorExtension.Checklist`). All three are in the default `SlashCommandSettings.Items`.

```cshtml
@{
    ViewBag.slashCommandSettingsItems = new string[] { "Paragraph", "Heading 2", "NumberedList", "BulletList", "Checklist" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .SlashCommandSettings(e => e.Items(ViewBag.slashCommandSettingsItems))
    .Render()
```

Auto-format (`InteractionSettings.EnableAutoFormat`, default `true`): `1. ` at the start of a paragraph starts a numbered list; `- ` or `* ` starts a bulleted list.

## List Commands from Code

| Builder | Event command name | Payload | Description |
| --- | --- | --- | --- |
| `numberedList()` | `numberedList` | `.options({ listType?, keepMarks? })` | Toggles a numbered list; optional style |
| `bulletList()` | `bulletList` | `.options({ listType?, keepMarks? })` | Toggles a bulleted list; optional style |
| `setListStyle()` | `setListStyle` | `.listType(style)` | Applies a numbered/bulleted style (creates the list if needed) |
| `toggleTaskList()` | `checklist` | - | Toggles a checklist |

`options` fields: `listType` (a number or bullet style), `keepMarks` (keep active marks on the new item).

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button id="roman" onmousedown="event.preventDefault()" onclick="romanList()">I, II, III</button>
<button id="bullets" onmousedown="event.preventDefault()" onclick="getEditor().commands().bulletList().apply()">Bullets</button>
<button id="square" onmousedown="event.preventDefault()" onclick="getEditor().commands().setListStyle().listType('square').apply()">Square</button>
<button id="tasks" onmousedown="event.preventDefault()" onclick="getEditor().commands().toggleTaskList().apply()">Checklist</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Checklist })
    .Render()

<script>
    function getEditor() {
        return document.getElementById('editor').ej2_instances[0];
    }
    function romanList() {
        getEditor().commands().numberedList().options({ listType: 'upper-roman' }).apply().then(function (result) {
            console.log(result.status);
        });
    }
</script>
```

The `onmousedown` handler keeps the editor selection while a button outside the editor is clicked.

All list builder calls:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().numberedList().apply();
editor.commands().numberedList().options({ listType: 'lower-alpha', keepMarks: true }).apply();
editor.commands().bulletList().apply();
editor.commands().bulletList().options({ listType: 'circle' }).apply();
editor.commands().setListStyle().listType('lower-roman').apply();
editor.commands().toggleTaskList().apply();
editor.commands().indent().apply();   // nest (needs EditorExtension.IndentOutdent)
editor.commands().outdent().apply();  // lift (needs EditorExtension.IndentOutdent)
```

Use `toggleTaskList()` for checklists (its event command name is `checklist`) and call `numberedList()` / `bulletList()` again to remove a list.

## Intercepting List Commands

Bind `BeforeCommandExecute` and `CommandExecuted` by JavaScript function name.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .CommandExecuted("onCommandExecuted")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        // Force numbered lists created from toolbar/keyboard to use upper-roman.
        if (args.command === 'numberedList' && !(args.value && args.value.listType)) {
            args.value = Object.assign({}, args.value, { listType: 'upper-roman' });
        }
        // Disallow checklists in this form.
        if (args.command === 'checklist') {
            args.cancel = true;
        }
    }

    function onCommandExecuted(args) {
        if (args.command === 'setListStyle') {
            console.log('List style now', args.value.listType, args.status);
        }
    }
</script>
```

## Keyboard Shortcuts

| `KeyBindings` key | Default (Windows) | macOS | Action | Registered by |
| --- | --- | --- | --- | --- |
| `ordered-list` | Ctrl + Shift + O | Cmd + Shift + O | Numbered list | List |
| `unordered-list` | Ctrl + Alt + O | Cmd + Option + O | Bulleted list | List |
| `indents` | Tab | Tab | Nest list item | IndentOutdent |
| `outdents` | Shift + Tab | Shift + Tab | Lift list item | IndentOutdent |

Rebind or remove a binding by passing an object to `.KeyBindings(...)`, for example `.KeyBindings(new { indents = "", outdents = "" })`.

## Common Use Cases

**To-do editor**: `Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Checklist })`, toolbar `{ "Checklist", "BulletList", "|", "Bold" }`, slash items `{ "Checklist", "BulletList" }`.

**Legal/outline numbering**: number items `{ text = "1.", listType = "decimal" }`, `{ text = "a.", listType = "lower-alpha" }`, `{ text = "i.", listType = "lower-roman" }` (with `id` and `command = "setListStyle"`), plus `EditorExtension.IndentOutdent` for nesting; apply a style per level with `setListStyle().listType(...)`.

**Only one bullet style**: a single bullet item in `BulletFormatListItems`, or use the plain `BulletList` button in place of `BulletFormatList`.

**"Convert to steps" button**: select paragraphs, then `commands().numberedList().options({ listType: 'decimal' }).apply()`.

**Turn off list creation by typing `1. ` / `- `**: `.InteractionSettings(e => e.EnableAutoFormat(false))` (this also turns off heading/quote/code auto-format).

**Count checked items**: after `getHtml()`, query the parsed HTML for `li[data-type="taskItem"]` and read the checked state from the saved markup in your app.

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `Checklist` item missing (console: `"task-list" extension is not loaded`) | Add `EditorExtension.Checklist` |
| Checklist toggles nothing | The list extension is missing; use a preset or add `EditorExtension.List` |
| Toolbar list item ignored | Use the names `NumberedList`, `BulletList`, `NumberFormatList`, `BulletFormatList`, `Checklist` |
| Custom list style (`lower-latin`, emoji marker) does nothing | The built-in styles in [ListSettings](#listsettings) are the ones applied; give them custom labels |
| Tab does not nest list items | Load `EditorExtension.IndentOutdent` (or `EditorExtension.Standard`); check `KeyBindings` `indents` is not cleared |
| Checklist builder is not found on `commands()` | Call `commands().toggleTaskList()` |
| Style or event option is ignored | Pass `ViewBag` arrays/objects declared in the view and event handlers by function name string |
| Need to respond to list changes | Use `BeforeCommandExecute` and `CommandExecuted` with `commands()` |
