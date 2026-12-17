# Editor Methods and Commands in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [About This Reference](#about-this-reference)
- [The Command Builder](#the-command-builder)
- [Inline Format Commands](#inline-format-commands)
- [Color Commands](#color-commands)
- [Typography Commands](#typography-commands)
- [Block Format Commands](#block-format-commands)
- [List Commands](#list-commands)
- [Command and Payload Summary](#command-and-payload-summary)
- [Instance Members](#instance-members)
- [Accessing the Editor Instance](#accessing-the-editor-instance)
- [Settings Object Property Access](#settings-object-property-access)
- [Documented Types](#documented-types)
- [API Reference](#api-reference)

## About This Reference

This page consolidates the programmatic entry points of the Modern Rich Text Editor in ASP.NET MVC: the `commands()` builder, its setters and payloads, and the editor instance members.

Formatting commands are reachable through two equivalent routes: a toolbar click and the fluent `commands()` chain. Both run through the same `BeforeCommandExecute` / `CommandExecuted` pipeline and share the same cancellation and history behavior.

## The Command Builder

All formatting commands are reached through the editor's fluent command builder and end with `apply()`:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().<builder>().<setter>().apply();
```

Toggle commands carry no payload: calling them flips the mark for the selection, or sets the active typing mark when the caret is collapsed. Commands with a payload chain a setter between the builder and `apply()`.

## Inline Format Commands

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().bold().apply();
editor.commands().italic().apply();
editor.commands().underline().apply();
editor.commands().strikethrough().apply();
editor.commands().subscript().apply();
editor.commands().superscript().apply();
editor.commands().inlineCode().apply();
editor.commands().clearFormat().apply();
editor.commands().uppercase().apply();
editor.commands().lowercase().apply();
```

| Builder | Setter | Effect |
| --- | --- | --- |
| `bold()` | — | Toggles bold on the selection. |
| `italic()` | — | Toggles italic on the selection. |
| `underline()` | — | Toggles underline on the selection. |
| `strikethrough()` | — | Toggles strikethrough on the selection. |
| `subscript()` | — | Toggles subscript on the selection. |
| `superscript()` | — | Toggles superscript on the selection. |
| `inlineCode()` | — | Toggles the inline code mark. |
| `clearFormat()` | — | Removes all inline marks from the selection. |
| `uppercase()` | — | Transforms the selection to uppercase. |
| `lowercase()` | — | Transforms the selection to lowercase. |

`clearFormat` strips every inline mark (bold, italic, underline, strikethrough, subscript, superscript, code, color, highlight, font size and font family) from the current selection without changing the block structure.

## Color Commands

Both color commands share the `ColorCommand { color: string }` payload. An empty string removes the corresponding mark from the selection.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];

// Apply a color
editor.commands().fontColor().color('#DC2626').apply();
editor.commands().backgroundColor().color('rgba(255, 247, 199, 1)').apply();

// Remove a color
editor.commands().fontColor().color('').apply();
editor.commands().backgroundColor().color('').apply();
```

| Builder | Setter | Payload | Effect |
| --- | --- | --- | --- |
| `fontColor()` | `color(color)` | `ColorCommand` | Applies or removes a foreground color. |
| `backgroundColor()` | `color(color)` | `ColorCommand` | Applies or removes a highlight (background) color. |

The empty string is the signal to remove a color mark. Any other value is treated as a literal color.

## Typography Commands

### Font Size

```javascript
editor.commands().fontSize().size('16px').apply();
editor.commands().fontSize().size('').apply(); // remove the font size
```

`size` accepts any CSS size string, such as `'12px'`, `'1.5em'`, `'small'` or `'120%'`. The default dropdown item sends `{ size: 'Default' }`, which removes the font size.

### Font Family

```javascript
editor.commands().fontName().family('Georgia, serif').apply();
editor.commands().fontName().family('').apply(); // remove the font family
```

The toolbar item is named `FontName`, and the command name and mark type are both `fontFamily`. The builder is `.fontName()`, matching the toolbar item.

## Block Format Commands

```javascript
editor.commands().paragraph().apply();
editor.commands().heading1().apply();
editor.commands().heading2().apply();
editor.commands().heading3().apply();
editor.commands().heading4().apply();
editor.commands().blockQuote().apply();
editor.commands().horizontalRule().apply();
```

| Command | Payload | Effect |
| --- | --- | --- |
| `paragraph` | — | Converts the current block to a paragraph. |
| `heading1` | — | Converts the current block to a level-1 heading. |
| `heading2` | — | Converts the current block to a level-2 heading. |
| `heading3` | — | Converts the current block to a level-3 heading. |
| `heading4` | — | Converts the current block to a level-4 heading. |
| `blockQuote` | — | Toggles blockquote on the current block. |
| `horizontalRule` | — | Inserts an `<hr>` element at the cursor. |
| `codeBlock` | `CodeBlockCommand` (`{ language: string }`) | Inserts or converts to a code block with the given language. |
| `callout` | `CalloutCommand` (`{ callout: 'info' \| 'success' \| 'warning' \| 'error' \| 'note' }`) | Toggles a callout block of the given variant. |
| `collapsible` | `ToggleCollapsiblePayload` (`{ triggerType: 'paragraph' \| 'heading', level?: 1 \| 2 \| 3 \| 4 }`) | Toggles a collapsible section of the given type and level. |

```javascript
editor.commands().codeBlock().language('csharp').apply();
editor.commands().callout().callout('warning').apply();
editor.commands().collapsible().triggerType('heading').level(2).apply();
```

`codeBlock` requires `EditorExtension.CodeBlock`, `callout` requires `EditorExtension.Callout` and `collapsible` requires `EditorExtension.Collapsible`. All three are part of `EditorExtension.Standard`.

## List Commands

```javascript
// Numbered list with the default decimal format
editor.commands().numberedList().apply();

// Numbered list with a specific format
editor.commands().numberedList().options({ listType: 'upper-alpha' }).apply();

// Bulleted list with the default disc bullets
editor.commands().bulletList().apply();

// Bulleted list with a specific style
editor.commands().bulletList().options({ listType: 'square' }).apply();

// Toggle a checklist
editor.commands().toggleTaskList().apply();
```

| Builder | Setter | Payload | Effect |
| --- | --- | --- | --- |
| `numberedList()` | `options({ listType })` | `{ listType?: string }` | Inserts a numbered list or applies numbering to the selection. |
| `bulletList()` | `options({ listType })` | `{ listType?: string }` | Inserts a bulleted list or applies bullets to the selection. |
| `toggleTaskList()` | — | — | Inserts a checklist, or removes checklist formatting when the selection is already a checklist. |

`setListStyle` changes the numbering or bullet format of an existing list without creating a new one.

```javascript
editor.commands().setListStyle().listType('lower-roman').apply();
```

**Valid `listType` values:**

| List | Values |
| --- | --- |
| Numbered | `'decimal'`, `'lower-alpha'`, `'upper-alpha'`, `'lower-roman'`, `'upper-roman'`, `'lower-greek'` |
| Bulleted | `'disc'`, `'circle'`, `'square'` |

`toggleTaskList` requires `EditorExtension.Checklist` (part of `EditorExtension.Standard`).

## Command and Payload Summary

| Command | Payload type | Payload shape |
| --- | --- | --- |
| `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `clearFormat`, `uppercase`, `lowercase` | — | No payload. |
| `fontColor`, `backgroundColor` | `ColorCommand` | `{ color: string }`. An empty string removes the mark. |
| `fontSize` | — | `size(cssSize)`: `'12px'`, `'1.5em'`, `'small'`, `'120%'`. An empty string removes it. |
| `fontName` | — | `family(fontFamily)`. An empty string removes it. The mark and command name are `fontFamily`. |
| `paragraph`, `heading1`–`heading4`, `blockQuote`, `horizontalRule` | — | No payload. |
| `codeBlock` | `CodeBlockCommand` | `{ language: string }` |
| `callout` | `CalloutCommand` | `{ callout: 'info' \| 'success' \| 'warning' \| 'error' \| 'note' }` |
| `collapsible` | `ToggleCollapsiblePayload` | `{ triggerType: 'paragraph' \| 'heading', level?: 1 \| 2 \| 3 \| 4 }` |
| `numberedList`, `bulletList` | — | `options({ listType })` |
| `toggleTaskList` | — | No payload. |

These block-format command names are members of `EditorCommandMap`. The editor runs them when the matching toolbar item or slash command is activated.

## Instance Members

### Accessing the Editor Instance

Get the instance from the rendered element. The editor id is the string passed to `Html.EJS().RichTextEditorUI("editor")`.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
```

Call methods after the editor is created, for example from an event handler, the `Created` event, or a script that runs after the page has loaded.

### getText()

Returns the editor content as plain text. The following sample counts words:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
var words = editor.getText().trim().split(/\s+/).filter(Boolean).length;
```

### updateToolbarItems(updates)

Applies a batch of add, remove, show, hide, enable and disable operations to the toolbar. The editor updates only what changed instead of re-rendering the whole toolbar, so an open dropdown or the current focus is not disturbed.

```javascript
editor.updateToolbarItems([
    { action: 'add', index: 0, item: 'Table' },
    { action: 'disable', itemId: 'Bold' }
]);
```

### refresh()

Re-renders the component after a settings property is changed from script. Use it together with direct settings changes:

```javascript
function onToolbarTypeChange(value) {
    var editor = document.getElementById('editor').ej2_instances[0];
    editor.toolbarSettings.type = value;
    editor.refresh();
}
```

## Settings Object Property Access

Settings properties can be read and written on the instance from script.

| Property | Example |
| --- | --- |
| `toolbarSettings.type` | `editor.toolbarSettings.type = value;` |
| `toolbarSettings.position` | `editor.toolbarSettings.position = value;` |
| `toolbarSettings.enableFloating` | `editor.toolbarSettings.enableFloating = true;` |
| `listSettings.checklistType` | `editor.listSettings.checklistType = 'Square';` |

Call `editor.dataBind()` or `editor.refresh()` after changing a settings property.

## Documented Types

| Type | Shape |
| --- | --- |
| `ColorCommand` | `{ color: string }` |
| `CodeBlockCommand` | `{ language: string }` |
| `CalloutCommand` | `{ callout: 'info' \| 'success' \| 'warning' \| 'error' \| 'note' }` |
| `ToggleCollapsiblePayload` | `{ triggerType: 'paragraph' \| 'heading', level?: 1 \| 2 \| 3 \| 4 }` |
| `ISlashCommandItem` | `{ text: string; command: string; iconCss: string; description: string; type: string }` |
| `SlashCommandItemSelectArgs` | `{ isInteracted: boolean; item: HTMLLIElement; itemData: ISlashCommandItem; originalEvent: MouseEvent \| KeyboardEvent \| TouchEvent; cancel: boolean }` |
| `CustomToolbarItem` | Extends `ItemModel` with `actionId: string`, `windowsShortcutText?: string`, `macShortcutText?: string` |
| `LinkQuickToolbarItem` | `'Open' \| 'Copy' \| 'Edit' \| 'Remove' \| '\|' \| CustomToolbarItem` |
| `TableQuickToolbarItem` | `'Row' \| 'Column' \| 'Header' \| 'CellBackgroundColor' \| 'VerticalAlign' \| 'Align' \| 'Remove' \| '\|' \| CustomToolbarItem` |
| `ImageQuickToolbarItem` | `'AltText' \| 'Caption' \| 'Align' \| 'Display' \| 'WrapText' \| 'Dimension' \| 'Replace' \| 'Remove' \| '\|' \| CustomToolbarItem` |
| `BuiltInToolbarItem` | The union of built-in toolbar identifiers |
| `BuiltInToolbarItemConfig` | Wrapper for a built-in identifier, such as `{ item: 'Bold', align: 'Right' }` |
| `EditorCommandMap` | The map of command names to their payload types |
| `SlashCommandItems` | The union of built-in slash command entry strings |
| `ToolbarItem` | The full toolbar item union: built-in identifiers, built-in-with-config objects, custom items and the `'\|'` separator |

---

## API Reference

### CommandExecutor

Command executor that provides chainable builders for all commands. Returned by `editor.commands()`.

| Method | Description | Returns |
| --- | --- | --- |
| `backgroundColor()` | Builder for the `backgroundColor` command | `ColorCommandBuilder` |
| `blockQuote()` | Builder for the `blockQuote` command | `ToggleCommandBuilder` |
| `bold()` | Builder for the `bold` command | `ToggleCommandBuilder` |
| `bulletList()` | Builder for the `bulletList` command | `ListCommandBuilder` |
| `callout()` | Builder for the `callout` command | `CalloutCommandBuilder` |
| `clearFormat()` | Builder for the `clearFormat` command | `ToggleCommandBuilder` |
| `codeBlock()` | Builder for the `codeBlock` command | `CodeBlockCommandBuilder` |
| `collapsible()` | Builder for the `collapsible` command | `CollapsibleCommandBuilder` |
| `fontColor()` | Builder for the `fontColor` command | `ColorCommandBuilder` |
| `fontName()` | Builder for the `fontName` command | `FontFamilyCommandBuilder` |
| `fontSize()` | Builder for the `fontSize` command | `FontSizeCommandBuilder` |
| `heading1()` / `heading2()` / `heading3()` / `heading4()` | Builders for the heading commands | `ToggleCommandBuilder` |
| `horizontalRule()` | Builder for the `horizontalRule` command | `HorizontalRuleCommandBuilder` |
| `indent()` | Builder for the `indent` command | `ToggleCommandBuilder` |
| `inlineCode()` | Builder for the `inlineCode` command | `ToggleCommandBuilder` |
| `italic()` | Builder for the `italic` command | `ToggleCommandBuilder` |
| `link()` | Builder for the `link` command | `LinkCommandBuilder` |
| `lowercase()` | Builder for the `lowercase` command | `ToggleCommandBuilder` |
| `numberedList()` | Builder for the `numberedList` command | `ListCommandBuilder` |
| `outdent()` | Builder for the `outdent` command | `ToggleCommandBuilder` |
| `paragraph()` | Builder for the `paragraph` command | `ToggleCommandBuilder` |
| `redo()` / `undo()` | Builders for the history commands | `ToggleCommandBuilder` |
| `setListStyle()` | Builder for the `setListStyle` command | `ListStyleCommandBuilder` |
| `setTextAlign()` | Builder for the `setTextAlign` command | `AlignmentCommandBuilder` |
| `strikethrough()` | Builder for the `strikethrough` command | `ToggleCommandBuilder` |
| `subscript()` / `superscript()` | Builders for the subscript and superscript commands | `ToggleCommandBuilder` |
| `toggleTaskList()` | Builder for the `toggleTaskList` command | `ChecklistCommandBuilder` |
| `underline()` | Builder for the `underline` command | `ToggleCommandBuilder` |
| `uppercase()` | Builder for the `uppercase` command | `ToggleCommandBuilder` |

### HorizontalRuleCommandBuilder

Builder for the horizontal rule command.

| Method | Description |
| --- | --- |
| `apply()` | Executes the command. |

### CodeBlockCommandBuilder

Builder for the code block command.

| Method | Description | Returns |
| --- | --- | --- |
| `language(lang: string)` | Sets the code language. | `this` |
| `apply()` | Executes the code block command with the set options. | `void` |

### CollapsibleCommandBuilder

Builder for the collapsible command.

| Method | Description | Returns |
| --- | --- | --- |
| `level(level: 1 \| 2 \| 3 \| 4)` | Sets the heading level. | `this` |
| `triggerType(type: string)` | Sets the trigger type. | `this` |
| `apply()` | Executes the collapsible command. | `void` |
