# Column Spanning in Tree Grid

## Table of Contents
- [When to Use This](#when-to-use-this)
- [Enable Column Spanning](#enable-column-spanning)
- [Turn Off Spanning for One Column](#turn-off-spanning-for-one-column)
- [Limitations](#limitations)

## When to Use This
Use column spanning when neighbouring cells in a row hold the same value. Tree Grid merges those cells into one wide cell. This makes repeated values easier to read.

Column spanning works across columns in the same row. Row spanning is a different feature. See [row.md](row.md).

## Enable Column Spanning
Set `EnableColumnSpan` to `true` on the Tree Grid. Group the columns with stacked headers, as in this example.

```csharp
@Html.EJS().TreeGrid("RowSpanning")
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .EnableColumnSpan(true)
    .EnableHover(false)
    .AllowSelection(false)
    .GridLines(GridLine.Both)
    .AllowPaging()
    .Columns(col =>
    {
        col.Field("ActivityName").HeaderText("Phase Name").Width(250).Freeze(FreezeDirection.Left).Add();
        col.HeaderText("Work Status").TextAlign(TextAlign.Center).Columns(
            new List<Syncfusion.EJ2.TreeGrid.TreeGridColumn>()
            {
                new Syncfusion.EJ2.TreeGrid.TreeGridColumn { Field = "Status", Width = "140", HeaderText = "Status" },
            }).Add();
        col.HeaderText("Cost Summary").TextAlign(TextAlign.Center).Columns(
            new List<Syncfusion.EJ2.TreeGrid.TreeGridColumn>()
            {
                new Syncfusion.EJ2.TreeGrid.TreeGridColumn { Field = "TotalBudget", Width = "140", HeaderText = "Planned Budget", Format = "C2" },
                new Syncfusion.EJ2.TreeGrid.TreeGridColumn { Field = "PaidToDate", Width = "140", HeaderText = "Actual Spend", Format = "C2" },
            }).Add();
    })
    .Height(400)
    .ChildMapping("Children")
    .TreeColumnIndex(0)
    .Render()
```

## Turn Off Spanning for One Column
Set `EnableColumnSpan` to `false` on a column. Spanning stays on for the other columns. The doc example turns it off for the budget and spend columns.

```csharp
new Syncfusion.EJ2.TreeGrid.TreeGridColumn { Field = "TotalBudget", HeaderText = "Planned Budget", Format = "C2", EnableColumnSpan = false }
```

## Limitations
The doc has a Limitations section for column spanning. It was not read in full, so check it before you rely on spanning with other features.
</content>
