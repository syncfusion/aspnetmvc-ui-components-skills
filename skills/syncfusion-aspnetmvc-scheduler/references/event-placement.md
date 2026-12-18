# Event Placement

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Placement Modes](#placement-modes)
4. [Setting the Mode](#setting-the-mode)
5. [Setting the Mode on a View](#setting-the-mode-on-a-view)
6. [Default Mode](#default-mode)
7. [Supported Views](#supported-views)
8. [Minimal Working Sample](#minimal-working-sample)
9. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
10. [Best Practices](#best-practices)
11. [AI Generation Guidance](#ai-generation-guidance)

## Overview

**Event placement** decides how an event box is positioned inside a cell. The Scheduler reads the start and end time of
the event. The placement mode then decides whether the box follows those exact times or fills every time slot that it
touches.

Placement does not change the event data, and it does not add space between events. For spacing, use Event Spacing.
Placement is also different from `SpannedEventPlacement`, which decides where multi-day events are drawn.

## When to Use

Suggest event placement when the user needs to:
- Show the real start and end time of each event in a timeline or Month view.
- Make every event in a dense Month or timeline grid easy to click.
- Switch between the two layouts at run time, for example from a checkbox.

Do not suggest event placement for the Day, Week, Work Week, Agenda, or Year views. Those views ignore the mode.

## Placement Modes

The `EventPlacement` enumeration is in the `Syncfusion.EJ2.Schedule` namespace and has two values:

| Value | Behavior |
|-------|----------|
| `EventPlacement.Exact` | The event box starts and ends at its true start and end time. |
| `EventPlacement.Slot` | The event box fills every time slot that it touches. |

## Setting the Mode

Set the mode with a typed enum value on the event settings. The mode applies to the whole Scheduler, and each view can
override it.

Write the enum with its full namespace in Razor, so the sample compiles on any page:

```cshtml
@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("550px")
    .SelectedDate(DateTime.Today)
    .CurrentView(View.TimelineMonth)
    .Views(view =>
    {
        view.Option(View.TimelineMonth).Add();
        view.Option(View.Month).Add();
    })
    .EventSettings(e => e
        .DataSource(ViewBag.DataSource)
        .Placement(Syncfusion.EJ2.Schedule.EventPlacement.Exact)
        .EnableTooltip(true))
    .Render()
```

To change the mode from the page, set the value on the client instance and call `dataBind()`. The JavaScript value is the
string name:

```javascript
var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
scheduleObj.eventSettings.placement = 'Slot';
scheduleObj.dataBind();
```

## Setting the Mode on a View

The MVC wrapper also accepts `EventPlacement` on a view. A view value takes precedence over the event settings value for
that view only:

```cshtml
.Views(view =>
{
    view.Option(View.TimelineMonth)
        .EventPlacement(Syncfusion.EJ2.Schedule.EventPlacement.Exact)
        .Add();
    view.Option(View.Month)
        .EventPlacement(Syncfusion.EJ2.Schedule.EventPlacement.Slot)
        .Add();
})
```

Use the event settings value for the common case. Use the view value only for an exception.

## Default Mode

When neither setting is given:
- Timeline day, week, and work week views use `Exact`.
- All other applicable views use `Slot`.

Set the mode explicitly when the sample depends on it.

## Supported Views

| View | Placement Applies |
|------|-------------------|
| TimelineMonth | Yes |
| Month | Yes |
| Day, Week, WorkWeek, Agenda, MonthAgenda, Year | No. These views ignore the mode. |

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
            Subject = "Site visit",
            StartTime = DateTime.Today.AddHours(9),
            EndTime = DateTime.Today.AddHours(9).AddMinutes(30)
        },
        new AppointmentData
        {
            Id = 2,
            Subject = "Client call",
            StartTime = DateTime.Today.AddDays(1).AddHours(14),
            EndTime = DateTime.Today.AddDays(1).AddHours(16)
        }
    };
    return View();
}
```

View:

```cshtml
@using Syncfusion.EJ2.Schedule

<label><input type="checkbox" id="exact-placement" checked onchange="onPlacementChange(this.checked)" />
    Exact placement</label>

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("650px")
    .SelectedDate(DateTime.Today)
    .CurrentView(View.TimelineMonth)
    .Views(view =>
    {
        view.Option(View.TimelineMonth).Add();
        view.Option(View.Month).Add();
    })
    .EventSettings(e => e
        .DataSource(ViewBag.DataSource)
        .Placement(Syncfusion.EJ2.Schedule.EventPlacement.Exact)
        .EnableTooltip(true))
    .Render()

<script type="text/javascript">
    function onPlacementChange(isExact) {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.eventSettings.placement = isExact ? 'Exact' : 'Slot';
        scheduleObj.dataBind();
    }
</script>
```

## Limitations and Validation Guidance

- **Two values only.** Use `EventPlacement.Exact` or `EventPlacement.Slot`. `SpannedEventPlacement` values do not apply.
- **Narrow boxes.** With `Exact`, a short event can look narrow. Use `Slot` when narrow boxes are hard to read or click.
- **Data is not changed.** The mode changes only how the box is drawn and sized.

## Best Practices

1. **Set the mode once for the Scheduler.** Use a view value only for an exception.
2. **Choose `Exact` for timeline planning.** Users see the real duration of each appointment.
3. **Choose `Slot` for dense Month or timeline grids.** Every event gets a clickable area.
4. **Test with the shortest event in the data.** Short events show the largest difference between the two modes.

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses event placement:

- **Typed values.** Pass `Syncfusion.EJ2.Schedule.EventPlacement.Exact` to `.Placement(...)` on the event settings, or to
  `.EventPlacement(...)` on a view. Do not pass the value as a plain string in Razor.
- **Views.** Use the Month and TimelineMonth views in placement samples. Other views ignore the mode.
- **Client changes.** Use the string name only in JavaScript, for example `eventSettings.placement = 'Slot'`.
- **Do not mix up properties.** Do not use `SpannedEventPlacement` in a placement sample.
- **No module injection.** Do not add an `Inject` step.
