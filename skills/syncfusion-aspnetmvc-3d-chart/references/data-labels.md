# Data Labels Configuration

## Table of Contents
- [Overview](#overview)
- [Enabling Data Labels](#enabling-data-labels)
- [Label Positioning](#label-positioning)
- [Label Formatting](#label-formatting)
- [Advanced Customization](#advanced-customization)
- [Handling Overlapping Data Labels](#handling-overlapping-data-labels)
- [Common Use Cases](#common-use-cases)

## Overview

Data labels display values directly on chart data points, making it easy to read exact values without referencing axes. They're particularly useful for:

- Column and bar charts (value visibility)
- Small datasets (clear value display)
- Presentations and reports (professional appearance)
- Comparative analysis (quick value comparison)

## Enabling Data Labels

### Basic Data Labels

Display values on all data points:

```csharp
@Html.EJS().Chart3D("container")
    .Series(series =>
    {
        series.DataSource((IEnumerable<object>)Model)
            .XName("Month")
            .YName("Sales")
            .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
            .DataLabel(label =>
            {
                label.Visible(true);
            })
            .Add();
    })
    .Render()
```

### Disable Data Labels

Hide data labels for cleaner appearance:

```csharp
.DataLabel(label =>
{
    label.Visible(false);
})
```

## Label Positioning

Control where labels appear relative to data points.

### Positioning Options

```csharp
// Top position (above bars/columns)
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Top);
})

// Bottom position
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Bottom);
})

// Middle position (center of bars)
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Middle);
})

// Outer position (outside of bars)
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Outer);
})
```

### Positioning Examples

**Column Chart - Top Position:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Top);
})
// Values appear above each column
```

**Bar Chart - Outer Position:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Outer);
})
// Values appear to the right of each bar
```

**Stacked Chart - Middle Position:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Middle);
})
// Values appear in center of each stacked segment
```

## Label Formatting

Format how data is displayed in labels.

### Format Strings

Use format strings to customize label content:

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    // Display raw value
    label.Format("{point.y}");
})

.DataLabel(label =>
{
    label.Visible(true);
    // Currency format
    label.Format("${point.y}");
})

.DataLabel(label =>
{
    label.Visible(true);
    // Percentage format
    label.Format("{point.y}%");
})

.DataLabel(label =>
{
    label.Visible(true);
    // Two decimal places
    label.Format("{point.y:.##}");
})

.DataLabel(label =>
{
    label.Visible(true);
    // Thousands separator
    label.Format("{point.y:n0}");
})
```

### Label Content Examples

**Simple Value:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Format("{point.y}");
})
// Output: 1500
```

**Currency:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Format("${point.y}K");
})
// Output: $150K
```

**With Category:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Format("{point.x}: {point.y}");
})
// Output: January: 15000
```

**Custom Text:**

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Format("Sales: ${point.y}");
})
// Output: Sales: $15000
```

## Advanced Customization

### Label Styling

Control label appearance:

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.FontSize("12px");
    label.FontFamily("Arial");
    label.FontWeight("bold");
    label.Color("#333333");
})
```

### Label Border

Add border to labels:

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Border(border =>
    {
        border.Color("#000000");
        border.Width(1);
    });
})
```

### Label Background

Add background color to labels:

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Fill("#ffffff");
    label.Opacity(0.8);
})
```

### Label Angle

Rotate labels:

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Angle(45);
})
```

### Complete Customization Example

```csharp
.DataLabel(label =>
{
    label.Visible(true);
    label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Top);
    label.Format("${point.y}K");
    label.FontSize("11px");
    label.FontFamily("Arial");
    label.FontWeight("bold");
    label.Color("#0078d4");
    label.Fill("#f0f0f0");
    label.Border(border =>
    {
        border.Color("#0078d4");
        border.Width(1);
    });
    label.Margin(margin =>
    {
        margin.Left(5);
        margin.Right(5);
        margin.Top(5);
        margin.Bottom(5);
    });
})
```

## Handling Overlapping Data Labels

Use the `labelIntersectAction` property to specify how overlapping data labels are handled.

The following options are available:

- `None`: Displays all data labels without changing their positions, even when they overlap.
- `RelocateVertically`: Relocates overlapping data labels vertically.
- `RelocateHorizontally`: Relocates overlapping data labels horizontally.

The `RelocateVertically` and `RelocateHorizontally` options enable the Smart Data Label feature and are supported only for the `StackingColumn` and `StackingBar` series. These options improve readability by relocating overlapping data labels and connecting them to their corresponding data points using connector lines.

