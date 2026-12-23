# Empty Points

## Table of Contents
- [Overview](#overview)
- [Properties](#properties)
- [Mode (empty y-values)](#mode-empty-y-values)
- [Drop mode on a Category axis](#drop-mode-on-a-category-axis)
- [Complete sample: Mode only](#complete-sample-mode-only)
- [XValueMode and XValueText (empty x-values)](#xvaluemode-and-xvaluetext-empty-x-values)
- [Expected output](#expected-output)
- [Changing or removing the setting](#changing-or-removing-the-setting)
- [Common mistakes](#common-mistakes)
- [API reference](#api-reference)

## Overview

An empty point is a data point whose y-value is `null`, or (from EJ2 36.1.1) whose x-value is `null`. You control how empty points are drawn with `EmptyPointSettings` on each **series**. It is not a setting on the axis or on the chart.

No extra script module is needed. You still need the normal series and Category axis support, which the MVC wrapper loads for you.

## Properties

| Property | C# type | Default | Values | Notes |
|---|---|---|---|---|
| `Mode` | `EmptyPointMode` | `Gap` | `Gap`, `Zero`, `Drop`, `Average` | Applies to points whose y-value is null. Available in all MVC packages. |
| `Fill` | `string` | `""` | CSS color | Color of empty points. |
| `Border` | border settings | width `0`, color `""` | `Width`, `Color` | Border of empty points. |
| `XValueMode` | `EmptyXValueMode` | `Gap` | `Gap`, `Drop`, `Show` | EJ2 36.1.1 property. Applies to points whose x-value is null. Category axis only. See [the caveat](#xvaluemode-and-xvaluetext-empty-x-values). |
| `XValueText` | `string` | `""` | any text | EJ2 36.1.1 property. Axis label for null-x points. Used only when `XValueMode` is `Show`. |

The published MVC API page for `ChartEmptyPointSettings` lists only `Border`, `Fill` and `Mode`.

## Mode (empty y-values)

| Mode | Behaviour |
|---|---|
| `Gap` (default) | The point is not drawn. Line-type series break at the point. |
| `Zero` | The point is drawn with y = 0. |
| `Average` | The point is drawn with the average of the previous and next points. |
| `Drop` | The point is hidden and is not joined to its neighbours. On a Category or DateTimeCategory axis the category can also be removed (see below). |

## Drop mode on a Category axis

With `Mode(EmptyPointMode.Drop)` on a `Category` or `DateTimeCategory` axis:

- The empty point is hidden and is not joined to its neighbours.
- A category is **removed** from the axis only when **every visible series** that uses `Drop` on that axis is empty in that category. If any one of those series has a valid value there, the category stays.
- The remaining categories close up. No blank slot is left.
- For side-by-side Column, Bar, RangeColumn, StackingColumn and StackingBar series, the remaining columns in a category close the gap and are centred on the category. A series that uses `Gap`, `Zero` or `Average` keeps its own slot.
- Category removal does not happen when the axis has `IsIndexed(true)`, in Polar or Radar series, or in StockChart.
- Switching back to `Mode(EmptyPointMode.Gap)` restores the categories.

## Complete sample: Mode only

This sample uses only `Mode`, so it compiles with any Syncfusion.EJ2.MVC5 package that has `EmptyPointSettings`.

**Controller**

```csharp
using System.Collections.Generic;
using System.Web.Mvc;

namespace MyApp.Controllers
{
    public class ChartController : Controller
    {
        public ActionResult EmptyPoints()
        {
            ViewBag.ChartData = new List<SalesData>
            {
                new SalesData { Month = "Jan", Sales = 35 },
                new SalesData { Month = "Feb", Sales = 28 },
                new SalesData { Month = "Mar", Sales = 34 },
                new SalesData { Month = "Apr", Sales = null },
                new SalesData { Month = "May", Sales = 40 }
            };
            return View();
        }
    }

    public class SalesData
    {
        public string Month { get; set; }
        public double? Sales { get; set; }
    }
}
```

**View (EmptyPoints.cshtml)**

```cshtml
@Html.EJS().Chart("container")
    .Title("Monthly Sales")
    .PrimaryXAxis(px => px.ValueType(Syncfusion.EJ2.Charts.ValueType.Category))
    .Series(series =>
    {
        series.Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
              .DataSource(ViewBag.ChartData)
              .XName("Month")
              .YName("Sales")
              .Name("Sales")
              .EmptyPointSettings(e => e.Mode(Syncfusion.EJ2.Charts.EmptyPointMode.Drop))
              .Add();
    })
    .Render()

@Html.EJS().ScriptManager()
```

Result: axis labels Jan, Feb, Mar, May. The `Apr` category is removed because the only `Drop` series is empty there. With `Gap` instead, the labels are Jan, Feb, Mar, Apr, May and Apr has no column.

Custom style for empty points (used with `Zero` or `Average`, where the point is drawn):

```cshtml
.EmptyPointSettings(e => e
    .Mode(Syncfusion.EJ2.Charts.EmptyPointMode.Average)
    .Fill("#e74c3c")
    .Border(b => b.Width(2).Color("#000000")))
```

## XValueMode and XValueText (empty x-values)

> **EJ2 36.1.1 property — available only if your installed Syncfusion.EJ2.MVC5 package exposes it; verify with IntelliSense/API reference.** If `XValueMode` or `EmptyXValueMode` does not resolve, your package does not have it. Use the Mode-only sample above.

Behaviour (only when `PrimaryXAxis` `ValueType` is `Category`):

| XValueMode | Behaviour |
|---|---|
| `Gap` (default) | One blank category slot is shared by all null-x points. The series breaks there and the points are not drawn. Same as earlier versions. |
| `Drop` | Null-x points are removed. No category slot. |
| `Show` | Points are drawn with their y-value in **one** category labelled `XValueText`. All null-x points of the axis share it. An empty `XValueText` gives a blank axis label. |

More rules:
- With `Show`, the tooltip shows `XValueText` as the x-value. A shared tooltip lists every null-x point in that category. The point's aria-label and `${point.x}` in the accessibility description format use `XValueText`; if `XValueText` is empty, they show `null`/`undefined`.
- With `Gap` or `Drop`, `Mode` does not apply to null-x points. With `Show`, a null-x point whose y-value is also empty follows `Mode`, and its `XValueText` category is kept even with `Mode` `Drop`.
- On Double, DateTime, DateTimeCategory and Logarithmic axes, `XValueMode` and `XValueText` are ignored. The null-x point is skipped and the line stays continuous.
- Not supported for Polar, Radar, 3D Chart, AccumulationChart, StockChart, or technical indicators.

**Controller** (x-value can be null; `Month` is a `string`, `Sales` is `double?`)

```csharp
using System.Collections.Generic;
using System.Web.Mvc;

namespace MyApp.Controllers
{
    public class ChartController : Controller
    {
        public ActionResult EmptyXValues()
        {
            ViewBag.ChartData = new List<SalesData>
            {
                new SalesData { Month = "Jan", Sales = 35 },
                new SalesData { Month = null,  Sales = 28 },
                new SalesData { Month = "Mar", Sales = 34 },
                new SalesData { Month = "Apr", Sales = null },
                new SalesData { Month = "May", Sales = 40 }
            };
            return View();
        }
    }

    public class SalesData
    {
        public string Month { get; set; }
        public double? Sales { get; set; }
    }
}
```

**View (EmptyXValues.cshtml)** — verify against your package version

```cshtml
@Html.EJS().Chart("container")
    .Title("Monthly Sales")
    .PrimaryXAxis(px => px.ValueType(Syncfusion.EJ2.Charts.ValueType.Category))
    .Series(series =>
    {
        series.Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
              .DataSource(ViewBag.ChartData)
              .XName("Month")
              .YName("Sales")
              .EmptyPointSettings(e => e
                  .Mode(Syncfusion.EJ2.Charts.EmptyPointMode.Drop)
                  .XValueMode(Syncfusion.EJ2.Charts.EmptyXValueMode.Show)
                  .XValueText("Unknown"))
              .Add();
    })
    .Render()

@Html.EJS().ScriptManager()
```

## Expected output

Data: Jan 35, (null month) 28, Mar 34, Apr null, May 40. Column series, Category axis.

| Mode | XValueMode | XValueText | Axis labels | Columns |
|---|---|---|---|---|
| Gap | Gap | – | Jan, (blank), Mar, Apr, May | Jan, Mar, May |
| Gap | Show | Unknown | Jan, Unknown, Mar, Apr, May | Jan, Unknown (28), Mar, May |
| Gap | Drop | – | Jan, Mar, Apr, May | Jan, Mar, May |
| Drop | Show | Unknown | Jan, Unknown, Mar, May | Jan, Unknown (28), Mar, May |

## Changing or removing the setting

- To change behaviour, change the `Mode` (or `XValueMode`) value in the view.
- To remove it, delete the `.EmptyPointSettings(...)` call. The defaults (`Gap`, and `Gap` for x-values) then apply.
- At runtime in script, set the value and call `dataBind()`. Categories are rebuilt:

```cshtml
<script>
    function useDrop() {
        var chart = document.getElementById('container').ej2_instances[0];
        chart.series[0].emptyPointSettings.mode = 'Drop';
        chart.dataBind();
    }
</script>
```

`addPoint` and `removePoint` also work with null-x points.

## Common mistakes

- Putting `EmptyPointSettings`, `XValueMode` or `XValueText` on the axis or the chart. They belong inside `EmptyPointSettings` on the series.
- Expecting `XValueMode` to work on a non-Category axis. It is ignored there.
- Setting `XValueText` without `XValueMode(EmptyXValueMode.Show)`. The text is not used.
- Expecting `Drop` to remove a category while another `Drop` series still has a value there.
- Using `int` for the y field. Use `double?` so the value can be null.
- Expecting empty point settings on an AccumulationChart for x-values. `XValueMode` does not apply to accumulation charts.

## API reference

- [ChartEmptyPointSettings (MVC)](https://help.syncfusion.com/cr/aspnetmvc-js2/Syncfusion.EJ2.Charts.ChartEmptyPointSettings.html)
- [EmptyPointMode (MVC)](https://help.syncfusion.com/cr/aspnetmvc-js2/Syncfusion.EJ2.Charts.EmptyPointMode.html)
- [emptyPointSettings (EJ2 series)](https://ej2.syncfusion.com/documentation/api/chart/seriesModel/#emptypointsettings)
- [EmptyPointSettingsModel (EJ2)](https://ej2.syncfusion.com/documentation/api/chart/emptyPointSettingsModel/)
- [EmptyPointMode (EJ2)](https://ej2.syncfusion.com/documentation/api/chart/emptyPointMode/)
- [Axis valueType (EJ2)](https://ej2.syncfusion.com/documentation/api/chart/axisModel/#valuetype)
