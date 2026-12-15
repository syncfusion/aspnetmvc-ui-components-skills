# Row Drag and Drop in Tree Grid

## Table of Contents
- [When to Use This](#when-to-use-this)
- [Enable Row Drag and Drop](#enable-row-drag-and-drop)
- [Drop Positions](#drop-positions)
- [Drag Between Grids (targetID)](#drag-between-grids-targetid)
- [Drag and Drop Between Multiple Tree Grids](#drag-and-drop-between-multiple-tree-grids)
- [Events](#events)
- [Prevent Default Drop / Reorder Rows](#prevent-default-drop--reorder-rows)
- [Limitations & Notes](#limitations--notes)
- [References](#references)

## When to Use This

Use row drag-and-drop when you need to:
- Reorder rows interactively within the same Tree Grid
- Move rows between two Tree Grids or into another target control
- Provide visual reorganization of hierarchical data via drag handles

## Enable Row Drag and Drop

Set `AllowRowDragAndDrop(true)` and enable selection. For multiple selection, set selection `Type` to `Multiple`. Primary key column is required for reliable operations.

```cshtml
@(Html.EJS().TreeGrid("TreeGrid")
    .AllowRowDragAndDrop(true)
    .Height(275)
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .SelectionSettings(selection => selection.Type(Syncfusion.EJ2.TreeGrid.SelectionType.Multiple))
    .Columns(col => { /* columns */ })
    .ChildMapping("Children").TreeColumnIndex(1).Render())
```

## Drop Positions

Dropping a row onto a target row has three outcomes:
- **Above** the target row.
- **Below** the target row.
- **Child** of the target row. This is the default when the row is dropped on the middle of the target.

## Drag Between Grids (targetID)

To drag rows from one Tree Grid to another, enable `AllowRowDragAndDrop` on both grids and link them with `RowDropSettings`:
- The source grid sets `TargetID` to the destination grid's ID.
- The destination grid sets `TargetID` to the source grid's selector, with a `#` prefix.

```cshtml
@(Html.EJS().TreeGrid("TreeGrid")
    .AllowRowDragAndDrop(true)
    .RowDropSettings(new Syncfusion.EJ2.TreeGrid.TreeGridRowDropSettings() { TargetID = "DestTree" })
    .Height(275)
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .SelectionSettings(selection => selection.Type(Syncfusion.EJ2.TreeGrid.SelectionType.Multiple))
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(110).IsPrimaryKey(true).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(210).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1).Render())

@(Html.EJS().TreeGrid("DestTree")
    .AllowRowDragAndDrop(true)
    .RowDropSettings(drop => drop.TargetID("#TreeGrid"))
    .Height(275)
    .SelectionSettings(selection => selection.Type(Syncfusion.EJ2.TreeGrid.SelectionType.Multiple))
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(110).IsPrimaryKey(true).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(210).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1).Render())
```

## Drag and Drop Between Multiple Tree Grids

The `TargetID` property of `RowDropSettings` accepts one Tree Grid ID (`string`) or an array of IDs (`string[]`). Rows dragged from a source Tree Grid can be dropped only into the grids whose IDs are listed in `TargetID`.

Set `AllowRowDragAndDrop` to `true` on each grid. Then list the other grids in each grid's `TargetID`.

```csharp
@(Html.EJS().TreeGrid("TreeGrid")
    .AllowRowDragAndDrop(true)
    .RowDropSettings(new Syncfusion.EJ2.TreeGrid.TreeGridRowDropSettings() { TargetID = new string[] { "secondTree", "thirdTree" } })
    .Height(275)
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .SelectionSettings(selection => selection.Type(Syncfusion.EJ2.TreeGrid.SelectionType.Multiple))
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(110).IsPrimaryKey(true).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(210).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1).Render())

@(Html.EJS().TreeGrid("secondTree")
    .AllowRowDragAndDrop(true)
    .RowDropSettings(new Syncfusion.EJ2.TreeGrid.TreeGridRowDropSettings() { TargetID = new string[] { "TreeGrid", "thirdTree" } })
    .Height(275)
    .DataSource((IEnumerable<object>)ViewBag.datasource2)
    .SelectionSettings(selection => selection.Type(Syncfusion.EJ2.TreeGrid.SelectionType.Multiple))
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(110).IsPrimaryKey(true).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(210).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1).Render())

@(Html.EJS().TreeGrid("thirdTree")
    .AllowRowDragAndDrop(true)
    .RowDropSettings(new Syncfusion.EJ2.TreeGrid.TreeGridRowDropSettings() { TargetID = new string[] { "TreeGrid", "secondTree" } })
    .Height(275)
    .DataSource((IEnumerable<object>)ViewBag.datasource3)
    .SelectionSettings(selection => selection.Type(Syncfusion.EJ2.TreeGrid.SelectionType.Multiple))
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(110).IsPrimaryKey(true).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(210).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1).Render())
```

Each grid acts as a source and a destination:
- `TreeGrid` drops rows into `secondTree` and `thirdTree`.
- `secondTree` drops rows into `TreeGrid` and `thirdTree`.
- `thirdTree` drops rows into `TreeGrid` and `secondTree`.

Requirements:
- Enable selection on every grid.
- For several rows, set the selection type to `Multiple`.
- Set `IsPrimaryKey(true)` on a column.

Rows follow the same rules as drag and drop within one grid. See [Drop Positions](#drop-positions) for above, below and child.

- **Single row:** drag one row and drop it into any grid listed in its `TargetID`.
- **Multiple rows:** select several rows. Dragging any selected row moves all of them.
- **Parent row:** drag a parent row alone. The parent moves without its children.
- **Parent with child records:** drag a parent together with its child rows. The parent and its children move as one group.
- **Child row:** drag one child row. It moves without its siblings or parent.

> The parent-row rules above come from the doc text supplied for this update. The live doc page reviewed in this update has only the two-grid example, so confirm these rules against the current doc.

## Events

Events fire in this order during a drag:
- `RowDragStartHelper`: fires when the user clicks the drag icon or the row. Use it to change the drag element.
- `RowDragStart`: fires when the drag starts.
- `RowDrag`: fires while the row moves.
- `RowDrop`: fires when the row is dropped. Read `args.dropPosition`, `args.fromIndex` and `args.dropIndex`.

## Prevent Default Drop / Reorder Rows

You can cancel the default drop behavior in the `rowDrop` handler by setting `args.cancel = true` and then call `reorderRows` to change drop position programmatically.

```js
function rowDrop(args) {
    if (args.dropPosition == 'middleSegment') {
        var treeGridObj = document.getElementById('TreeGrid').ej2_instances[0];
        args.cancel = true;
        treeGridObj.reorderRows([args.fromIndex], args.dropIndex, 'above');
    }
}
```

## Limitations & Notes

- Selection must be enabled and primary key column set.
- Works with multiple selected rows if selection type is `Multiple`.
- Use event handlers to validate or transform drop behavior.
