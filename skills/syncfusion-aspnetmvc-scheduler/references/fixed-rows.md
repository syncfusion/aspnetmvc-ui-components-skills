# Fixed Rows

## Table of Contents
1. [Overview](#overview)
2. [When to Use](#when-to-use)
3. [Enabling Fixed Rows](#enabling-fixed-rows)
4. [Marking Rows as Fixed in Data](#marking-rows-as-fixed-in-data)
5. [Separator Settings](#separator-settings)
6. [User Pin and Unpin](#user-pin-and-unpin)
7. [Action Events](#action-events)
8. [Reading the Fixed Rows](#reading-the-fixed-rows)
9. [Minimal Working Sample](#minimal-working-sample)
10. [Limitations and Validation Guidance](#limitations-and-validation-guidance)
11. [Best Practices](#best-practices)
12. [AI Generation Guidance](#ai-generation-guidance)

## Overview

**Fixed rows** keep chosen resource rows at the top of the timeline content area. The fixed region stays in view while the
other rows scroll vertically. Use fixed rows to keep important rooms, teams, or machines visible while the user scrolls.

Fixed rows apply only to the timeline views. The fixed state can come from the data. Users can also pin and unpin rows at
run time from a control in the resource header.

## When to Use

Suggest fixed rows when the user needs to:
- Keep one or more resource rows visible at the top of a timeline view.
- Let users pin and unpin rows with a control in the resource header.
- Set the initial fixed rows from a field in the resource data.

Do not suggest fixed rows for Day, Week, Month, or Agenda views.

## Enabling Fixed Rows

Configure fixed rows on the grouping. Call `FixedRows` inside `Group`, and name the grouped resources in `Resources`:

```cshtml
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Members" };
}

@Html.EJS().Schedule("Schedule")
    .Group(g => g
        .Resources(resources)
        .FixedRows(f => f
            .Enable(true)
            .ShowSeparator(true)))
    .Render()
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Enable` | `bool` | `false` | Turns the fixed region on. |
| `ShowSeparator` | `bool` | `true` | Shows or hides the plain separator under the fixed region. |
| `SeparatorTemplate` | `string` | `null` | Template id. Replaces the whole separator with one full-width row. |
| `SeparatorPanelTemplate` | `string` | `null` | Template id for the part under the resource column. |
| `SeparatorTimeTemplate` | `string` | `null` | Template id for the part under the time slots. |

To set fixed rows for one view, call `FixedRows` inside the `Group` of that view.

## Marking Rows as Fixed in Data

Map the field with `FixedField` on the resource builder. The default field name is `Fixed`. The Scheduler reads the field
and never writes the fixed state back to the data.

```cshtml
.Resources(res => res
    .DataSource((IEnumerable<MemberData>)ViewBag.Resources)
    .Field("MemberId")
    .Title("Team Member")
    .Name("Members")
    .TextField("Text")
    .IdField("Id")
    .ColorField("Color")
    .FixedField("Fixed")
    .Add())
```

When a parent resource row is fixed, its whole subtree is fixed with it.

## Separator Settings

The separator is a strip between the fixed region and the scrolling region. It appears only while at least one fixed row is
visible.

| Option | Purpose |
|--------|---------|
| `ShowSeparator` | Shows or hides the plain separator. |
| `SeparatorTemplate` | Replaces the whole strip with one full-width row. |
| `SeparatorPanelTemplate` | Customizes the part under the resource column. It does not scroll horizontally. |
| `SeparatorTimeTemplate` | Customizes the part under the time slots. It scrolls horizontally with the time axis. |

## User Pin and Unpin

Add a pin control to the resource header with `ResourceHeaderTemplate` on the Schedule builder. The template receives the
resource data and the state fields directly, as `data` fields:

| Field | Meaning |
|-------|---------|
| `isFixed` | `true` when the row is fixed. |
| `resourceData` | The resource record, such as `resourceData.Text`. |
| `canPin` | `true` when the row can be pinned now. |
| `canUnpin` | `true` when the row can be unpinned now. |
| `path` | Names of the parent rows. |
| `pin()` | Pins the row and its subtree. |
| `unpin()` | Returns the fixed block to the scrolling region. |

A template script cannot call `pin()` or `unpin()` from an inline `onclick` string, because those functions belong to the
row context. Save the context when the template renders, and call its functions from a page handler. The sample below uses
this pattern:

```html
<script id="resourceHeaderTemplate" type="text/x-template">
    ${registerFrozenRowContext(data)}
    <span class="member-fav ${if(isFixed)}pinned${/if}"
          data-member-id="${resourceData.Id}" role="button" tabindex="0">
        ${if(isFixed)}Unpin${else}Pin${/if}
    </span>
    <span class="member-name">${resourceData.Text}</span>
</script>

<script type="text/javascript">
    var frozenRowContexts = {};

    function registerFrozenRowContext(data) {
        if (data && data.resourceData) {
            frozenRowContexts[data.resourceData.Id] = data;
        }
        return '';
    }

    document.addEventListener('click', function (event) {
        var target = event.target.closest('#Schedule .member-fav');
        if (!target) {
            return;
        }
        var context = frozenRowContexts[target.getAttribute('data-member-id')];
        if (!context) {
            return;
        }
        if (target.classList.contains('pinned')) {
            context.unpin();
        } else {
            context.pin();
        }
    });
</script>
```

A user pin or unpin stays in effect until the `FixedField` value of that row changes in the data.

## Action Events

Pin and unpin raise action events through `ActionBegin` and `ActionComplete`. Check `args.requestType`:

| `requestType` | When it is raised |
|---------------|-------------------|
| `resourceFix` | Before a row is pinned. Set `args.cancel = true` in `actionBegin` to stop it. |
| `resourceFixed` | After a row is pinned. |
| `resourceUnfix` | Before a row is unpinned. Set `args.cancel = true` in `actionBegin` to stop it. |
| `resourceUnfixed` | After a row is unpinned. |

The args include `cause`, `isUserInitiated`, `fixedResources`, `fixedIndex`, `previousFixedResources`, and
`currentFixedResources`.

```cshtml
@Html.EJS().Schedule("Schedule")
    .ActionBegin("onActionBegin")
    .Render()

<script type="text/javascript">
    function onActionBegin(args) {
        if (args.requestType !== 'resourceFix') {
            return;
        }
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        if (scheduleObj.getFixedResources().length >= 3) {
            args.cancel = true;
        }
    }
</script>
```

## Reading the Fixed Rows

Call `getFixedResources()` on the Scheduler instance to read the fixed rows. It returns an empty list in non-timeline views,
when `Enable` is `false` for the active view, or when the fixed-rows module is not loaded.

## Minimal Working Sample

Controller:

```csharp
public ActionResult Index()
{
    ViewBag.Resources = new List<MemberData>
    {
        new MemberData { Id = 1, Text = "Alex", Color = "#cb6bb2", Fixed = true },
        new MemberData { Id = 2, Text = "Priya", Color = "#56ca85", Fixed = false },
        new MemberData { Id = 3, Text = "Marco", Color = "#f57f17", Fixed = false }
    };
    ViewBag.DataSource = new List<AppointmentData>
    {
        new AppointmentData
        {
            Id = 1,
            Subject = "Onboarding",
            StartTime = DateTime.Today.AddHours(10),
            EndTime = DateTime.Today.AddHours(12),
            MemberId = 1
        }
    };
    return View();
}

public class MemberData
{
    public int Id { get; set; }
    public string Text { get; set; }
    public string Color { get; set; }
    public bool Fixed { get; set; }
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
    .CurrentView(View.TimelineWeek)
    .ResourceHeaderTemplate("#resourceHeaderTemplate")
    .Group(g => g
        .Resources(resources)
        .FixedRows(f => f.Enable(true).ShowSeparator(true)))
    .Views(view =>
    {
        view.Option(View.TimelineDay).Add();
        view.Option(View.TimelineWeek).Add();
    })
    .Resources(res => res
        .DataSource((IEnumerable<MemberData>)ViewBag.Resources)
        .Field("MemberId")
        .Title("Team Member")
        .Name("Members")
        .TextField("Text")
        .IdField("Id")
        .ColorField("Color")
        .FixedField("Fixed")
        .Add())
    .EventSettings(e => e.DataSource(ViewBag.DataSource))
    .Render()
```

The page needs the header template and the handler from the previous section.

## Limitations and Validation Guidance

- **Timeline views only.** Do not enable fixed rows on Day, Week, Month, or Agenda views.
- **Grouping is required.** The `Resources` of the group must name the grouped resources.
- **Per-view state.** Each view reads its own fixed rows setting.
- **Data is read only.** The Scheduler never writes the fixed state back to `FixedField`. Save the state in
  `ActionComplete` if the application needs it.
- **Limit in the handler.** The sample limit of three pinned rows lives in `actionBegin`, not in the Scheduler.

## Best Practices

1. **Keep the fixed set small.** Two or three rows keep the scrolling area useful.
2. **Use `FixedField` for the default state.** Let users change it at run time with the header template.
3. **Cancel only with a reason.** Set `args.cancel = true` only when a business rule blocks the change.
4. **Validate on the server.** Check fixed state changes before saving them.
5. **Read or set the scroll of the fixed region** with the `Fixed` region in [scroll-tracker.md](scroll-tracker.md).

## AI Generation Guidance

When generating ASP.NET MVC Scheduler code that uses fixed rows:

- **Fluent path.** Call `.Group(g => g.Resources(...).FixedRows(f => f.Enable(true)))`. For one view, call the same
  `FixedRows` inside `view.Option(...)`.
- **Properties.** Use only `Enable`, `ShowSeparator`, `SeparatorTemplate`, `SeparatorPanelTemplate`, and
  `SeparatorTimeTemplate`.
- **Resource mapping.** Map the initial state with `.FixedField("Fixed")` on the resource builder.
- **Pin control.** Save the context in the header template and call `pin()` or `unpin()` from a handler. Use only the
  context fields in the table above.
- **Views.** Use timeline views only.
- **Client methods.** Use `getFixedResources()` on the instance.
