# Chart Smart Labels Reference (ASP.NET MVC)

This reference covers the settings, placement rules and series support for Smart Labels. For the overview and Quick Start, read the SKILL.md in the parent folder.

> Builder names in the examples follow the component property names. Confirm the exact Razor builder names for your package version (see the Notes in SKILL.md).

## Contents

- [Enable Smart Labels](#enable-smart-labels)
- [Intersect Actions](#intersect-actions)
- [Smart Label Settings](#smart-label-settings)
- [Placement Rules](#placement-rules)
- [Range Series](#range-series)
- [Supported Series](#supported-series)
- [Dynamic Data](#dynamic-data)

## Enable Smart Labels

`EnableSmartLabels` is a chart level setting. The default is `false`.

```cshtml
@Html.EJS().Chart("chart")
    .EnableSmartLabels(true)
    .Series(series => series
        .DataSource(ViewBag.DataSource)
        .XName("X").YName("Y")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
        .Marker(m => m.DataLabel(label => label
            .Visible(true)
            .LabelIntersectAction("Hide")))
        .Add())
    .Render()
```

## Intersect Actions

Set `LabelIntersectAction` on the series data label, which is `series.marker.dataLabel` in the component source.

| Value | Behaviour |
|-------|-----------|
| `None` | Default. No collision handling |
| `Hide` | Hides a label that collides |
| `Trim` | Trims the label text to fit |
| `RelocateVertically` | Moves the label up or down to a free spot |
| `RelocateHorizontally` | Moves the label left or right to a free spot |

## Smart Label Settings

Set these on `Marker.DataLabel.SmartLabelSettings`.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `Background` | string | `null` | Label background colour. A value makes the label a shape |
| `Border` | color, width | width `1` | Border of the label shape |
| `ConnectorLineStyle` | color, width, dashArray | — | Connector line style. Set colour `transparent` or width `0` to hide the connector |
| `PointerShape` | string | `Arrow` | `Arrow` or `None` |
| `Offset` | number, 0 to 1 | `0.5` | Used by `RelocateVertically` only |
| `SeriesOverlapAction` | string | `None` | `Hide` hides a label that overlaps any series element. The point's own column or bar is excluded |

Example:

```cshtml
.Marker(m => m.DataLabel(label => label
    .Visible(true)
    .LabelIntersectAction("RelocateVertically")
    .SmartLabelSettings(sl => sl
        .Background("#ffffff")
        .Border(b => b.Color("#888888").Width(1))
        .ConnectorLineStyle(c => c.Color("#888888").Width(1))
        .PointerShape("Arrow")
        .Offset(0.5)
        .SeriesOverlapAction("Hide"))))
```

## Placement Rules

1. The label keeps its default position when that position is free.
2. Otherwise the engine searches these positions in order, with growing offsets: Top, Bottom, Left, Right, Outer, Inner.
3. A relocated label gets a connector line when the gap between the label and its point is more than 12 px.
4. A label with a background or border colour is drawn as a shape with 4 px of padding.
5. A label with no free position is not drawn.

## Range Series

For `RangeArea`, `SplineRangeArea`, `RangeStepArea` and `RangeColumn`:

- The upper label is placed above the range.
- The lower label is placed below the range.
- On an inverted axis the two sides swap.

## Supported Series

| Supported | Not supported |
|-----------|---------------|
| Cartesian series (Line, Spline, Column, Bar, Area, Range types, Scatter, Bubble and others) | `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100` (they keep the regular stacking path) |
| | PolarRadar charts |

Pie, funnel and pyramid charts have their own `EnableSmartLabels` setting (default `true`). That setting is out of scope here.

## Dynamic Data

`addPoint`, `removePoint` and `setData` re-place pending labels after the redraw, so labels stay collision free after data changes.

## Common Mistakes

- Setting `LabelIntersectAction` but leaving `EnableSmartLabels` at `false`.
- Expecting `Offset` to change horizontal relocation. It does not.
- Expecting Smart Labels on stacking column or bar series. They keep the regular stacking path.
- Hiding connectors by setting only the opacity. Use a `transparent` colour or width `0`.