Use the `smartLabelSettings` property to customize the appearance and position of relocated data labels. The following settings are available:

- `background`: Specifies the background color of the relocated data label.
- `pointerShape`: Specifies the pointer shape of the relocated data label.
- `border`: Customizes the color, width, and dash array of the relocated data label border.
- `connectorLineStyle`: Customizes the color and width of the connector line.
- `offset`: Specifies the distance by which the data label is relocated. This property is applicable only when `labelIntersectAction` is set to `RelocateVertically`.

The following example demonstrates how to relocate overlapping data labels vertically in a stacking column 3D Chart:

```cshtml
@(Html.EJS().Chart3D("container")
    .Title("Quarterly Sales")
    .Height("260px")
    .PrimaryXAxis(axis => axis
        .ValueType(Syncfusion.EJ2.Charts.ValueType.Category)
        .Title("Quarter"))
    .PrimaryYAxis(axis => axis
        .Title("Sales")
        .Minimum(0)
        .Maximum(8)
        .Interval(1))
    .Series(series =>
    {
        series.DataSource(ViewBag.ChartData)
            .Type(Syncfusion.EJ2.Charts.Chart3DSeriesType.StackingColumn)
            .XName("Quarter")
            .YName("ProductA")
            .Name("Product A")
            .DataLabel(label => label
                .Visible(true)
                .Position(Syncfusion.EJ2.Charts.Chart3DDataLabelPosition.Middle)
                .Format("Value: {value}")
                .Font(font => font.Size("14px"))
                .LabelIntersectAction("RelocateVertically")
                .SmartLabelSettings(settings => settings
                    .Background("#ffffff")
                    .PointerShape("Arrow")
                    .Border(border => border
                        .Color("#808080")
                        .Width(1)
                        .DashArray("2,2"))
                    .ConnectorLineStyle(line => line
                        .Color("#808080")
                        .Width(1))
                    .Offset(10)))
            .Add();
        series.DataSource(ViewBag.ChartData)
            .Type(Syncfusion.EJ2.Charts.Chart3DSeriesType.StackingColumn)
            .XName("Quarter")
            .YName("ProductB")
            .Name("Product B")
            .DataLabel(label => label
                .Visible(true)
                .Position(Syncfusion.EJ2.Charts.Chart3DDataLabelPosition.Middle)
                .Format("Value: {value}")
                .Font(font => font.Size("14px"))
                .LabelIntersectAction("RelocateVertically")
                .SmartLabelSettings(settings => settings
                    .Background("#ffffff")
                    .PointerShape("Arrow")
                    .Border(border => border
                        .Color("#808080")
                        .Width(1)
                        .DashArray("2,2"))
                    .ConnectorLineStyle(line => line
                        .Color("#808080")
                        .Width(1))
                    .Offset(10)))
            .Add();
        series.DataSource(ViewBag.ChartData)
            .Type(Syncfusion.EJ2.Charts.Chart3DSeriesType.StackingColumn)
            .XName("Quarter")
            .YName("ProductC")
            .Name("Product C")
            .DataLabel(label => label
                .Visible(true)
                .Position(Syncfusion.EJ2.Charts.Chart3DDataLabelPosition.Middle)
                .Format("Value: {value}")
                .Font(font => font.Size("14px"))
                .LabelIntersectAction("RelocateVertically")
                .SmartLabelSettings(settings => settings
                    .Background("#ffffff")
                    .PointerShape("Arrow")
                    .Border(border => border
                        .Color("#808080")
                        .Width(1)
                        .DashArray("2,2"))
                    .ConnectorLineStyle(line => line
                        .Color("#808080")
                        .Width(1))
                    .Offset(10)))
            .Add();
        series.DataSource(ViewBag.ChartData)
            .Type(Syncfusion.EJ2.Charts.Chart3DSeriesType.StackingColumn)
            .XName("Quarter")
            .YName("ProductD")
            .Name("Product D")
            .DataLabel(label => label
                .Visible(true)
                .Position(Syncfusion.EJ2.Charts.Chart3DDataLabelPosition.Middle)
                .Format("Value: {value}")
                .Font(font => font.Size("14px"))
                .LabelIntersectAction("RelocateVertically")
                .SmartLabelSettings(settings => settings
                    .Background("#ffffff")
                    .PointerShape("Arrow")
                    .Border(border => border
                        .Color("#808080")
                        .Width(1)
                        .DashArray("2,2"))
                    .ConnectorLineStyle(line => line
                        .Color("#808080")
                        .Width(1))
                    .Offset(10)))
            .Add();
    })
    .Render())
```

