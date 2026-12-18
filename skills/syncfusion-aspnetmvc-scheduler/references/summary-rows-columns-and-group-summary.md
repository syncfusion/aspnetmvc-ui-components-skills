# Summary Row, Summary Column, and Group Summary

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Enabling the Summary Elements](#enabling-the-summary-elements)
4. [Summary Row](#summary-row)
5. [Summary Column](#summary-column)
6. [Group Summary](#group-summary)
7. [Filling the Cells with Templates](#filling-the-cells-with-templates)
8. [Templates That Show Several Metrics](#templates-that-show-several-metrics)
9. [Click Handling and Methods](#click-handling-and-methods)
10. [Minimal Working Sample](#minimal-working-sample)
11. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
12. [Best Practices](#best-practices)
13. [AI Generation Guidance](#ai-generation-guidance)

## Overview

The Scheduler draws summary cells along the edges of the content area. The application supplies the values. There are
three summary elements:

- The **summary row** is a row at the bottom of the content area. Each cell covers a time range.
- The **summary column** is a column at the trailing edge of the content area. Each cell covers rows of the time axis.
- The **group summary** turns the parent resource row of a resource level into a summary of its child rows. It applies
  to the timeline views.

The Scheduler calculates the layout and the time range of each cell. The application computes the value in a template.

## When to Use

Suggest these elements when the user needs to:
- Show totals, counts, or capacity per day, hour, or resource.
- Show a per-resource total on a parent row in a timeline view.
- Show a running total under a timeline or down the side of a day or week view.

## Enabling the Summary Elements

Each element is set on the Schedule builder, or on one view inside `view.Option(...)`. Each has an `Enable` property that
defaults to `false`. Set the unit with a typed enum from `Syncfusion.EJ2.Schedule`:

```cshtml
@using Syncfusion.EJ2.Schedule

@Html.EJS().Schedule("Schedule")
    .SummaryRow(s => s
        .Enable(true)
        .CellUnit(SummaryRowCellUnit.Date))
    .SummaryColumn(s => s
        .Enable(true)
        .CellUnit(SummaryColumnCellUnit.Slot))
    .GroupSummary(s => s
        .Enable(true)
        .CellUnit(SummaryRowCellUnit.Hour)
        .Resources(resources))
    .Render()
```

When no element is enabled, the Scheduler does not render the summary.

## Summary Row

`SummaryRow` has these properties:

| Property | Type | Meaning |
|----------|------|---------|
| `Enable` | `bool` | Shows the row, with its label cell, at the bottom of the content area. |
| `CellUnit` | `SummaryRowCellUnit?` | The time covered by one cell. Values: `Slot`, `Hour`, `Date`, `Week`, `Month`, `Year`. |
| `Template` | `string` | Template id for each row cell. |
| `LabelTemplate` | `string` | Template id for the label cell. |
| `TotalTemplate` | `string` | Template id for the grand total cell. It appears only when the summary column is also enabled. |

A `CellUnit` that the active view does not allow falls back to the default.

## Summary Column

`SummaryColumn` has these properties:

| Property | Type | Meaning |
|----------|------|---------|
| `Enable` | `bool` | Shows the column, with its label cell, at the trailing edge of the content area. |
| `CellUnit` | `SummaryColumnCellUnit` | How many time-axis rows one cell covers. Values: `Slot` (default), `MajorSlot`. It applies to the Day, Week, and Work Week views. |
| `Template` | `string` | Template id for each column cell. |
| `LabelTemplate` | `string` | Template id for the label cell. |

The Month view and the timeline views have a fixed unit, so they ignore `CellUnit` for the column.

## Group Summary

`GroupSummary` has these properties:

| Property | Type | Meaning |
|----------|------|---------|
| `Enable` | `bool` | Turns the group summary on. |
| `Resources` | `string[]` | Names of the grouped resources whose parent rows show the summary. Use the same array as the group resources. An unset list uses every level that has child levels. |
| `CellUnit` | `SummaryRowCellUnit?` | Time covered by one group summary cell, in the timeline views. |
| `Template` | `string` | Template id for each group summary cell. |

Group summary needs two or more resource levels. It does not apply in group adaptive layout.

## Filling the Cells with Templates

Each summary element takes a `Template` id that names a `<script type="text/x-template">` block. The block calls a
JavaScript function with `data`. The Scheduler calls the template once for each cell and passes the cell context:

| Field | Meaning |
|-------|---------|
| `mode` | `Initial` when the layout is drawn and the cells are blank. `Refresh` after the events are rendered. Return values only in `Refresh` mode. |
| `startTime` and `endTime` | Time range of the cell. The end is exclusive. |
| `eventData` | Events in the cell. |
| `resourceData` | Resource of the cell, for group and column cells. |
| `shownDates` | Dates on screen, for the day count. |

```cshtml
@Html.EJS().Schedule("Schedule")
    .SummaryRow(s => s
        .Enable(true)
        .CellUnit(SummaryRowCellUnit.Hour)
        .Template("#rowTemplate"))
    .Render()

<script id="rowTemplate" type="text/x-template">
    ${getRowTemplateContent(data)}
</script>

<script type="text/javascript">
    window.getRowTemplateContent = function (args) {
        if (!args || args.mode !== 'Refresh') {
            return '';
        }
        var count = args.eventData ? args.eventData.length : 0;
        return '<div class="summary-value">' + count + '</div>';
    };
</script>
```

Templates build HTML strings. Escape any text that comes from user input before it reaches the string.

## Templates That Show Several Metrics

A cell can show more than one value. Compute each value from `eventData` and return the markup in one string:

```javascript
window.getColumnTemplateContent = function (args) {
    if (!args || args.mode !== 'Refresh') {
        return '';
    }
    var hours = 0;
    args.eventData.forEach(function (item) {
        var start = new Date(item.StartTime).getTime();
        var end = new Date(item.EndTime).getTime();
        var from = Math.max(start, args.startTime.getTime());
        var to = Math.min(end, args.endTime.getTime());
        hours += Math.max(0, to - from) / 3600000;
    });
    return '<div class="summary-stat"><span class="summary-kpi-value">' +
        args.eventData.length + '</span><span class="summary-kpi-label">Tasks</span></div>' +
        '<div class="summary-stat"><span class="summary-kpi-value">' +
        (Math.round(hours * 10) / 10) + 'h</span><span class="summary-kpi-label">Hours</span></div>';
};
```

Use a `LabelTemplate` with a function that returns a fixed label, such as `getRowLabelTemplateContent()`, for the label cell.

## Click Handling and Methods

| Member | Purpose |
|--------|---------|
| `SummaryCellClick` | Builder method that names the handler for a click on a summary cell. |
| `RenderSummaryCell` | Builder method that names a handler called for each summary cell. Use it for custom rendering in addition to templates. |
| `refreshSummary()` | Client method. Refreshes all summary cells, or one cell when an element is passed. |
| `getSummaryCellDetails(element)` | Client method. Returns the cell args for a summary cell element. |

Call `refreshSummary()` after the data that the cells depend on changes.

## Minimal Working Sample

Controller:

```csharp
public ActionResult Index()
{
    ViewBag.Members = new List<MemberData>
    {
        new MemberData { Id = 1, Text = "Alex", Color = "#cb6bb2" },
        new MemberData { Id = 2, Text = "Priya", Color = "#56ca85" }
    };
    ViewBag.DataSource = new List<AppointmentData>
    {
        new AppointmentData
        {
            Id = 1,
            Subject = "Triage",
            StartTime = DateTime.Today.AddHours(9),
            EndTime = DateTime.Today.AddHours(11),
            MemberId = 1
        }
    };
    return View();
}
```

View:

```cshtml
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Members" };
}

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("650px")
    .SelectedDate(DateTime.Today)
    .CurrentView(View.Day)
    .Resources(res => res
        .DataSource((IEnumerable<MemberData>)ViewBag.Members)
        .Field("MemberId")
        .Title("Member")
        .Name("Members")
        .AllowMultiple(false)
        .TextField("Text")
        .IdField("Id")
        .ColorField("Color")
        .Add())
    .Views(view =>
    {
        view.Option(View.Day)
            .Group(g => g.Resources(resources))
            .SummaryRow(s => s
                .Enable(true)
                .CellUnit(SummaryRowCellUnit.Week)
                .Template("#rowTemplate")
                .LabelTemplate("#rowLabelTemplate"))
            .SummaryColumn(s => s
                .Enable(true)
                .CellUnit(SummaryColumnCellUnit.MajorSlot)
                .Template("#columnTemplate"))
            .Add();
    })
    .EventSettings(e => e.DataSource(ViewBag.DataSource))
    .Render()

<script id="rowTemplate" type="text/x-template">
    ${getRowTemplateContent(data)}
</script>
<script id="columnTemplate" type="text/x-template">
    ${getColumnTemplateContent(data)}
</script>
<script id="rowLabelTemplate" type="text/x-template">
    ${getRowLabelTemplateContent()}
</script>
```

Place the functions from the previous section in a `<script type="text/javascript">` block on the same page.

## Limitations and Validation Guidance

- **The application computes values.** The Scheduler does not add up events. Compute each value in the template.
- **Allowed `CellUnit` values differ.** `SummaryRowCellUnit` has `Slot`, `Hour`, `Date`, `Week`, `Month`, and `Year`.
  `SummaryColumnCellUnit` has `Slot` and `MajorSlot`.
- **Group summary needs grouping.** Set `Resources` only to grouped resource names with at least two levels.
- **Text is display data.** Escape any text that comes from user input before it reaches a template string.
- **Refresh after changes.** Call `refreshSummary()` after events change outside the Scheduler's own actions.

## Best Practices

1. **Compute only in `Refresh` mode.** `Initial` runs before the events are rendered.
2. **Keep templates small.** The template runs for each visible cell.
3. **Use `SummaryCellClick` for drill-down.** Open a list of the events in the clicked cell.
4. **Send totals from the server when the data is large.** Read them in the template instead of scanning every event.

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses summary elements:

- **Typed units.** Pass `SummaryRowCellUnit.Hour` to the row and group summaries, and `SummaryColumnCellUnit.MajorSlot` to
  the column summary. Do not pass the units as plain strings.
- **Namespace.** Add `@using Syncfusion.EJ2.Schedule`.
- **Templates.** Give each cell a `Template` id that names a script block, and compute values in that block's function
  with `args.mode === 'Refresh'`.
- **Builders.** Use only the properties in the tables above. Call `.Add()` after each view configuration.
- **No module injection.** Do not add an `Inject` step.
