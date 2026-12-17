# Tables in the ASP.NET MVC Modern Rich Text Editor

How to load tables, insert them from the grid, dialog, slash menu or code, edit them with the table quick toolbar (rows, columns, headers, merge/split, cell background, alignment, styles, properties dialogs), configure `TableSettings`, and drive every table command from `commands().table()` or the command events.

## Table of Contents
- [Required extension and items](#required-extension-and-items)
- [Insert a table](#insert-a-table)
- [TableSettings reference](#tablesettings-reference)
- [Table quick toolbar](#table-quick-toolbar)
- [Rows and columns](#rows-and-columns)
- [Header row and header column](#header-row-and-header-column)
- [Merge and split cells](#merge-and-split-cells)
- [Cell background color](#cell-background-color)
- [Cell alignment](#cell-alignment)
- [Table styles](#table-styles)
- [Table properties and cell properties dialogs](#table-properties-and-cell-properties-dialogs)
- [Column resize](#column-resize)
- [Delete a table](#delete-a-table)
- [commands().table() reference](#commandstable-reference)
- [Command names in BeforeCommandExecute / CommandExecuted](#command-names-in-beforecommandexecute--commandexecuted)
- [Keyboard shortcut](#keyboard-shortcut)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Required extension and items

| What | Value |
| --- | --- |
| Extension | `EditorExtension.Table` (included in `EditorExtension.Standard`, not in `EditorExtension.Basic`) |
| Toolbar item | `"Table"` (not in the default toolbar; add it) |
| Quick toolbar | `QuickToolbarSettings.Table` |
| Slash command item | `"Table"` (in the default slash items; needs `EditorExtension.SlashCommand`) |
| Command builder | `editor.commands().table()` |
| Shortcut action | `table` (default `ctrl+shift+e`, Cmd+Shift+E on macOS) |

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Table" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

With `.Extensions(new EditorExtension[] { EditorExtension.Standard })` the table extension is loaded, and you still add `"Table"` to `ToolbarSettings.Items` - presets never change the toolbar.

Theme and scripts (in `_Layout.cshtml`): the Modern Rich Text Editor theme `<link>` and `ej2.min.js` in the head, and `@Html.EJS().ScriptManager()` before `</body>`.

## Insert a table

| Entry point | Behavior |
| --- | --- |
| **Table** toolbar button | Opens a grid popup (10 columns x 3 rows of cells). Point to a size and click to insert. |
| Ctrl+Shift+E / Cmd+Shift+E | Opens the **Insert Table** dialog. |
| Slash menu (`/` then **Table**) | Opens the **Insert Table** dialog. |
| Insert Table dialog | Number inputs: columns 1-50 (default 3), rows 1-100 (default 3). The grid popup also has an entry that opens this dialog. `BeforeDialogOpen` reports `args.source === 'InsertTable'`. |
| Code | `commands().table().insertTable({ rows, columns, withHeaderRow })` |

`insertTable` payload:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `rows` | `number` | yes | Row count |
| `columns` | `number` | yes | Column count |
| `withHeaderRow` | `boolean` | no | Makes the first row a header row |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button onclick="insertTable()">Insert 3 x 4 table</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    function insertTable() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
    }
</script>
```

## TableSettings reference

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Resize` | `bool` | `true` | Shows column resize drag handles on tables. `false` turns column resizing off. |

`Resize` is the table setting. For default widths, styles or size limits, use the patterns in [Common use cases](#common-use-cases).

## Table quick toolbar

When the cursor is in a table, the table quick toolbar opens.

Default `QuickToolbarSettings.Table`:
`{ "Row", "Column", "|", "CellBackgroundColor", "Align", "VerticalAlign", "Styles", "|", "Remove" }`

All valid items:

| Item | Control | What it does | Command(s) raised |
| --- | --- | --- | --- |
| `Row` | dropdown | Insert row before / after, delete row; hosts the **Header Row** switch | `insertRowBefore`, `insertRowAfter`, `deleteRow`, `toggleHeaderRow` |
| `Column` | dropdown | Insert column left / right, delete column; hosts the **Header Column** switch | `insertColumnBefore`, `insertColumnAfter`, `deleteColumn`, `toggleHeaderColumn` |
| `Header` | button | Toggles the header row | `toggleHeaderRow` |
| `ColumnHeader` | button | Toggles the header column | `toggleHeaderColumn` |
| `CellBackgroundColor` | color picker | Background color of the selected cells | `tableCellBackground` |
| `Align` | dropdown | Horizontal alignment: left, center, right, justify | `setTableCellHorizontalAlign` |
| `VerticalAlign` | dropdown | Vertical alignment: top, middle, bottom | `setTableCellVerticalAlign` |
| `Styles` | dropdown | Toggles **Dashed Borders** / **Alternate Rows** | `toggleTableStyle` |
| `MergeCells` | split button | Merge selected cells; merge right/left/above/below; horizontal/vertical split | `mergeCells`, `splitCell` |
| `CellProperties` | button | Opens the Cell Properties dialog | `tableCellProperties` |
| `TableProperties` | button | Opens the Table Properties dialog | `setTableProperties` |
| `Remove` | button | Deletes the table | `deleteTable` |
| `"\|"` | separator | - | - |

Custom items are also accepted in this array; see the toolbar reference.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    // Full table toolbar.
    ViewBag.quickToolbarSettingsTable = new string[] {
        "Row", "Column", "|", "MergeCells", "CellBackgroundColor", "Align", "VerticalAlign", "|",
        "CellProperties", "TableProperties", "Styles", "|", "Remove"
    };
    ViewBag.toolbarSettingsItems = new string[] { "Table" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table })
    .QuickToolbarSettings(e => e.Table(ViewBag.quickToolbarSettingsTable))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Rows and columns

```javascript
// The cursor must be inside a table cell.
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().table().insertRowBefore().apply();
editor.commands().table().insertRowAfter().apply();
editor.commands().table().deleteRow().apply();
editor.commands().table().insertColumnLeft().apply();   // command name: insertColumnBefore
editor.commands().table().insertColumnRight().apply();  // command name: insertColumnAfter
editor.commands().table().deleteColumn().apply();
```

## Header row and header column

The **Header Row** switch (in the `Row` dropdown) and **Header Column** switch (in the `Column` dropdown) turn the first row / first column into header cells (`<th>`). The standalone `Header` and `ColumnHeader` items do the same as buttons.

```javascript
editor.commands().table().toggleHeaderRow().apply();
editor.commands().table().toggleHeaderColumn().apply();
```

## Merge and split cells

Add `"MergeCells"` to `QuickToolbarSettings.Table`. Its split button:

- **Merge Cells** - merges the selected (multi-cell) range.
- **Merge Right / Merge Left / Merge Above / Merge Below** - merges the current cell with its neighbor.
- **Horizontal Split / Vertical Split** - splits the current (merged) cell.

Options are disabled when the cells cannot be merged or split.

Merge and split run as the `mergeCells` (`{ direction?: 'top' | 'right' | 'bottom' | 'left' }`) and `splitCell` (`{ direction?: 'horizontal' | 'vertical' }`) commands, which you can observe or cancel in `BeforeCommandExecute`.

## Cell background color

`CellBackgroundColor` applies a background color to the selected cells.

```javascript
editor.commands().table().cellBackground('#E0F2FE').apply();
```

## Cell alignment

```javascript
editor.commands().table().horizontalAlign('center').apply(); // 'left' | 'center' | 'right' | 'justify'
editor.commands().table().verticalAlign('middle').apply();   // 'top' | 'middle' | 'bottom'
```

## Table styles

The `Styles` dropdown toggles two styles on the whole table:

- **Dashed Borders** (`toggleTableStyle` with `{ style: 'dashedBorders' }`)
- **Alternate Rows** (`toggleTableStyle` with `{ style: 'alternateRows' }`)

A style stays on the table when rows or columns are added. Table styles are applied from the quick toolbar `Styles` dropdown.

## Table properties and cell properties dialogs

**Table Properties** (`"TableProperties"` item): width, background color, cell padding, cell spacing, border width (0-10 px), border style and border color for the whole table. Applied as one undo step through the `setTableProperties` command. Dialog events report `args.source === 'TableProperties'`.

**Cell Properties** (`"CellProperties"` item): width and height (with units), cell padding, background color, horizontal and vertical alignment, border width, style and color for the selected cells. Fields showing "Mixed Values" are left as they are; only the fields you change are applied (`tableCellProperties` command, value `Record<string, string | null>`). Dialog events report `args.source === 'Table'`.

Both dialogs open from their quick toolbar items.

## Column resize

Users drag column borders to resize columns. Turn it off with `TableSettings.Resize(false)`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Table" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table })
    .TableSettings(e => e.Resize(false))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Resize events: the component events `ResizeStart`, `Resizing` and `ResizeStop` are raised for image and video resizing and for the editor resize grip (`EditorExtension.Resize`). Column drags on tables are not reported through them.

`Resize` is read when the table extension is bound (editor creation). Set it in the initial helper call.

## Delete a table

Click `Remove` in the table quick toolbar, or:

```javascript
editor.commands().table().remove().apply(); // command name: deleteTable
```

## commands().table() reference

`commands().table()` returns a `TableCommandBuilder`. Call one configuring method, then `apply()` (returns a `Promise` of the command result). The cursor or selection must be in a table for all but `insertTable`.

| Builder method | Arguments | Command name raised |
| --- | --- | --- |
| `insertTable(payload)` | `{ rows: number; columns: number; withHeaderRow?: boolean }` | `insertTable` |
| `insertRowBefore()` | - | `insertRowBefore` |
| `insertRowAfter()` | - | `insertRowAfter` |
| `deleteRow()` | - | `deleteRow` |
| `insertColumnLeft()` | - | `insertColumnBefore` |
| `insertColumnRight()` | - | `insertColumnAfter` |
| `deleteColumn()` | - | `deleteColumn` |
| `toggleHeaderRow()` | - | `toggleHeaderRow` |
| `toggleHeaderColumn()` | - | `toggleHeaderColumn` |
| `cellBackground(color)` | `string` | `tableCellBackground` |
| `horizontalAlign(value)` | `'left' \| 'center' \| 'right' \| 'justify'` | `setTableCellHorizontalAlign` |
| `verticalAlign(value)` | `'top' \| 'middle' \| 'bottom'` | `setTableCellVerticalAlign` |
| `remove()` | - | `deleteTable` |
| `apply()` | - | runs the configured command |

Merge, table styles, table properties and cell properties run from the quick toolbar items and dialogs.

## Command names in BeforeCommandExecute / CommandExecuted

Every table action goes through the command pipeline. `args.command` is one of: `insertTable`, `insertRowBefore`, `insertRowAfter`, `deleteRow`, `insertColumnBefore`, `insertColumnAfter`, `deleteColumn`, `toggleHeaderRow`, `toggleHeaderColumn`, `tableCellBackground`, `setTableCellVerticalAlign`, `setTableCellHorizontalAlign`, `deleteTable`, `toggleTableStyle`, `mergeCells`, `splitCell`, `tableCellProperties`, `setTableProperties`.

`args.source` is `'dialog'` for the grid popup / Insert Table dialog / properties dialogs, `'quickToolbar'` for the header switches, and `'api'` for `commands()` calls.

## Keyboard shortcut

| Action key | Default | Behavior |
| --- | --- | --- |
| `table` | `ctrl+shift+e` (Cmd+Shift+E on macOS) | Opens the Insert Table dialog |

Override: `.KeyBindings(new { table = "ctrl+alt+t" })`.

## Common use cases

### Limit table size

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Table" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        if (args.command === 'insertTable') {
            args.value = Object.assign({}, args.value, {
                rows: Math.min(args.value.rows, 20),
                columns: Math.min(args.value.columns, 8)
            });
        }
        if (args.command === 'insertColumnAfter' || args.command === 'insertColumnBefore') {
            // Example policy hook: cancel when your own check says the table is too wide.
            // args.cancel = true;
        }
    }
</script>
```

### Always insert tables with a header row

```javascript
function onBeforeCommandExecute(args) {
    if (args.command === 'insertTable') {
        args.value = Object.assign({}, args.value, { withHeaderRow: true });
    }
}
```

### Prevent users from deleting tables

```javascript
function onBeforeCommandExecute(args) {
    if (args.command === 'deleteTable' && args.isInteracted) {
        args.cancel = true;
    }
}
```

Also remove `"Remove"` from `QuickToolbarSettings.Table`. Selecting the content and pressing Delete removes the content directly and does not raise `deleteTable`.

### Minimal, read-friendly table toolbar

```csharp
ViewBag.quickToolbarSettingsTable = new string[] { "Row", "Column", "|", "Header", "ColumnHeader", "|", "Remove" };
```

```cshtml
.QuickToolbarSettings(e => e.Table(ViewBag.quickToolbarSettingsTable))
```

### Fixed-layout tables (no column dragging)

`.TableSettings(e => e.Resize(false))` and leave `"TableProperties"` / `"CellProperties"` out of the quick toolbar.

### Build a table from a button outside the editor, then format it

```javascript
async function createPricingTable() {
    var editor = document.getElementById('editor').ej2_instances[0];
    await editor.commands().table().insertTable({ rows: 4, columns: 3, withHeaderRow: true }).apply();
    await editor.commands().table().cellBackground('#F1F5F9').apply();
}
```

### Insert a table with predefined content

Insert HTML to create a table with filled cells:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().insertContent()
    .content('<table><tbody><tr><th>Plan</th><th>Price</th></tr><tr><td>Basic</td><td>$10</td></tr></tbody></table>')
    .apply();
```

Attributes outside the schema are dropped.

## Pitfalls and troubleshooting

- **Table button missing**: add `"Table"` to `ToolbarSettings.Items` and load `EditorExtension.Table` (or `EditorExtension.Standard`). `EditorExtension.Basic` alone has no tables.
- **Quick toolbar shows nothing**: check `QuickToolbarSettings.Enable` is not `false` and that `QuickToolbarSettings.Table` contains items.
- **Merge items missing**: `MergeCells`, `CellProperties`, `TableProperties`, `Header` and `ColumnHeader` are not in the default quick toolbar; add them.
- **Builder vs command names**: the builder methods `insertColumnLeft()` / `insertColumnRight()` map to the command names `insertColumnBefore` / `insertColumnAfter` seen in events.
- **`ResizeStart` for tables**: it fires for images, videos and the editor grip.
- **Names to use**: `"Table"` toolbar item, `EditorExtension.Table`, `BeforeCommandExecute` / `CommandExecuted` and `commands().table()`.
