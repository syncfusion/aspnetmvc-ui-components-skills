# Checkboxes in ASP.NET Core MVC TreeGrid Columns

## Table of Contents
- [When to Use](#when-to-use)
- [Enable ShowCheckbox](#enable-showcheckbox)
- [Related APIs](#related-apis)
- [Checkbox Methods](#checkbox-methods)
- [Verification Status](#verification-status)

## When to Use

Use `ShowCheckbox` when a TreeGrid column should display a checkbox for each row. This is different from the grid row selection described in [selection.md](selection.md).

## Enable ShowCheckbox

`ShowCheckbox` is a Boolean property on `TreeGridColumn`. Its default is `false`. Set it to `true` on the column that should show the checkboxes.

```cshtml
@Html.EJS().TreeGrid("TreeGrid")
    .DataSource((IEnumerable<object>)ViewBag.datasource)
    .ChildMapping("Children")
    .TreeColumnIndex(1)
    .Columns(col =>
    {
        col.Field("TaskId").HeaderText("Task ID").Width(80).IsPrimaryKey(true).Add();
        col.Field("TaskName").HeaderText("Task Name").Width(160).ShowCheckbox(true).Add();
        col.Field("Duration").HeaderText("Duration").Width(100).Add();
    })
    .Height(400)
    .Render()
```

The checkbox appears in the `TaskName` column. Other columns are not affected.

## Related APIs

These APIs are used with checkboxes. The syntax follows the Razor examples above. Each row is listed in the ASP.NET MVC TreeGrid API reference.

| API | Level | Razor syntax | Default | Purpose |
|-----|-------|--------------|---------|---------|
| `ShowCheckbox` | column | `col.Field("TaskName").ShowCheckbox(true).Add();` | `false` | Shows checkboxes in the column |
| `HierarchyCheckboxMode` | TreeGrid | `.HierarchyCheckboxMode(Syncfusion.EJ2.TreeGrid.HierarchyCheckboxMode.Hierarchy)` | `Self` | Sets how a checkbox change spreads to child rows. Values: `Self`, `Hierarchy`, `FilteredHierarchy` |
| `AutoCheckHierarchy` | TreeGrid | `.AutoCheckHierarchy(true)` | `false` | Enables hierarchy checkbox selection |
| `CheckboxChange` | TreeGrid | `.CheckboxChange("checkboxChange")` | `null` | Names the handler that runs when a checkbox state changes |
| `IsPrimaryKey` | column | `col.Field("TaskId").IsPrimaryKey(true).Add();` | `false` | Marks the unique key column for each row |

Mode values, from the API reference:
- `Self`: only the targeted row is selected. Children and parent are not affected.
- `Hierarchy`: selecting a row cascades to all descendants and updates the parent state.
- `FilteredHierarchy`: like `Hierarchy`, but the cascade applies only to records that match the current filter or search.

## Checkbox Methods

Call these methods on the TreeGrid instance, the same way as the methods in [methods.md](methods.md):

```html
<script>
    var treeGridInstance = document.getElementById('TreeGrid').ej2_instances[0];

    // Returns the records whose checkbox is checked.
    var checkedRecords = treeGridInstance.getCheckedRecords();
    console.log(checkedRecords.length);

    // Checks or unchecks the rows at the given row indexes.
    treeGridInstance.selectCheckboxes([0, 1]);
</script>
```

- `getCheckedRecords()` takes no arguments and returns the checked records.
- `selectCheckboxes(indexes)` takes an array of row indexes.

## Verification Status

- **Confirmed:** `ShowCheckbox` is a `bool` on `Syncfusion.EJ2.TreeGrid.TreeGridColumn`, default `false`. The API reference says it "displays checkboxes in the column when enabled." Source: https://help.syncfusion.com/cr/aspnetmvc-js2/Syncfusion.EJ2.TreeGrid.TreeGridColumn.html
- **Not verified in this skill:** the Razor example was written from the API reference and was not run in a project.
- **Not confirmed for MVC:** `getCheckedRecords()` and `selectCheckboxes(indexes)`. These names come from the React TreeGrid reference. The MVC TreeGrid class page has no methods section, and the API page for methods returned 404 in this update.
