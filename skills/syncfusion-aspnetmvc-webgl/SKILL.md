---
name: syncfusion-aspnetmvc-webgl
description: Guide for the Syncfusion ASP.NET MVC Chart WebGL Boost module, which renders large cartesian series on the GPU for fast drawing of very large datasets. Use this skill when the user mentions WebGL, boost, boostSettings, boostThreshold, seriesThreshold, useGPUTranslation, chunkSize, pixelRatio, boostStateChanged, boostFallback, Boost module injection, large dataset chart performance, slow chart rendering with many points, or GPU chart rendering in an ASP.NET MVC Chart. Trigger immediately for any large-data chart performance query on the ASP.NET MVC platform.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization - Performance"
---

# Chart WebGL Boost (ASP.NET MVC)

The Boost module draws large cartesian series with WebGL instead of SVG. It is opt-in. You inject the module, turn boost on in `BoostSettings`, and set a point threshold per series. Series that fall below the threshold stay in SVG. When WebGL is not available, the chart falls back to SVG and keeps working.

> **Pending wrapper support:** the boost properties and events are present in the chart component source but are not yet in the component API file that generates the framework wrappers. The ASP.NET MVC Razor helper may not expose `BoostSettings`, `BoostThreshold`, `BoostStateChanged` or `BoostFallback` yet. Confirm this in your package before you rely on them (see Notes).

## When to Use This Skill

Use this skill when the user needs to:

- Render tens of thousands of points without slow redraws
- Inject the Boost module into an ASP.NET MVC Chart
- Set the threshold at which WebGL takes over, per chart or per series
- Track which series are boosted and why (`boostStateChanged`)
- Detect a fallback to SVG when WebGL is missing or the context is lost (`boostFallback`)
- Understand which chart features stay on SVG when boost is on

For the full property and event reference, read [references/webgl-boost.md](references/webgl-boost.md).

## API Summary

| Member | Level | Type | Default | Purpose |
|--------|-------|------|---------|---------|
| `Boost` module | Chart injection | module | — | Must be injected before boost works |
| `BoostSettings.Enable` | Chart | bool | `false` | Turns WebGL on. Must be `true` to use boost |
| `BoostSettings.SeriesThreshold` | Chart | number | `50` | Boost all boostable series when this many series exist |
| `BoostSettings.UseGPUTranslation` | Chart | bool | `true` | GPU fast path for Line and Scatter |
| `BoostSettings.ChunkSize` | Chart | number | `3000` | Points per hover index build step. `0` or less uses `3000` |
| `BoostSettings.PixelRatio` | Chart | number | `null` | `null` uses `window.devicePixelRatio` |
| `BoostThreshold` | Series | number | `5000` | Point count at which the series is boosted. `0` disables boost for that series |
| `BoostStateChanged` | Chart event | args: `series`, `isBoosted`, `reason` | — | Fires when a series changes between WebGL and SVG |
| `BoostFallback` | Chart event | args: `reason`, `message` | — | Fires when WebGL cannot be used |

## Quick Start

`Controllers/HomeController.cs`

```csharp
using System.Web.Mvc;

namespace EJ2MVCSampleBrowser.Controllers
{
    public partial class HomeController : Controller
    {
        public ActionResult LargeLineChart()
        {
            var points = new List<ChartData>();
            for (int i = 0; i < 50000; i++)
            {
                points.Add(new ChartData { X = i, Y = System.Math.Sin(i / 100.0) });
            }
            ViewBag.DataSource = points;
            return View();
        }
    }

    public class ChartData
    {
        public double X { get; set; }
        public double Y { get; set; }
    }
}
```

`Views/Home/LargeLineChart.cshtml`

```cshtml
@using Syncfusion.EJ2.Charts

@* Unverified: the module injection call. Check the ASP.NET MVC chart docs for the exact form in your package. *@
<script>
    ej.charts.Chart.Inject(ej.charts.Boost);
</script>

@Html.EJS().Chart("boostChart")
    .Title("Large Dataset with WebGL Boost")
    .BoostSettings(b => b
        .Enable(true)
        .SeriesThreshold(50)
        .UseGPUTranslation(true))
    .PrimaryXAxis(px => px.ValueType(Syncfusion.EJ2.Charts.ValueType.Double))
    .Series(series => series
        .DataSource(ViewBag.DataSource)
        .XName("X")
        .YName("Y")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Line)
        .BoostThreshold(5000)
        .Add())
    .Render()
```

Expected result: the line series has 50,000 points and crosses the 5,000 threshold, so it draws with WebGL. The chart stays fully interactive for hover, tooltip, crosshair and selection.

## Configuration Notes

- **Injection:** inject `Boost` before the chart renders. Without injection, `BoostSettings.Enable` has no effect.
- **Threshold logic:** a series is boosted when its point count reaches its `BoostThreshold`, or when the chart has at least `SeriesThreshold` series.
- **Boostable types:** Line, StepLine, Spline, Scatter, Column, Bar, Area, StepArea, SplineArea, RangeColumn, Hilo, RangeArea, RangeStepArea, SplineRangeArea, Bubble, Candle, HiloOpenClose, Histogram, Waterfall, Pareto, the stacking column, bar, area, line and step area types, MultiColoredLine and MultiColoredArea.
- **Level of detail:** applies only to Line series that are x-sorted, have no gaps, and have at least 20,000 rows.
- **Interaction:** hover, tooltip, crosshair, selection, highlight, legend selection and point drag work on boosted series.
- **Export and print:** the WebGL snapshot is included.

## Pitfalls

- **Forgetting to inject:** boost settings are ignored until `Boost` is injected.
- **Enable not set:** `BoostSettings.Enable` defaults to `false`. Set it to `true`.
- **Features that stay on SVG:** trendlines, indicators, stock charts, `EnableCanvas`, Polar and Radar charts, `PointColorMapping`, visible marker data labels, `ShowNormalDistribution`, category, datetime-category and logarithmic x-axes, non-Double y-axes, and some drag and error-bar cases. These series are not boosted even when the threshold is met.
- **Threshold of 0:** a series `BoostThreshold` of `0` turns boost off for that series.
- **Fallback:** when WebGL is missing or the context is lost, the chart draws with SVG. Listen to `BoostFallback` if you need to show a message.

## Notes

- **Pending wrapper support:** the component source defines `boostSettings`, `boostThreshold`, `boostStateChanged` and `boostFallback`. The component API file does not list them yet, so the generated ASP.NET MVC helper may not expose them. Do not rely on the Razor builder calls in this skill until the package is confirmed to support them.
- **Unverified Razor names:** `BoostSettings`, `Enable`, `SeriesThreshold`, `UseGPUTranslation`, `BoostThreshold`, and the event attribute syntax are taken from the component property names. The MVC helper builder names are not confirmed in this repo's skills.
- **Unverified injection:** `ej.charts.Chart.Inject(ej.charts.Boost)` follows the pattern used by other ASP.NET MVC skills in this repo, for example `ej.diagrams.Diagram.Inject(...)`. The `charts` namespace for this wrapper is not confirmed here.
