# Status Bar in ASP.NET MVC Grid

Display real-time grid information (row counts, selected row count, selected cell aggregates, and custom panels) in a configurable Status Bar at the bottom of the Grid.

## Enable Status Bar

Set `enableStatusBar` to `true` and configure `statusBarSettings.items`:

```cshtml
@Html.EJS().Grid("Grid").DataSource((IEnumerable<object>)ViewBag.DataSource).Height("320px")
    .AllowFiltering().FilterSettings(f => f.Type(Syncfusion.EJ2.Grids.FilterType.Excel))
    .AllowSelection(true).SelectionSettings(s => s.Mode(Syncfusion.EJ2.Grids.SelectionMode.Row).Type(Syncfusion.EJ2.Grids.SelectionType.Multiple))
    .Created("created")
    .Columns(col => {
        col.Field("OrderID").HeaderText("Order ID").IsPrimaryKey(true).Width("120").Add();
        col.Field("CustomerID").HeaderText("Customer ID").Width("150").Add();
        col.Field("Freight").HeaderText("Freight").Format("C2").Width("120").Add();
    })
    .Render()

<script>
    let initialLoad = true;
    function created() {
        if (initialLoad) {
            initialLoad = false;
            var grid = document.getElementById("Grid").ej2_instances[0];
            grid.enableStatusBar = true;
            grid.statusBarSettings = {
                items: [
                    { key: "filteredTotalRows", type: "TotalAndFilteredRowCount", position: "Right" },
                    { key: "selectedCount", type: "SelectedRowCount", position: "Right" }
                ]
            };
            grid.dataBind();
        }
    }
</script>
```

## Built-in Panel Types

| Type | Description |
|------|-------------|
| `TotalRowCount` | Total number of rows in the grid |
| `FilteredRowCount` | Number of rows after filtering |
| `TotalAndFilteredRowCount` | Both total and filtered row counts |
| `SelectedRowCount` | Number of selected rows |
| `SelectedCellAggregates` | Aggregate values (`Sum`, `Avg`, `Min`, `Max`, `Count`) for selected cells |

Each item supports `key` (for runtime access via `grid.getStatusPanel(key)`), `type`, `position` (`Left`, `Center`, `Right`), and `statusPanelParams`.

## Selected Cell Aggregates Panel

Enable `SelectionMode.Cell` + `SelectionType.Multiple` and pass `aggregateFunctions` in `statusPanelParams`:

```javascript
grid.statusBarSettings = {
    items: [
        {
            key: "selectedAgg",
            type: "SelectedCellAggregates",
            position: "Center",
            statusPanelParams: { aggregateFunctions: ["Avg", "Min", "Max"] }
        },
        { key: "totalRows", type: "TotalRowCount", position: "Right" }
    ]
};
```
