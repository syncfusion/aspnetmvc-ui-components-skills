# Axis Break in ASP.NET MVC Charts

Axis breaks collapse an unused or large empty range on an axis into a small visual gap. Use them when a few values are much larger than the rest, so smaller values stay readable on the same chart.

## Table of Contents

- [Helper Methods and Properties](#helper-methods-and-properties)
- [Basic Configuration](#basic-configuration)
- [Break Line Types](#break-line-types)
- [Appearance Customization](#appearance-customization)
- [Repeating Axis Breaks](#repeating-axis-breaks)
- [Best Practices](#best-practices)
- [Common Issues](#common-issues)

## Helper Methods and Properties

Configure breaks with the `Breaks` method on an axis builder such as `PrimaryYAxis` or `PrimaryXAxis`. Call `.Add()` at the end of each break.

| Method | Type | Default | Description |
|---|---|---|---|
| `Enable` | bool | `false` | Enables the break. When `false`, the range stays on the axis. |
| `Start` | value | `null` | Start of the hidden range. |
| `End` | value | `null` | End of the hidden range. Must be greater than `Start`. |
| `Gap` | double | `10` | Width in pixels of the gap between the two axis segments. `0` joins the segments with only the marker lines. |
| `LineType` | `AxisBreakLineType` | `Wave` | Shape of the marker lines: `Wave`, `ZigZag`, `Curve`, or `None`. |
| `Amplitude` | double | `4` | Height in pixels of a wave or zigzag. |
| `Frequency` | double | `null` | Number of waves or zigzag peaks across the plot area. When `null`, one cycle per 20 px is used. |
| `Fill` | string | `null` | Fill color of the gap, as a hex or rgba CSS color string. `null` or transparent removes the gap; when set, the fill is drawn above the series at `Opacity`. |
| `Opacity` | double | `0.9` | Opacity of the gap fill. Applies only when `Fill` is set. |
| `Border` | `ChartBorder` | `null` | Color and width of the marker lines. |
| `IsRepeat` | bool | `false` | Repeats the break at a fixed interval. |
| `RepeatEvery` | value | `null` | Interval between repeats in axis units. |
| `RepeatUntil` | value | `null` | Value up to which the break repeats. |

## Basic Configuration

Set `Enable`, `Start`, `End`, and `Gap`.

**Index.cshtml**

```cshtml
@Html.EJS().Chart("container").Title("Axis Break").Series(series =>
{
    series.Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column).
        XName("month").
        YName("sales").
        DataSource(ViewBag.dataSource).
        Fill("#4F46E5").
        Name("Sales").Add();
}).
PrimaryXAxis(px => px.ValueType(Syncfusion.EJ2.Charts.ValueType.Category).Title("Month")).
PrimaryYAxis(py => py.Title("Sales").Minimum(0).Maximum(150).Interval(20).Breaks(br => { br.Enable(true).Start(40).End(80).Gap(12).Add(); })).
LegendSettings(lg => lg.Visible(false)).
Tooltip(tt => tt.Enable(true)).
Render()
```

**HomeController.cs**

```csharp
public ActionResult Index()
{
    List<SalesData> chartData = new List<SalesData>
    {
        new SalesData { month = "Jan", sales = 20 },
        new SalesData { month = "Feb", sales = 35 },
        new SalesData { month = "Mar", sales = 90 },
        new SalesData { month = "Apr", sales = 110 },
        new SalesData { month = "May", sales = 130 },
        new SalesData { month = "Jun", sales = 145 }
    };
    ViewBag.dataSource = chartData;
    return View();
}
public class SalesData
{
    public string month;
    public double sales;
}
```

The remaining examples show only the changed `PrimaryYAxis` call or controller code; the rest of the view and `SalesData` stay the same.

## Break Line Types

Use `LineType`, `Amplitude`, and `Frequency` to shape the marker lines.

```cshtml
PrimaryYAxis(py => py.Title("Sales").Minimum(0).Maximum(150).Interval(20).Breaks(br => { br.Enable(true).Start(40).End(80).Gap(12).LineType(Syncfusion.EJ2.Charts.AxisBreakLineType.ZigZag).Amplitude(6).Frequency(10).Add(); })).
```

## Appearance Customization

Use `Fill`, `Opacity`, and `Border`. `Border` takes a `ChartBorder` passed from the controller through `ViewBag`.

**Index.cshtml**

```cshtml
PrimaryYAxis(py => py.Title("Sales").Minimum(0).Maximum(150).Interval(20).Breaks(br => { br.Enable(true).Start(40).End(80).Gap(12).LineType(Syncfusion.EJ2.Charts.AxisBreakLineType.Wave).Fill("#FCE7F3").Opacity(0.9).Border(ViewBag.border).Add(); })).
```

**HomeController.cs** (add after `ViewBag.dataSource = chartData;`)

```csharp
ChartBorder border = new ChartBorder();
border.Color = "#FF4081";
border.Width = 2;
ViewBag.border = border;
```

## Repeating Axis Breaks

Use `IsRepeat`, `RepeatEvery`, and `RepeatUntil` to repeat a break at a fixed interval. The example hides 30–40, 70–80, 110–120, and so on up to `RepeatUntil`.

```cshtml
PrimaryYAxis(py => py.Title("Sales").Minimum(0).Maximum(150).Interval(20).Breaks(br => { br.Enable(true).Start(30).End(40).Gap(8).IsRepeat(true).RepeatEvery(40).RepeatUntil(120).Add(); })).
```

## Best Practices

- Always call `Enable(true)`; the default is `false`.
- Keep `End` greater than `Start`, and keep the range inside the axis `Minimum` and `Maximum`.
- Set `Fill` when readers should still see the content behind the gap; leave it unset to cut the range out cleanly.
- Pass a `ChartBorder` with an explicit `Color` when the theme's axis line color has low contrast with the `Fill`.
- Break only ranges that hold no data points, so no values are hidden.

## Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| No break appears | `Enable` is `false`, or `Start`/`End` is not set | Call `Enable(true)` with `Start` and `End`. |
| Break is not rendered at all | `.Add()` is missing at the end of the `Breaks` lambda | End the chain with `.Add()`. |
| Border is not applied | `ViewBag.border` is not set in the controller | Create a `ChartBorder` and assign it to `ViewBag.border`. |
| Repeats do not appear | `IsRepeat` is `false` or `RepeatEvery` is not set | Set both. |

## See Also

- [Axes Configuration](axes-configuration.md)
