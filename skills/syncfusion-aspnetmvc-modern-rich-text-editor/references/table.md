# Table in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Supported Actions](#supported-actions)
- [Table Insertion](#table-insertion)
- [Row Operations](#row-operations)
- [Column Operations](#column-operations)
- [Header Management](#header-management)
- [Cell Formatting](#cell-formatting)
- [Table Deletion](#table-deletion)
- [Properties](#properties)
- [Quick Toolbar Items](#quick-toolbar-items)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [API Reference](#api-reference)

The Modern Rich Text Editor provides table functionality that lets users create, edit and format tables in the editor content. Tables can be inserted in several ways, and rows, columns, headers, cell formatting and alignment are configurable. This reference describes the table actions and configurable properties.

Load `EditorExtension.Table` (part of `EditorExtension.Standard`) and add the `Table` toolbar item.

## Supported Actions

### Table Insertion

#### Insert Table (Toolbar & Slash Command)

Insert a new table into the editor content.

**Access Methods:**
- Toolbar button: **Table**
- Slash command: **/table**
- Keyboard shortcut: **Ctrl+Shift+E**

**Interactive Table Popup Grid:**
- Displays a **3×10 grid** for quick table selection
- Hover over cells to preview table dimensions (for example, "3 x 2")
- Click to insert a table with the selected rows and columns
- Includes an "Insert Table" button that opens the detailed dialog

**Insert Table Dialog:**
- Lets users specify rows and columns
- Row range: 1–100
- Column range: 1–50
- Optional header row configuration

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

To insert a table from code:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
```

### Row Operations

#### Insert Row Before

Insert a new row above the current row. Access via Quick Toolbar → **Row** dropdown menu.

#### Insert Row After

Insert a new row below the current row. Access via Quick Toolbar → **Row** dropdown menu.

#### Delete Row

Remove the current row. Access via Quick Toolbar → **Row** dropdown menu.

```javascript
editor.commands().table().insertRowBefore().apply();
editor.commands().table().insertRowAfter().apply();
editor.commands().table().deleteRow().apply();
```

### Column Operations

#### Insert Column Before

Insert a new column to the left of the current column. Access via Quick Toolbar → **Column** dropdown menu.

#### Insert Column After

Insert a new column to the right of the current column. Access via Quick Toolbar → **Column** dropdown menu.

#### Delete Column

Remove the current column. Access via Quick Toolbar → **Column** dropdown menu.

```javascript
editor.commands().table().insertColumnLeft().apply();
editor.commands().table().insertColumnRight().apply();
editor.commands().table().deleteColumn().apply();
```

### Header Management

#### Toggle Header Row

Turn the table header row on or off. The header row applies distinct formatting to the first row.

Access via the **Header Row** switch in the Quick Toolbar `Row` dropdown, or the `Header` item.

#### Toggle Header Column

Turn the first column into header cells on or off.

Access via the **Header Column** switch in the Quick Toolbar `Column` dropdown, or the `ColumnHeader` item.

```javascript
editor.commands().table().toggleHeaderRow().apply();
editor.commands().table().toggleHeaderColumn().apply();
```

### Cell Formatting

#### Cell Background Color

Set the background color of the selected table cells. Access via Quick Toolbar → **CellBackgroundColor** (color picker).

```javascript
editor.commands().table().cellBackground('#E0F2FE').apply();
```

#### Horizontal Alignment

Set the text alignment within cells: **Left**, **Center**, **Right** or **Justify**. Access via Quick Toolbar → **Align** dropdown menu.

#### Vertical Alignment

Set the vertical alignment of cell content: **Top**, **Middle** or **Bottom**. Access via Quick Toolbar → **VerticalAlign** dropdown menu.

```javascript
editor.commands().table().horizontalAlign('center').apply();
editor.commands().table().verticalAlign('middle').apply();
```

#### Merge and Split Cells

The `MergeCells` item merges the selected cells. Its dropdown also merges the current cell with the cell above, to the right, below or to the left, and splits a merged cell horizontally or vertically. An option is disabled when the cells can't be merged or split.

#### Table Styles

The `Styles` dropdown applies a style to the whole table: **Dashed Borders** draws dashed cell borders, and **Alternate Rows** shades every other row. A style stays on the table when rows or columns are added.

#### Table Properties and Cell Properties

The `TableProperties` item opens a dialog for the whole table: width, background color, cell padding, cell spacing, and border width, style and color. The `CellProperties` item opens a dialog for the selected cells; only the fields you change are applied.

### Table Deletion

#### Delete Table

Remove the entire table. Access via Quick Toolbar → **Remove** button, or:

```javascript
editor.commands().table().remove().apply();
```

## Properties

### TableSettings

Use `TableSettings` to configure table behavior in the Modern Rich Text Editor.

**Available Properties**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Resize` | `bool` | `true` | Turns the table column resize drag handles on or off. |

**MVC Configuration Example:**

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table })
    .TableSettings(e => e.Resize(false))
    .Render()
```

## Quick Toolbar Items

The table quick toolbar appears when the cursor is in a table, giving quick access to common table operations. Configure which items appear with `QuickToolbarSettings.Table`.

**Available Table Items:**
- `Row` — Dropdown menu (Insert Row Before, Insert Row After, Delete Row, Header Row switch)
- `Column` — Dropdown menu (Insert Column Before, Insert Column After, Delete Column, Header Column switch)
- `Header` — Toggle header row button
- `ColumnHeader` — Toggle header column button
- `CellBackgroundColor` — Color picker for cell background
- `Align` — Dropdown for horizontal alignment (Left, Center, Right, Justify)
- `VerticalAlign` — Dropdown for vertical alignment (Top, Middle, Bottom)
- `Styles` — Dropdown for Dashed Borders and Alternate Rows
- `MergeCells` — Merge and split cells
- `CellProperties` — Opens the Cell Properties dialog
- `TableProperties` — Opens the Table Properties dialog
- `Remove` — Delete table button

**Default Configuration:**

```csharp
new string[] { "Row", "Column", "|", "CellBackgroundColor", "Align", "VerticalAlign", "Styles", "|", "Remove" }
```

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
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

See [toolbar.md](toolbar.md) for custom quick-toolbar items.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Ctrl+Shift+E** | Open Insert Table popup/dialog |
| **Arrow Keys** | Navigate within the table grid selector (when popup is open) |
| **Enter** | Insert table with selected dimensions (when popup is open) |
| **Escape** | Close table popup or dialog |

Change the shortcut with `.KeyBindings(new { table = "ctrl+alt+t" })`.

## API Reference

### TableSettings

Configures the table insertion behavior of the Rich Text Editor.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Resize` | `bool` | `true` | Shows table resize drag handles when new tables are inserted into the editor. |

### TableQuickToolbarItem

- `Row`
- `Column`
- `Header`
- `ColumnHeader`
- `CellBackgroundColor`
- `VerticalAlign`
- `Align`
- `Styles`
- `MergeCells`
- `CellProperties`
- `TableProperties`
- `Remove`
- `|` (separator)
- Custom toolbar item
