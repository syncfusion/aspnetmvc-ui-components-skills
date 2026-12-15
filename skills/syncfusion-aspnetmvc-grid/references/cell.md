# Cell in ASP.NET MVC Grid

Customize the appearance and behavior of individual grid cells.

## When to Use This

Use this reference when you need to:
- Render HTML or custom content in cells
- Apply conditional cell styling based on data values
- Wrap long text in cells
- Handle cell overflow with tooltips
- Add custom CSS classes to specific columns

## Table of Contents
- [AutoWrap Cell Content](#autowrap-cell-content)
- [Clip Mode](#clip-mode)
- [Customize Cell Styles](#customize-cell-styles)
- [Custom Tooltip for Cells](#custom-tooltip-for-cells)
- [Key Cell Properties on Columns](#key-cell-properties-on-columns)
- [Events](#events)


## AutoWrap Cell Content

Wrap long cell text to the next line when it exceeds column width:

```cshtml
@Html.EJS().Grid("Grid").DataSource((IEnumerable<object>)ViewBag.DataSource)
    .AllowTextWrap(true)
    .TextWrapSettings(tw => tw.WrapMode(Syncfusion.EJ2.Grids.WrapMode.Content))
    .Columns(col => {
        col.Field("CustomerID").HeaderText("Customer").Width("120").Add();
        col.Field("ShipAddress").HeaderText("Address").Width("150").Add();
    })
    .Render()
```

| WrapMode | Description |
|----------|-------------|
| `Both` (default) | Wraps both header and content cells |
| `Header` | Wraps only header cells |
| `Content` | Wraps only content cells |

## Clip Mode

Control how overflowing cell content is displayed:

```cshtml
col.Field("Invention").HeaderText("Invention").Width("150")
    .ClipMode(Syncfusion.EJ2.Grids.ClipMode.EllipsisWithTooltip).Add();
```

| ClipMode | Description |
|----------|-------------|
| `Clip` | Truncates overflowing content |
| `Ellipsis` (default) | Shows `...` when content overflows |
| `EllipsisWithTooltip` | Shows `...` and a tooltip with full content on hover |

## Customize Cell Styles

### Using QueryCellInfo Event

Apply conditional styles to cells based on data values:

```cshtml
@Html.EJS().Grid("Grid").QueryCellInfo("queryCellInfo").Columns(col => {
    col.Field("Freight").HeaderText("Freight").Format("C2").Width("120").Add();
}).Render()

<script>
function queryCellInfo(args) {
    if (args.column.field === 'Freight') {
        if (args.data['Freight'] < 30) {
            args.cell.classList.add('below-30');
        } else if (args.data['Freight'] < 80) {
            args.cell.classList.add('below-80');
        } else {
            args.cell.classList.add('above-80');
        }
    }
}
</script>

<style>
.below-30 { background-color: #e6f4ea; }
.below-80 { background-color: #fff3cd; }
.above-80 { background-color: #fde8e8; }
</style>
```

### Using CSS Classes

Apply styles globally using built-in CSS selectors:

```css
/* Style all row cells */
.e-grid td.e-rowcell {
    font-family: 'Segoe UI';
}

/* Style selected cell background */
.e-grid td.e-cellselectionbackground {
    background: #9ac5ee;
    font-style: italic;
}
```

### Using CustomAttributes Property

Apply a CSS class to all cells in a specific column:

```cshtml
col.Field("ShipCity").HeaderText("Ship City").Width("120")
    .CustomAttributes(new { @class = "custom-css" }).Add();
```

```css
.custom-css {
    background: #d7f0f4;
    font-style: italic;
    color: navy;
}
```

### Using Methods

Customize cells programmatically using grid methods:

```javascript
function dataBound() {
    var grid = document.getElementById("Grid").ej2_instances[0];

    // Customize a header cell
    var header = grid.getHeaderContent().querySelector('[e-mappinguid]');
    // Apply style to specific cell at row 1, column 2
    var cell = grid.getCellFromIndex(1, 2);
    if (cell) {
        cell.style.background = '#fffde7';
    }
}
```

## Custom Tooltip for Cells

Wrap the grid in a Syncfusion Tooltip and target `.e-rowcell`:

```cshtml
@Html.EJS().Tooltip("Tooltip").Target(".e-rowcell").ContentTemplate(@<div>
    @Html.EJS().Grid("Grid").DataSource((IEnumerable<object>)ViewBag.DataSource)
        .Columns(col => {
            col.Field("OrderID").HeaderText("Order ID").Width("100").Add();
            col.Field("CustomerID").HeaderText("Customer").Width("150").Add();
        })
        .Render();
</div>).BeforeRender("beforeRender").Render()
```

```javascript
function beforeRender(args) {
    var tooltip = document.getElementById("Tooltip").ej2_instances[0]
    if (args.target.classList.contains('e-rowcell')) {
        // event triggered before render the tooltip on target element.
        tooltip.content = 'The value is "' + args.target.innerText + '" ';
    }
}
```

## Key Cell Properties on Columns

| Property | Description |
|----------|-------------|
| `CustomAttributes(object)` | Apply CSS class or inline styles |
| `ClipMode(ClipMode)` | Control text overflow behavior |
| `DisableHtmlEncode(bool)` | Render HTML tags in header/cell content when `false` (use with `EnableHtmlSanitizer(true)`) |
| `AllowTextWrap(bool)` | Enable text wrapping (grid-level) |
| `WrapMode` | `Both` / `Header` / `Content` |
| `AllowTextSelection(bool)` | Enable/disable browser text selection in cells (grid-level; default `true`) |
| `GridLines` | `Default`, `Both`, `Horizontal`, `Vertical`, `None` (grid-level) |

## Events

| Event | Trigger |
|-------|---------|
| `QueryCellInfo` | Fired for each content cell when rendered |
| `HeaderCellInfo` | Fired for each header cell when rendered |
| `DataBound` | Fired after grid data is bound |

## Formula Cells

Enable spreadsheet-like calculations on a column by setting `AllowFormula(true)` and providing `=`-prefixed formula strings in the data source (e.g., `=REF(COLUMN("Price"),ROW(1))*REF(COLUMN("Quantity"),ROW(1))`, `=SUM(B2:B10)`, `=AVERAGE(C2:C10)`):

```cshtml
@Html.EJS().Grid("Grid").DataSource((IEnumerable<object>)ViewBag.DataSource).EnableAutoFill(true)
    .SelectionSettings(selection => selection.Mode(Syncfusion.EJ2.Grids.SelectionMode.Cell).CellSelectionMode(Syncfusion.EJ2.Grids.CellSelectionMode.Box).Type(Syncfusion.EJ2.Grids.SelectionType.Multiple))
    .EditSettings(edit => edit.AllowEditing(true).Mode(Syncfusion.EJ2.Grids.EditMode.Cell))
    .Columns(col =>
    {
        col.Field("Id").HeaderText("ID").IsPrimaryKey(true).Width("100").Add();
        col.Field("Price").HeaderText("Price").EditType("numericedit").Format("C2").Width("140").Add();
        col.Field("Quantity").HeaderText("Quantity").Width("120").Add();
        col.Field("GrossAmount").HeaderText("Gross Amount").AllowFormula(true).Format("C2").Width("150").Add();
    }).Render()
```

`formulaSettings` options:
- `allowBuiltInFunctions`: `true` (default) to enable `SUM`, `PRODUCT`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `IF`, `CONCAT`, `LEN`, etc.
- `calculationMode`: `Automatic` (recalculates on dependent change) or `Manual` (call `refreshFormulas()` after updates).
- `customFunctions`: Register custom formula functions.

## Highlight Changes (Flash Cells)

Flash cells briefly when their values change via `setCellValue`, `setRowData`, or edit saves by setting `EnableHighlightOnDataChange(true)` (requires a primary key column):

```cshtml
@Html.EJS().Grid("Grid").DataSource((IEnumerable<object>)ViewBag.DataSource)
    .EnableHighlightOnDataChange(true)
    .HighlightSettings(h => { h.Color("#ffb347").FlashDuration(500).FadeDuration(1000); })
    .Columns(col =>
    {
        col.Field("Symbol").HeaderText("Symbol").IsPrimaryKey(true).Width("110").Add();
        col.Field("Price").HeaderText("Price").Format("C2").Width("120").Add();
    }).Render()
```

- Set `AllowHighlightOnDataChange` / `EnableHighlightOnDataChange(false)` on a column to skip flashing for that column.
- Flash cells programmatically without a data change: `grid.flashCells({ rowNodes: [0, 2], columns: ['Price'] })` (omit options to flash all rows/columns).
- Customize via CSS variables `--e-grid-change-highlight-color`, `--e-grid-highlight-flash-duration`, `--e-grid-highlight-fade-duration`, and classes `.e-grid-cell-changed` / `.e-grid-row-changed`.
