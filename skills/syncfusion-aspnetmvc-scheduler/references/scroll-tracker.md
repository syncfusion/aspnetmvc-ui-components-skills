# Scroll Tracker and Partner Schedulers

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Enabling Scroll Tracker](#enabling-scroll-tracker)
4. [Reading and Setting the Scroll Position](#reading-and-setting-the-scroll-position)
5. [Scrolling to a Target](#scrolling-to-a-target)
6. [The scrollChange Event](#the-scrollchange-event)
7. [Minimal Working Sample: Two Synchronized Schedulers](#minimal-working-sample-two-synchronized-schedulers)
8. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
9. [Best Practices](#best-practices)
10. [AI Generation Guidance](#ai-generation-guidance)

## Overview

The Scroll Tracker reports the scroll position of the Scheduler and lets the application set it. Use it to keep two
Schedulers in step, for example a partner view that shows the same resources and dates. It can also scroll a Scheduler to
a date, a resource, or an event.

The scroll methods are called on the Scheduler instance. The `scrollChange` event is a builder method that names a handler.

## When to Use

Suggest the scroll tracker when the user needs to:
- Keep two or more timeline views scrolled to the same position.
- Scroll a Scheduler to a given date, resource, or event from a button or a list.
- Save and restore the scroll position of a Scheduler.

## Enabling Scroll Tracker

The scroll tracker needs no builder property to turn it on. Create the Scheduler, then call the scroll methods on the
instance in `ej2_instances[0]`, or in the `Created` handler for the first call. To react to scrolling, name a handler
with `.ScrollChange("handlerName")` on the Schedule builder:

```cshtml
@Html.EJS().Schedule("Schedule")
    .ScrollChange("onScrollChange")
    .Render()
```

The `Fixed` region refers to the pinned rows described in [fixed-rows.md](fixed-rows.md).

## Reading and Setting the Scroll Position

| Method | Purpose |
|--------|---------|
| `getScrollPosition(region?)` | Returns `{ top, left }` in CSS pixels. The default region is `Content`. |
| `setScrollPosition({ top, left, region })` | Sets the offset of a region. Omit `top` or `left` to keep the current value. |

Offsets are measured from the start edge, so `left` also works in right-to-left layouts.

| Region | Meaning |
|--------|---------|
| `Content` | The main scrollable content area. |
| `Fixed` | The fixed-rows region of the timeline views. See the Fixed Rows reference. |
| `AgendaList` | The event list under the grid in Month Agenda. |

```javascript
var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
var position = scheduleObj.getScrollPosition();
scheduleObj.setScrollPosition({ top: 0, left: position.left });
```

## Scrolling to a Target

`scrollToTarget(options)` scrolls to the first match of these options:

| Option | Meaning |
|--------|---------|
| `date` | Scrolls to the column or row that contains the date. |
| `resourceId` | Scrolls to the resource with this ID. |
| `groupName` | The group name of the resource, used with `resourceId`. |
| `eventId` | Scrolls to the event with this ID. |
| `eventStart` | Helps locate an event that is not loaded yet. |
| `navigate` | When `true` (the default), navigates to the date if it is outside the current range. |

```javascript
scheduleObj.scrollToTarget({ date: new Date(2026, 2, 25, 9, 0) });
```

## The scrollChange Event

`scrollChange` is raised at most once per frame while the content scrolls, and once more with `isSettled: true` when
scrolling stops. Name the handler on the builder:

```cshtml
@Html.EJS().Schedule("Scheduler1")
    .ScrollChange("onScrollChange1")
    .Render()
```

| Argument | Meaning |
|----------|---------|
| `position` | The current `{ top, left }`. |
| `previousPosition` | The previous `{ top, left }`. |
| `region` | The region that changed: `Content`, `Fixed`, or `AgendaList`. |
| `isSettled` | `true` when the position has stopped changing. |
| `cause` | Why it changed: `User`, `Programmatic`, `Navigation`, or `Layout`. |

## Minimal Working Sample: Two Synchronized Schedulers

Each Scheduler forwards its scroll position to the other one. A flag stops the forwarded change from being sent back.

Controller:

```csharp
public ActionResult Index()
{
    ViewBag.Events = new List<AppointmentData>
    {
        new AppointmentData
        {
            Id = 1,
            Subject = "Build",
            StartTime = DateTime.Today.AddHours(9),
            EndTime = DateTime.Today.AddHours(12),
            ProjectId = 1
        }
    };
    ViewBag.Projects = new List<ResourceData>
    {
        new ResourceData { Id = 1, Text = "Alpha", Color = "#cb6bb2" },
        new ResourceData { Id = 2, Text = "Beta", Color = "#56ca85" }
    };
    return View();
}
```

View:

```cshtml
@using Syncfusion.EJ2.Schedule

@{
    var resourceNames = new string[] { "Projects" };
}

<div class="control-section">
    @Html.EJS().Schedule("Scheduler1")
        .Width("100%")
        .Height("375px")
        .SelectedDate(DateTime.Today)
        .CurrentView(View.TimelineWeek)
        .ScrollChange("onScrollChange1")
        .Group(g => g.Resources(resourceNames))
        .Resources(res => res
            .DataSource((IEnumerable<ResourceData>)ViewBag.Projects)
            .Field("ProjectId")
            .Title("Project")
            .Name("Projects")
            .TextField("Text")
            .IdField("Id")
            .ColorField("Color")
            .Add())
        .EventSettings(e => e.DataSource(ViewBag.Events))
        .Render()

    @Html.EJS().Schedule("Scheduler2")
        .Width("100%")
        .Height("300px")
        .SelectedDate(DateTime.Today)
        .CurrentView(View.TimelineWeek)
        .ScrollChange("onScrollChange2")
        .Group(g => g.Resources(resourceNames))
        .Resources(res => res
            .DataSource((IEnumerable<ResourceData>)ViewBag.Projects)
            .Field("ProjectId")
            .Title("Project")
            .Name("Projects")
            .TextField("Text")
            .IdField("Id")
            .ColorField("Color")
            .Add())
        .EventSettings(e => e.DataSource(ViewBag.Events))
        .Render()
</div>

<script type="text/javascript">
    var isScheduler1Syncing = false;
    var isScheduler2Syncing = false;

    function getScheduler(id) {
        return document.getElementById(id).ej2_instances[0];
    }

    function syncScroll(args, target) {
        target.setScrollPosition({ region: args.region, top: args.position.top, left: args.position.left });
    }

    function onScrollChange1(args) {
        if (isScheduler2Syncing) { return; }
        isScheduler1Syncing = true;
        syncScroll(args, getScheduler('Scheduler2'));
        window.requestAnimationFrame(function () { isScheduler1Syncing = false; });
    }

    function onScrollChange2(args) {
        if (isScheduler1Syncing) { return; }
        isScheduler2Syncing = true;
        syncScroll(args, getScheduler('Scheduler1'));
        window.requestAnimationFrame(function () { isScheduler2Syncing = false; });
    }
</script>
```

The `ResourceData` and `AppointmentData` classes match the ones used in the other Scheduler references.

## Limitations and Validation Guidance

- **Frequent events.** `scrollChange` runs often during scrolling. Keep the handler short.
- **Echo guard.** `setScrollPosition` on the other Scheduler raises its own `scrollChange`. Keep the guard flag.
- **Known regions only.** Use `Content`, `Fixed`, and `AgendaList`.
- **Known options only.** Pass only the options in the `scrollToTarget` table.

## Best Practices

1. **Forward only the position.** Pass `region`, `top`, and `left` to the partner, and nothing else.
2. **Save only settled positions.** Store the scroll position when `isSettled` is `true`.
3. **Use `scrollToTarget` for jumps.** Use `setScrollPosition` for exact offsets.
4. **Use the same date and view** on both Schedulers when the synchronization is meant to compare them.

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses the scroll tracker:

- **Enabling.** Do not add a module registration call or an enable property. Call the methods on the instance.
- **Events.** Use `.ScrollChange("handlerName")` on the Schedule builder, with a named handler.
- **Methods.** Use only `getScrollPosition`, `setScrollPosition`, and `scrollToTarget`, called on the instance from
  `ej2_instances[0]`.
- **Regions.** Use only `Content`, `Fixed`, and `AgendaList`, as plain strings in JavaScript.
- **Echo guard.** Always use a flag when two Schedulers forward positions to each other.
