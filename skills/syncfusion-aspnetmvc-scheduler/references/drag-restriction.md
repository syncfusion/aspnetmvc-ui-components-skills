# Drag Restriction with Resources

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Enabling Drag Restriction](#enabling-drag-restriction)
4. [Restriction Modes](#restriction-modes)
5. [Minimal Working Sample](#minimal-working-sample)
6. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
7. [Best Practices](#best-practices)
8. [AI Generation Guidance](#ai-generation-guidance)

## Overview

**Drag restriction** limits what a drag can change when the events are grouped by resources. A user can move an event in
time only, or across resources only. Without a restriction, a drag can change both the time and the resource.

The restriction applies only while the user drags. It does not change the editor window.

## When to Use

Suggest drag restriction when the user needs to:
- Stop users from moving an appointment to another room, team, or machine by accident.
- Let users move an appointment in time, but keep it on the same resource.
- Let users reassign an appointment to another resource, but keep its time.

Do not suggest drag restriction as a security control. It changes drag behavior in the browser only. Validate the
change on the server before saving it.

## Enabling Drag Restriction

Set `EventDragRestriction` on the Schedule builder with the typed `EventDragRestriction` enum from the
`Syncfusion.EJ2.Schedule` namespace. The restriction works only with grouped resources, so call `Group` as well:

```cshtml
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Rooms" };
}

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("600px")
    .CurrentView(View.Week)
    .EventDragRestriction(EventDragRestriction.Time)
    .Group(g => g.Resources(resources))
    .Render()
```

The `Resources` of the group takes a `string[]`, not a string.

## Restriction Modes

| Value | Behavior |
|-------|----------|
| `EventDragRestriction.None` | The default. The event can move in time and across resources. |
| `EventDragRestriction.Resource` | The event can move across resources only. Its start and end times stay the same. |
| `EventDragRestriction.Time` | The event can move in time only. It stays in its own resource. |

The restriction applies only when the events are grouped by resources through `Group`. It has no effect when the events
are not grouped. It also does not apply in group adaptive layout.

## Minimal Working Sample

Controller:

```csharp
public ActionResult Index()
{
    ViewBag.Rooms = new List<ResourceData>
    {
        new ResourceData { Id = 1, Text = "Room A", Color = "#cb6bb2" },
        new ResourceData { Id = 2, Text = "Room B", Color = "#56ca85" }
    };
    ViewBag.DataSource = new List<AppointmentData>
    {
        new AppointmentData
        {
            Id = 1,
            Subject = "Interview",
            StartTime = new DateTime(2026, 3, 25, 9, 0, 0),
            EndTime = new DateTime(2026, 3, 25, 10, 0, 0),
            RoomId = 1
        }
    };
    return View();
}
```

View:

```cshtml
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Rooms" };
}

@Html.EJS().Schedule("Schedule")
    .Width("100%")
    .Height("600px")
    .SelectedDate(new DateTime(2026, 3, 25))
    .CurrentView(View.Week)
    .EventDragRestriction(EventDragRestriction.Time)
    .Group(g => g.Resources(resources))
    .Views(view =>
    {
        view.Option(View.Day).Add();
        view.Option(View.Week).Add();
        view.Option(View.TimelineWeek).Add();
    })
    .Resources(res => res
        .DataSource((IEnumerable<ResourceData>)ViewBag.Rooms)
        .Field("RoomId")
        .Title("Room")
        .Name("Rooms")
        .TextField("Text")
        .IdField("Id")
        .ColorField("Color")
        .Add())
    .EventSettings(e => e.DataSource(ViewBag.DataSource))
    .Render()
```

## Limitations and Validation Guidance

- **Three values only.** Use `EventDragRestriction.None`, `Resource`, or `Time`.
- **Grouping is required.** Without `Group`, the restriction does nothing.
- **Browser only.** The restriction does not protect the server. Validate the resource and time on the server before
  saving.
- **Restricted axis stays put.** The Scheduler keeps the restricted axis at its original value during the drag, so a
  drop cannot change it.
- **Group adaptive layout.** The restriction does not apply in group adaptive layout.

## Best Practices

1. **Pick the mode from the business rule.** Use `Time` when the resource is fixed, and `Resource` when the time slot is fixed.
2. **Explain the rule in the UI.** A user who cannot drag an event needs a reason, such as a label or a message.
3. **Validate on the server** whenever the resource or the time must not change.

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses drag restriction:

- **Typed value.** Pass `EventDragRestriction.Time` to `.EventDragRestriction(...)`. Do not pass `"Time"` as a plain string.
- **Namespace.** Add `@using Syncfusion.EJ2.Schedule`.
- **Grouping.** Group the events with `.Group(g => g.Resources(resources))`, where `resources` is a `string[]`.
- **No module injection.** Do not add an `Inject` step.
- **No security claims.** Do not present the restriction as a security control.
