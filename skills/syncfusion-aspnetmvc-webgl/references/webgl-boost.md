# Chart WebGL Boost Reference (ASP.NET MVC)

This reference covers the Boost settings, series threshold, events, supported series and fallback rules. For the overview and Quick Start, read the SKILL.md in the parent folder.

> **Pending wrapper support:** the boost members are in the component source but not yet in the component API file that generates the framework wrappers. Check your package before using them. Builder names below follow the component property names and are unverified for the ASP.NET MVC helper.

## Contents

- [Module Injection](#module-injection)
- [Boost Settings](#boost-settings)
- [Series Threshold](#series-threshold)
- [Events](#events)
- [Boostable Series](#boostable-series)
- [Features That Stay on SVG](#features-that-stay-on-svg)
- [Level of Detail](#level-of-detail)
- [Interaction and Export](#interaction-and-export)
- [Fallback](#fallback)

## Module Injection

The Boost module is exported from the chart package as `Boost`. Inject it before the chart renders.

```html
<script>
    ej.charts.Chart.Inject(ej.charts.Boost);
</script>
```

> Unverified: the `ej.charts` namespace and the injection call are not confirmed in this repo's skills. The pattern follows `ej.diagrams.Diagram.Inject(...)` used in the diagram skill.

## Boost Settings

Set these on the chart `BoostSettings`.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `Enable` | bool | `false` | Must be `true` to use WebGL |
| `SeriesThreshold` | number | `50` | Boost all boostable series when the chart has at least this many series |
| `UseGPUTranslation` | bool | `true` | GPU fast path for Line and Scatter series |
| `ChunkSize` | number | `3000` | Size of each hover index build step, in points per frame. `0` or less uses `3000` |
| `PixelRatio` | number | `null` | `null` uses `window.devicePixelRatio` |

```cshtml
.BoostSettings(b => b
    .Enable(true)
    .SeriesThreshold(50)
    .UseGPUTranslation(true)
    .ChunkSize(3000)
    .PixelRatio(null))
```

## Series Threshold

Set `BoostThreshold` on each series.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `BoostThreshold` | number | `5000` | Point count at which the series is boosted. `0` disables boost for that series |

A series is boosted when its point count reaches `BoostThreshold`. A series below the threshold stays in SVG, unless the chart has at least `SeriesThreshold` series.

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `BoostStateChanged` | `series`, `isBoosted`, `reason` | A series changes between WebGL and SVG |
| `BoostFallback` | `reason`, `message` | WebGL cannot be used |

State reasons:

| Reason | Meaning |
|--------|---------|
| `Disabled` | `Enable` is `false` |
| `UnsupportedFeature` | The series uses a feature that stays on SVG |
| `BelowThreshold` | The point count is under `BoostThreshold` |
| `Threshold` | The series reached `BoostThreshold` |
| `SeriesThreshold` | The chart reached `SeriesThreshold` series |
| `NoWebGL` | WebGL is not available |
| `ContextLost` | The WebGL context was lost |
| `GPUMemory` | The GPU ran out of memory |

Fallback reasons: `NoWebGL`, `ContextLost`, `GPUMemory`.

Event attribute syntax (unverified for the ASP.NET MVC helper):

```cshtml
@Html.EJS().Chart("boostChart")
    .BoostStateChanged("onBoostStateChanged")
    .BoostFallback("onBoostFallback")
    ...
    .Render()

<script>
    function onBoostStateChanged(args) {
        console.log(args.series.name, args.isBoosted, args.reason);
    }
    function onBoostFallback(args) {
        console.log(args.reason, args.message);
    }
</script>
```

## Boostable Series

| Group | Series |
|-------|--------|
| Line | Line, StepLine, Spline, MultiColoredLine |
| Area | Area, StepArea, SplineArea, MultiColoredArea |
| Column and bar | Column, Bar, Histogram, Waterfall, Pareto |
| Scatter and bubble | Scatter, Bubble |
| Range | RangeColumn, RangeArea, RangeStepArea, SplineRangeArea, Hilo |
| Financial | Candle, HiloOpenClose |
| Stacking | StackingColumn, StackingColumn100, StackingBar, StackingBar100, StackingArea, StackingArea100, StackingStepArea, StackingLine, StackingLine100 |


## Features That Stay on SVG

These series stay in SVG even when the threshold is met:

- Trendlines and technical indicators
- Stock charts
- `EnableCanvas` set to `true`
- PolarRadar charts
- `PointColorMapping`
- Visible marker data labels
- `ShowNormalDistribution`
- Category, datetime-category and logarithmic x-axes
- Non-Double y-axes
- Some drag and error-bar cases

## Level of Detail

Level of detail applies only to Line series that meet all of these:

- X values are sorted
- No gaps in the data
- At least 20,000 rows

## Interaction and Export

Hover, tooltip, crosshair, selection, highlight, legend selection and point drag work on boosted series. Export and print include the WebGL snapshot.

## Fallback

When WebGL is missing or the context is lost, the chart draws with SVG and stays usable. Use `BoostFallback` to learn the reason and show a message if needed.

## Common Mistakes

- Injecting nothing and expecting WebGL to run.
- Setting `Enable` without injecting the module.
- Expecting trendlines or stock charts to be boosted.
- Setting `BoostThreshold` to `0` and expecting boost. `0` turns it off for that series.
- Relying on the Razor builder names before confirming the wrapper exposes them.
