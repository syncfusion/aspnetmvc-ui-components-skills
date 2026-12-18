# Event Spacing

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Enabling Event Spacing](#enabling-event-spacing)
4. [Spacing Properties](#spacing-properties)
5. [View-Level Override](#view-level-override)
6. [Changing Spacing at Run Time](#changing-spacing-at-run-time)
7. [Supported Views](#supported-views)
8. [Minimal Working Sample](#minimal-working-sample)
9. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
10. [Best Practices](#best-practices)
11. [AI Generation Guidance](#ai-generation-guidance)

## Overview

**Event spacing** sets the space between events and the space kept free at the start and end of each track. A track is a
day column in the Day, Week, and Work Week views. In the all-day row, Month, and the timeline views, a track is a level of
the layout. Use event spacing to give stacked events room, or to keep a margin at the edges of a track.

Event spacing changes only the space around events. It does not move an event on the time axis. To reserve preparation or
cleanup time that must take part in conflict detection, use Event Buffer instead.

## When to Use

Suggest event spacing when the user needs to:
- Separate stacked or overlapping events so that each one is easy to read.
- Keep a margin at the start and end of each day column or timeline row.
- Change the density of the layout for one view, for example a denser Week view.

Do not suggest event spacing to reserve time for setup or cleanup. Use Event Buffer for that.

## Enabling Event Spacing

Set the `EventSpacing` property on the Fluent builder. The builder takes three numeric values:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Gap` | `double?` | `null` | Space between two adjacent events on the stacking axis. It is not added before the first or after the last event. |
| `LeadingSpace` | `double?` | `null` | Space reserved before the first column or level of a track. |
| `TrailingSpace` | `double?` | `null` | Space reserved after the last column or level. |

```cshtml
@using Syncfusion.EJ2.Schedule

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("650px")
    .SelectedDate(DateTime.Today)
    .CurrentView(View.Week)
    .EventSpacing(e => e
        .Gap(4)
        .LeadingSpace(8)
        .TrailingSpace(8))
    .Views(view =>
    {
        view.Option(View.Day).Add();
        view.Option(View.Week).Add();
        view.Option(View.Month).Add();
        view.Option(View.TimelineWeek).Add();
    })
    .EventSettings(e => e.DataSource(ViewBag.DataSource))
    .Render()
```

Rules that apply to every property:
- A missing value or `null` uses the built-in space of the view.
- A value of `0` removes the space.
- Negative values and values that are not numbers are treated as `0`.

## Spacing Properties

The values are in pixels. The Scheduler reads each property on its own. A view can set `Gap` and leave `LeadingSpace`
and `TrailingSpace` to the Scheduler-level values.

## View-Level Override

Call `EventSpacing` inside one view to override the Scheduler value for that view only:

```cshtml
.Views(view =>
{
    view.Option(View.Week)
        .EventSpacing(e => e.Gap(2))
        .Add();
    view.Option(View.TimelineWeek).Add();
})
```

The Week view uses `Gap(2)`. Its `LeadingSpace` and `TrailingSpace` use the Scheduler values.

## Changing Spacing at Run Time

Replace the `eventSpacing` object on the client instance, then call `dataBind()`. The example below changes the gap from
two buttons and keeps the other two values:

```cshtml
<button type="button" class="e-btn" onclick="setGap(2)">Tight</button>
<button type="button" class="e-btn" onclick="setGap(8)">Loose</button>

<script type="text/javascript">
    function setGap(value) {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.eventSpacing = Object.assign({}, scheduleObj.eventSpacing, { gap: value });
        scheduleObj.dataBind();
    }
</script>
```

Use one handler for each value that the user can change: `gap`, `leadingSpace`, and `trailingSpace`.

## Supported Views

| View | Applies Spacing |
|------|-----------------|
| Day, Week, WorkWeek | Yes. The stacking axis is the day column. |
| Month | Yes |
| TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth, TimelineYear | Yes |
| All-day row | Yes. The track is the all-day row. |
| Agenda, Year, MonthAgenda | No. These views ignore the values. |

## Minimal Working Sample

Controller:

```csharp
public ActionResult Index()
{
    ViewBag.DataSource = new List<AppointmentData>
    {
        new AppointmentData
        {
            Id = 1,
            Subject = "Design review",
            StartTime = DateTime.Today.AddHours(9),
            EndTime = DateTime.Today.AddHours(10)
        },
        new AppointmentData
        {
            Id = 2,
            Subject = "Sprint planning",
            StartTime = DateTime.Today.AddHours(9.5),
            EndTime = DateTime.Today.AddHours(11)
        }
    };
    return View();
}
```

View:

```cshtml
@using Syncfusion.EJ2.Schedule

<button type="button" class="e-btn" onclick="setGap(2)">Tight</button>
<button type="button" class="e-btn" onclick="setGap(8)">Loose</button>

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("650px")
    .SelectedDate(DateTime.Today)
    .CurrentView(View.Week)
    .EventSpacing(e => e.Gap(4).LeadingSpace(4).TrailingSpace(4))
    .Views(view =>
    {
        view.Option(View.Day).Add();
        view.Option(View.Week).Add();
        view.Option(View.Month).Add();
    })
    .EventSettings(e => e.DataSource(ViewBag.DataSource))
    .Render()

<script type="text/javascript">
    function setGap(value) {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.eventSpacing = Object.assign({}, scheduleObj.eventSpacing, { gap: value });
        scheduleObj.dataBind();
    }
</script>
```

## Limitations and Validation Guidance

- **Pixels only.** The properties take numbers in pixels. Do not pass percentages or CSS units.
- **Spacing does not move time.** The start and end times of an event do not change.
- **Views that ignore spacing.** Agenda, Year, and MonthAgenda look the same with or without spacing.
- **`0` is not `null`.** `0` removes the space. A missing value keeps the built-in space of the view.

## Best Practices

1. **Set the Scheduler-level values first.** Add per-view overrides only for views that need a different look.
2. **Keep `Gap` small.** Large gaps make dense days hard to scan.
3. **Use Event Buffer for reserved time.** Spacing is visual only.
4. **Validate values on the server** when they come from user settings.

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses event spacing:

- **Fluent builder.** Call `.EventSpacing(e => e.Gap(...).LeadingSpace(...).TrailingSpace(...))` on the Schedule builder.
- **View override.** Call `.EventSpacing(...)` inside a `view.Option(...)` block, then `.Add()`.
- **Numbers only.** Pass numeric pixel values, or leave the property out.
- **Run-time changes.** Replace the whole `eventSpacing` object on the instance and call `dataBind()`.
- **No module injection.** Do not add an `Inject` step.
- **Anti-hallucination.** Do not invent spacing options such as `Color`, `Radius`, or `Padding`.
