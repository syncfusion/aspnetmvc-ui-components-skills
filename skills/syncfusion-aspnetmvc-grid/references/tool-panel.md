# Tool Panel in ASP.NET MVC Grid

The Tool Panel is a collapsible sidebar on the `Left` or `Right` edge of the Grid that brings column management, filtering, record editing, and custom content into one workspace.

## Enable Tool Panel

Set `.EnableToolPanel(true)` and configure `.ToolPanelSettings(...)`:

```cshtml
@Html.EJS().Grid("grid").DataSource((IEnumerable<object>)ViewBag.DataSource).Height("320px")
    .EnableToolPanel(true).AllowFiltering().AllowGrouping().AllowReordering()
    .Columns(col => {
        col.Field("OrderID").HeaderText("Order ID").Width("140").Add();
        col.Field("CustomerID").HeaderText("Customer ID").Width("140").Add();
        col.Field("ShipCity").HeaderText("Ship City").Width("140").Add();
        col.Field("Freight").HeaderText("Freight").Format("C2").Width("140").Add();
    })
    .ToolPanelSettings(tp => tp.Position("Right").Width("300").ToolPanels(panels => {
        panels.Type("Columns").Add();
        panels.Type("Filters").Add();
    }))
    .ColumnChooserSettings(cc => cc.AllowReordering(true))
    .Render()
```

## ToolPanelSettings Properties

| Property | Description |
|----------|-------------|
| `ToolPanels` | Panels shown in the sidebar (`Columns`, `Filters`, `Edit`, `Custom`) |
| `Position` | Sidebar position: `Left` or `Right` |
| `Type` | `Push` (resizes Grid) or `Over` (overlays Grid) |
| `Width` | Width of the sidebar in pixels |

## Built-in Panels

- **`Columns`**: Show/hide columns, reorder columns (`AllowReordering(true)`), and drag-and-drop columns into **Row Groups** or **Values** (aggregates).
- **`Filters`**: Manage filters for all filterable columns in one panel.
- **`Edit`**: Bulk or single-row editing of selected records (requires `EditSettings` and `SelectionSettings`).
- **`Custom`**: Render custom UI using `template`, with optional `id` and `headerText`.
