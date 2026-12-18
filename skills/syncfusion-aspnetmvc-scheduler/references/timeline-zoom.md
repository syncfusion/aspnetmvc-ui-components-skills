# Timeline Zoom

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Defining Zoom Levels](#defining-zoom-levels)
4. [Selecting a Zoom Level](#selecting-a-zoom-level)
5. [Supported Views](#supported-views)
6. [Minimal Working Sample](#minimal-working-sample)
7. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
8. [Best Practices](#best-practices)
9. [AI Generation Guidance](#ai-generation-guidance)

## Overview

**Timeline zoom** lets users move between several levels of detail in a timeline view. Each level is a zoom level. A zoom
level is a set of view options, such as the timeline view, the cell width, and the virtual scrolling setting. The
application selects the active level with a property.

Timeline zoom is enabled when `ZoomLevels` contains at least one zoom level. It works only on the timeline views.

## When to Use

Suggest timeline zoom when the user needs to:
- Switch between a year, month, week, and day overview of the same resources.
- Provide a fixed set of zoom steps that the application controls.

Do not suggest timeline zoom for the Day, Week, Month, or Agenda views.

## Defining Zoom Levels

Define the levels with `ZoomLevels` on the Schedule builder. Each level needs a unique `Key`. Its `Option` takes the
typed `TimelineView` enum from `Syncfusion.EJ2.Schedule`. Call `Add()` after each level:

```cshtml
@using Syncfusion.EJ2.Schedule

@Html.EJS().Schedule("Schedule")
    .ZoomLevels(z =>
    {
        z.Key("month-compact").Option(TimelineView.TimelineMonth).DisplayName("Month")
            .CellWidth(50).AllowVirtualScrolling(true).Add();
        z.Key("week-medium").Option(TimelineView.TimelineWeek).DisplayName("Week")
            .CellWidth(80).AllowVirtualScrolling(true).Add();
        z.Key("day-wide").Option(TimelineView.TimelineDay).DisplayName("Day")
            .CellWidth(120).AllowVirtualScrolling(true).Add();
    })
    .Render()
```

The order matters. The first level is the broadest, and the last level is the finest. Keep the list in that order so
that the levels step from broad to fine.

The `TimelineView` enum has these values: `TimelineDay`, `TimelineWeek`, `TimelineWorkWeek`, `TimelineMonth`, and
`TimelineYear`.

## Selecting a Zoom Level

`ZoomLevel` holds the `Key` of the active level. It is a string, because it names a key, not an enum value.

- When `ZoomLevel` is not set, the first valid level is selected.
- When `ZoomLevel` names a key that is not in `ZoomLevels`, the Scheduler uses the first valid level.

```cshtml
@Html.EJS().Schedule("Schedule")
    .ZoomLevel("week-medium")
    .ZoomLevels(z =>
    {
        z.Key("month-compact").Option(TimelineView.TimelineMonth).Add();
        z.Key("week-medium").Option(TimelineView.TimelineWeek).Add();
        z.Key("day-wide").Option(TimelineView.TimelineDay).Add();
    })
    .Render()
```

To change the level from the page, set the property on the client instance and call `dataBind()`:

```javascript
var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
scheduleObj.zoomLevel = 'day-wide';
scheduleObj.dataBind();
```

Read `zoomLevel` from the instance when the application needs the active level.

## Supported Views

A zoom level applies to the timeline view named in its `Name`. Add one level for each timeline view that the user can
switch to.

| View | Timeline Zoom |
|------|---------------|
| TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth, TimelineYear | Supported. Add a zoom level that names the view. |
| Day, Week, WorkWeek, Month, Year, Agenda, MonthAgenda | Not supported. |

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
            Subject = "Install",
            StartTime = DateTime.Today.AddDays(1).AddHours(9),
            EndTime = DateTime.Today.AddDays(2).AddHours(12),
            Location = "Lab 2"
        }
    };
    return View();
}
```

View:

```cshtml
@using Syncfusion.EJ2.Schedule

<button type="button" class="e-btn" onclick="zoomToDay()">Zoom to day</button>

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("600px")
    .SelectedDate(DateTime.Today)
    .CurrentView(View.TimelineWeek)
    .ZoomLevel("week-medium")
    .ZoomLevels(z =>
    {
        z.Key("month-compact").Option(TimelineView.TimelineMonth).DisplayName("Month")
            .CellWidth(50).AllowVirtualScrolling(true).Add();
        z.Key("week-medium").Option(TimelineView.TimelineWeek).DisplayName("Week")
            .CellWidth(80).AllowVirtualScrolling(true).Add();
        z.Key("day-wide").Option(TimelineView.TimelineDay).DisplayName("Day")
            .CellWidth(120).AllowVirtualScrolling(true).Add();
    })
    .EventSettings(e => e.DataSource(ViewBag.DataSource))
    .Render()

<script type="text/javascript">
    function zoomToDay() {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.zoomLevel = 'day-wide';
        scheduleObj.dataBind();
    }
</script>
```

## Limitations and Validation Guidance

- **Unique keys.** Every `Key` must be unique. Duplicate keys make the selection ambiguous.
- **Known key only.** Set `ZoomLevel` only to a `Key` that exists in `ZoomLevels`.
- **Timeline views only.** A zoom level can name a timeline view. The Scheduler switches to the view that the level names.
- **No zoom events.** The wrapper sources do not define a zoom-change event. Read `zoomLevel` from the instance when needed.

## Best Practices

1. **Keep the list short.** Three to five levels cover most cases.
2. **Enable `AllowVirtualScrolling`** on the levels that show many resources or many days.
3. **Use readable keys**, such as `week-medium`, so that buttons and saved settings stay readable.
4. **Read `zoomLevel` before saving it.** Store the active key only when it must survive a reload.

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses timeline zoom:

- **Typed option.** Pass `TimelineView.TimelineWeek` to `Option(...)` on each zoom level. Do not pass the value as a string.
- **Namespace.** Add `@using Syncfusion.EJ2.Schedule`.
- **Keys.** Give every zoom level a unique `Key`. The `ZoomLevel` property and the client property take the key as a string.
- **Order.** Order the levels from the broadest to the finest.
- **Builder.** End each level with `.Add()`.
- **Control.** Change the level with `zoomLevel` and `dataBind()`. Do not invent zoom methods or zoom events.
- **No module injection.** Do not add an `Inject` step.