Use the following controller data:

```csharp
public ActionResult Index()
{
    List<ChartData> chartData = new List<ChartData>
    {
        new ChartData { Quarter = "Q1", ProductA = 1.1, ProductB = 1.2, ProductC = 1.1, ProductD = 1.2 },
        new ChartData { Quarter = "Q2", ProductA = 1.2, ProductB = 1.1, ProductC = 1.2, ProductD = 1.1 },
        new ChartData { Quarter = "Q3", ProductA = 1.1, ProductB = 1.1, ProductC = 1.2, ProductD = 1.2 },
        new ChartData { Quarter = "Q4", ProductA = 1.2, ProductB = 1.2, ProductC = 1.1, ProductD = 1.1 }
    };
    ViewBag.ChartData = chartData;
    return View();
}

public class ChartData
{
    public string Quarter { get; set; }
    public double ProductA { get; set; }
    public double ProductB { get; set; }
    public double ProductC { get; set; }
    public double ProductD { get; set; }
}
```

To relocate overlapping data labels horizontally, set `labelIntersectAction` to `RelocateHorizontally` and omit `offset`:

```csharp
.DataLabel(label => label
    .Visible(true)
    .Position(Syncfusion.EJ2.Charts.Chart3DDataLabelPosition.Middle)
    .LabelIntersectAction("RelocateHorizontally")
    .SmartLabelSettings(settings => settings
        .Background("#ffffff")
        .PointerShape("Arrow")
        .Border(border => border
            .Color("#808080")
            .Width(1)
            .DashArray("2,2"))
        .ConnectorLineStyle(line => line
            .Color("#808080")
            .Width(1))))
```

> **Note:** Smart data labels are supported only for the `StackingColumn` and `StackingBar` series. The `offset` property is applicable only when `labelIntersectAction` is set to `RelocateVertically`.

## Common Use Cases

### Use Case 1: Sales Chart with Currency Labels

```csharp
.Series(series =>
{
    series.DataSource((IEnumerable<object>)Model)
        .XName("Region")
        .YName("Revenue")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
        .DataLabel(label =>
        {
            label.Visible(true);
            label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Top);
            label.Format("${point.y}M");
            label.FontWeight("bold");
            label.FontSize("12px");
        })
        .Add();
})
```

### Use Case 2: Percentage Distribution

```csharp
.Series(series =>
{
    series.DataSource((IEnumerable<object>)Model)
        .XName("Category")
        .YName("Percentage")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Column)
        .DataLabel(label =>
        {
            label.Visible(true);
            label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Middle);
            label.Format("{point.y}%");
            label.Color("#ffffff");
            label.FontWeight("bold");
        })
        .Add();
})
```

### Use Case 3: Stacked Chart with Inner Labels

```csharp
.Series(series =>
{
    series.DataSource((IEnumerable<object>)Model)
        .XName("Quarter")
        .YName("Product1")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.StackingColumn)
        .DataLabel(label =>
        {
            label.Visible(true);
            label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Middle);
            label.Format("{point.y}");
            label.Color("#ffffff");
        })
        .Add();
    
    series.DataSource((IEnumerable<object>)Model)
        .XName("Quarter")
        .YName("Product2")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.StackingColumn)
        .DataLabel(label =>
        {
            label.Visible(true);
            label.Position(Syncfusion.EJ2.Charts.ChartDataLabelPosition.Middle);
            label.Format("{point.y}");
            label.Color("#ffffff");
        })
        .Add();
})
```

### Use Case 4: Time Series with Date Labels

```csharp
.Series(series =>
{
    series.DataSource((IEnumerable<object>)Model)
        .XName("Date")
        .YName("Value")
        .Type(Syncfusion.EJ2.Charts.ChartSeriesType.Line)
        .DataLabel(label =>
        {
            label.Visible(true);
            label.Format("{point.y}");
        })
        .Add();
})
```

## Best Practices for Data Labels

1. **Readability**: Ensure labels don't overlap
2. **Positioning**: Use appropriate positions (Top for columns, Outer for bars)
3. **Formatting**: Use clear, concise format strings
4. **Styling**: Match label style to chart theme
5. **Performance**: Consider disabling labels for large datasets
6. **Clarity**: Include units (K, M, $, %, etc.) in format

Data labels significantly improve chart usability when implemented thoughtfully and appropriately for your data type and visualization purpose.
