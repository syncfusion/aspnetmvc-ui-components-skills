# Column Menu in Tree Grid

## Table of Contents
- [When to Use This](#when-to-use-this)
- [Enable the Column Menu](#enable-the-column-menu)
- [Default Menu Items](#default-menu-items)
- [Hide the Menu for One Column](#hide-the-menu-for-one-column)
- [Custom Menu Items](#custom-menu-items)
- [Customize Items for a Column](#customize-items-for-a-column)

## When to Use This
Use the column menu when users need sorting, auto-fit, or filtering from each column header. The menu opens from the icon on the column header.

## Enable the Column Menu
Set `ShowColumnMenu` to `true` on the Tree Grid. The menu is then shown for every column.

```csharp
@(Html.EJS().TreeGrid("ColumnMenu")
    .AllowFiltering().AllowSorting().AllowResizing()
    .ShowColumnMenu()
    .FilterSettings(f => f.Type(Syncfusion.EJ2.TreeGrid.FilterType.Menu))
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(90).TextAlign(TextAlign.Right).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(180).Add();
        col.Field("Duration").HeaderText("Duration").Width(80).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1).Height(315)
    .Render())
```

## Default Menu Items

| Item | Action |
|------|--------|
| `SortAscending` | Sorts the column in ascending order |
| `SortDescending` | Sorts the column in descending order |
| `AutoFit` | Auto-fits the column width |
| `AutoFitAll` | Auto-fits all columns |
| `Filter` | Shows the filter option set by `FilterSettings.Type` |

## Hide the Menu for One Column
Set `ShowColumnMenu` to `false` on the column definition. The menu stays enabled for the other columns.

```csharp
col.Field("StartDate").HeaderText("Start Date").ShowColumnMenu(false).Format("yMd").Width(90).Add();
```

## Custom Menu Items
Add items with `ColumnMenuItems`. Each item is a menu model with `text` and `id`. Handle clicks in the `ColumnMenuClick` event.

```csharp
@{
    List<object> columnMenuItems = new List<object>
    {
        new { text = "Clear Sorting", id = "clearsorting" }
    };
}

@(Html.EJS().TreeGrid("ColumnMenu")
    .AllowSorting().ShowColumnMenu()
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(90).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(180).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1)
    .ColumnMenuItems(columnMenuItems)
    .ColumnMenuClick("columnMenuClick")
    .Render())

<script>
    function columnMenuClick(args) {
        if (args.item.id === 'clearsorting') {
            this.clearSorting();
        }
    }
</script>
```

## Customize Items for a Column
The `ColumnMenuOpen` event runs before the menu is shown. Use `args.items` and `args.column` to change the menu for one column. Set `item.hide` to hide an item.

```html
<script>
    function columnMenuOpen(args) {
        for (let item of args.items) {
            if (item.text === 'Filter' && args.column.field === 'TaskId') {
                item.hide = true;
            } else {
                item.hide = false;
            }
        }
    }
</script>
```
</content>
