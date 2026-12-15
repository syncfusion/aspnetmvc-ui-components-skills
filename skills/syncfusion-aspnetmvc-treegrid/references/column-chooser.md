# Column Chooser in Tree Grid

## Table of Contents
- [When to Use This](#when-to-use-this)
- [Enable the Column Chooser](#enable-the-column-chooser)
- [Customize the Column Chooser](#customize-the-column-chooser)

## When to Use This
Use the column chooser when users need to show or hide columns at run time. It opens from a toolbar button.

## Enable the Column Chooser
Set `ShowColumnChooser` to `true`, and add `ColumnChooser` to the toolbar.

```csharp
@(Html.EJS().TreeGrid("TreeGrid")
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .ShowColumnChooser(true)
    .Toolbar(new List<string> { "ColumnChooser" })
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(90).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(180).Add();
        col.Field("Duration").HeaderText("Duration").Width(80).Add();
    })
    .ChildMapping("Children").TreeColumnIndex(1)
    .Render())
```

## Customize the Column Chooser
Use `ColumnChooserSettings` to change the dialog. The doc lists these properties:

| Property | Purpose |
|----------|---------|
| `HeaderTemplate` | Replaces the header (title and icon) |
| `Template` | Replaces the content. Holds the list of columns |
| `FooterTemplate` | Replaces the footer buttons (for example Apply and Close) |
| `RenderCustomColumnChooser` | Replaces the whole default UI with a custom layout |

The doc example renders a Syncfusion TreeView with checkboxes inside `Template`. It calls `RenderCustomColumnChooser` to create the TreeView. The NodeClicked and KeyPress events update column visibility. The Apply button then applies the selected columns. Install the TreeView package before you use that example.
</content>
