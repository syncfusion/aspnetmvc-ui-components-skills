---
name: syncfusion-aspnetmvc-smart-labels
description: Guide for Syncfusion ASP.NET MVC Chart Smart Labels, the automatic data label collision avoidance for cartesian series. Use this skill when the user mentions smart labels, enableSmartLabels, labelIntersectAction, RelocateVertically, RelocateHorizontally, smartLabelSettings, connector lines for data labels, overlapping data labels, data label collision, seriesOverlapAction, or label pointer shapes in an ASP.NET MVC Chart. Trigger immediately for any overlapping or colliding data label query on the ASP.NET MVC Chart.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization - Data Labels"
---

# Chart Smart Labels (ASP.NET MVC)

Smart Labels move or hide data labels that would overlap. Turn them on for the chart with `EnableSmartLabels`, then choose how each series handles a collision with `LabelIntersectAction` on the series data label. Fine tune the look with `SmartLabelSettings`.

Smart Labels apply to cartesian series only. Pie, funnel and pyramid charts use their own accumulation setting (see Notes).

## When to Use This Skill

Use this skill when the user needs to:

- Stop data labels from overlapping on a dense cartesian chart
- Move colliding labels up or down, or left or right, with connector lines
- Hide labels that overlap another series element
- Style relocated labels with a background, border, connector line or pointer shape
- Understand why a label disappeared or moved on a Range or Stacking chart

For basic data label setup (visibility, position, templates, formatting), use the `syncfusion-aspnetmvc-charts` skill and its `references/data-labels.md`.

## API Summary

| Member | Level | Type | Default | Purpose |
|--------|-------|------|---------|---------|
| `EnableSmartLabels` | Chart | bool | `false` | Turns on collision avoidance for cartesian series labels |
| `Marker.DataLabel` | Series | DataLabelSettings | — | Series data label settings. Path is `series.marker.dataLabel` in the component source (`Marker` is `MarkerSettings`) |
| `LabelIntersectAction` | Marker.DataLabel | string | `None` | `None`, `Hide`, `Trim`, `RelocateVertically`, `RelocateHorizontally` |
| `SmartLabelSettings` | Marker.DataLabel | SmartLabelSettings | — | Background, border, connector, pointer and offset |
| `Background` | SmartLabelSettings | string | `null` | Label background colour (shape drawn when set) |
| `Border` | SmartLabelSettings | color, width | width `1` | Label border |
| `ConnectorLineStyle` | SmartLabelSettings | color, width, dashArray | — | Connector line. Use `transparent` colour or width `0` to hide it |
| `PointerShape` | SmartLabelSettings | string | `Arrow` | `Arrow` or `None` |
| `Offset` | SmartLabelSettings | number 0 to 1 | `0.5` | Vertical offset, used by `RelocateVertically` |
| `SeriesOverlapAction` | SmartLabelSettings | string | `None` | `None` or `Hide` (hides labels that overlap any series element) |

> Verify the exact builder names in your package before you rely on them. See the Notes section.

## Quick Start

`Controllers/HomeController.cs`

```csharp
using System.Web.Mvc;

namespace EJ2MVCSampleBrowser.Controllers
{
    public partial class HomeController : Controller
    {
        public ActionResult SmartLabels()
        {
            ViewBag.DataSource = new List<ChartData>
            {
                new ChartData { X = "Jan", Y = 35 },
                new ChartData { X = "Feb", Y = 37 },
                new ChartData { X = "Mar", Y = 36 },
                new ChartData { X = "Apr", Y = 80 }
            };
            return View();
        }
    }

    public class ChartData
    {
        public string X { get; set; }
        public double Y { get; set; }
    }
}
```

`Views/Home/SmartLabels.cshtml`

```cshtml
@using Syncfusion.EJ2.Charts

@Html.EJS().Chart("smartLabelChart")
    .Title("Smart Labels")
    .EnableSmartLabels(true)
    .PrimaryXAxis(px => px.ValueType(Syncfusion.EJ2.Charts.ValueType.Category))
    .Series(series => series
        .DataSource(ViewBag.DataSource)
        .XName("X")
        .YName("Y")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
        .Marker(m => m.DataLabel(label => label
            .Visible(true)
            .LabelIntersectAction("RelocateVertically")
            .SmartLabelSettings(sl => sl
                .PointerShape("Arrow")
                .Offset(0.5))))
        .Add())
    .Render()
```

Expected result: the chart draws labels in their default place. When two labels collide, the second one moves to a free position and gets a connector line if it moved more than 12 px.

## Configuration Notes

- **Chart level:** `EnableSmartLabels` must be `true`. Without it, `LabelIntersectAction` has no effect on the chart.
- **Default position first:** a label stays where it is when that spot is free. Otherwise the engine tries Top, Bottom, Left, Right, Outer and Inner positions, using growing offsets.
- **Range series** (`RangeArea`, `SplineRangeArea`, `RangeStepArea`, `RangeColumn`): the upper label goes above the range and the lower label goes below. On an inverted axis the sides swap.
- **Shapes:** a label with a background or border colour is drawn as a shape with 4 px padding.
- **Hidden labels:** a label with no free position is not drawn.
- **Highlight and selection** in Point and Cluster modes apply to Smart Labels that have shapes.
- **Dynamic data:** `addPoint`, `removePoint` and `setData` re-place pending labels after the redraw.

For the full settings table, the position search order, and the series support matrix, read [references/smart-labels.md](references/smart-labels.md).

## Pitfalls

- **Default value:** `enableSmartLabels` defaults to `false` in the source. Some generated API docs show `true`. Set it explicitly.
- **Unsupported series:** Smart Labels do not apply to `StackingColumn`, `StackingColumn100`, `StackingBar` or `StackingBar100`. These keep the regular stacking label path. Polar and radar charts are not supported either.
- **Connector lines:** a connector appears only when the label moved more than 12 px. To hide connectors entirely, set the connector colour to `transparent` or the width to `0`.
- **Offset:** `Offset` only affects `RelocateVertically`. `RelocateHorizontally` uses an effective offset of 0.
- **Labels missing:** a label that cannot find a free spot is not drawn. Reduce the font size, add `Hide` to the series, or give the chart more room.

## Notes

- **Accumulation charts:** pie, funnel and pyramid charts have their own `EnableSmartLabels` setting, which defaults to `true`. This skill does not cover it. See the accumulation chart skill.
- **Existing charts skill:** `syncfusion-aspnetmvc-charts/references/data-labels.md` states that Smart Labels apply only to the four stacking series types. That conflicts with the component source, which applies Smart Labels to cartesian series and excludes the stacking types. Follow this skill until that file is corrected.
- **Series label path:** in the component source the series data label is `series.marker.dataLabel`. `dataLabel` is declared on `MarkerSettings` (`chart-series.ts` line 492), and `Series.marker` is at line 2505. The Razor examples therefore set it as `.Marker(m => m.DataLabel(...))`.
- **Unverified Razor names:** `Marker`, `DataLabel` under `Marker`, `EnableSmartLabels`, `LabelIntersectAction`, `SmartLabelSettings`, and the `SmartLabelSettings` sub-properties are taken from the component's property names. The MVC helper builder names for them are not confirmed in this repo's skills. Check them against the Syncfusion ASP.NET MVC API reference for your package version before shipping.
