# DOM Virtualization in ASP.NET MVC Tree Grid

## Table of Contents
- [Overview](#overview)
- [Enable DOM Virtualization](#enable-dom-virtualization)
- [DOM Virtualization Settings](#dom-virtualization-settings)
- [Row Virtualization](#row-virtualization)
- [Viewport Buffer](#viewport-buffer)
- [Row Height](#row-height)
- [Limit Maximum Rendered Rows](#limit-maximum-rendered-rows)
- [Scroll Event Throttling](#scroll-event-throttling)
- [Virtual Scroll Mode](#virtual-scroll-mode)
- [Detail Template Support](#detail-template-support)
- [Browser Support and Massive Row Counts](#browser-support-and-massive-row-counts)
- [Performance Best Practices](#performance-best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

DOM virtualization renders only the rows in the viewport, plus a buffer of rows above and below. The Tree Grid handles datasets from thousands to millions of rows this way.

Without virtualization, every row and column is in the DOM. For 100,000 rows and 50 columns, that is 5 million DOM elements. Browsers also limit the height of a DOM element, so the number of rows that can be displayed at once is capped. With virtualization, memory and processing stay about the same whatever the dataset size, because only the viewport and buffer rows are rendered.

## Enable DOM Virtualization

Set `EnableDomVirtualization(true)`. Set a fixed `Height`. The height is required, because the Tree Grid uses the viewport height to work out how many rows are visible.

```cshtml
@(Html.EJS().TreeGrid("TreeGrid")
    .EnableDomVirtualization(true)
    .Height(500)
    .ChildMapping("subtasks")
    .DataSource(ViewBag.data)
    .Columns(columns =>
    {
        columns.Field("taskID").HeaderText("Task ID").Width(100).Add();
        columns.Field("taskName").HeaderText("Task Name").Width(150).Add();
    })
    .Render())
```

## DOM Virtualization Settings

`DomVirtualizationSettings` configures the behaviour. All settings are optional.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `VirtualDomType` | string | `Row` | Virtualization dimension. Only `Row` is supported. |
| `RowBuffer` | number | `5` | Extra rows to render above and below the viewport |
| `ScrollThrottle` | number | `0` | Scroll event debounce, in milliseconds |
| `MaxPoolSize` | number | `500` | Maximum number of DOM rows rendered at once |
| `AutoRowHeight` | boolean | `false` | Measures each row's height. Use for variable-height rows with column templates or text wrap. |

```cshtml
.DomVirtualizationSettings(ds => ds.RowBuffer(20))
```

## Row Virtualization

Row virtualization renders only the rows in the viewport, plus the buffer rows. All columns stay in the DOM. Column headers stay visible, and horizontal scrolling needs no column hiding.

Use row virtualization for datasets with 10,000 or more rows and fewer than 30 columns.

The example below uses a `ClipMode`, filtering, sorting, an Excel filter, custom column templates and a parent-child mapping:

```cshtml
@(Html.EJS().TreeGrid("TreeGrid")
    .DataSource((IEnumerable<object>)ViewData["datasource"])
    .Height(400)
    .RowHeight(50)
    .AllowFiltering(true)
    .AllowSorting(true)
    .ClipMode(ClipMode.EllipsisWithTooltip)
    .IdMapping("ItemID")
    .ParentIdMapping("ParentItemID")
    .EnableDomVirtualization(true)
    .PageSettings(p => p.PageSize(100))
    .TreeColumnIndex(2)
    .FilterSettings(fs => fs.Type(Syncfusion.EJ2.TreeGrid.FilterType.Excel))
    .Columns(col =>
    {
        col.Field("ItemID").HeaderText("ID").Width(110).TextAlign(TextAlign.Right).IsPrimaryKey(true).Visible(true).Add();
        col.Field("ParentItemID").HeaderText("Parent ID").Width(110).TextAlign(TextAlign.Right).Visible(false).Add();
        col.Field("ItemName").HeaderText("Inventory Name").Width(320).Add();
        col.Field("ItemType").HeaderText("Type").Width(120).Visible(false).Add();
        col.Field("Category").HeaderText("Category").Width(200).Add();
        col.Field("Region").HeaderText("Location").Width(200).Template("#regionTemplate").Add();
        col.Field("Supplier").HeaderText("Supplier").Width(240).Add();
        col.Field("StockStatus").HeaderText("Stock Status").Width(180).Template("#statusTemplate").Add();
        col.Field("Quantity").HeaderText("Quantity").Width(120).TextAlign(TextAlign.Right).EditType("numericedit").Add();
        col.Field("UnitPrice").HeaderText("Unit Price").Width(130).TextAlign(TextAlign.Right).Format("C2").EditType("numericedit").Add();
    })
    .Render())
```

The templates use `text/x-template` script blocks, such as `#statusTemplate` and `#regionTemplate`. Their helper functions and CSS are in the source page. They are not needed for virtualization itself.

## Viewport Buffer

`RowBuffer` sets how many extra rows render beyond the viewport. The default is `5`.

```cshtml
.DomVirtualizationSettings(ds => ds.RowBuffer(20))
```

Buffer size trade-offs:
- Larger buffers (5 to 10) reduce visible gaps during fast scrolling, but add DOM nodes and memory.
- Smaller buffers (2 to 3) reduce DOM nodes, but may show gaps during very fast scrolling.

Start with the default and adjust for scroll speed and device limits.

## Row Height

Row height affects how virtualization performs.

### Static Row Height

`RowHeight` sets one height for all rows. The Tree Grid calculates virtualization positions at once, with no measurement. This is the best choice for large datasets.

### Dynamic Row Height

Virtualization also supports variable row heights. The Tree Grid measures only the visible and buffer rows, not the whole dataset. Use this for templates or custom height logic.

- `AutoRowHeight(true)`: measures each visible row after it renders. Use it when column templates or text wrap give rows different heights.
- `SetRowHeight("setRowHeight")`: a callback that returns the height for each row.

```cshtml
@(Html.EJS().TreeGrid("TreeGrid")
    .EnableDomVirtualization(true)
    .SetRowHeight("setRowHeight")
    .Height(500)
    .DataSource(ViewBag.data)
    .Render())

<script>
    function setRowHeight(row) {
        return row.data.Priority === 'High' ? 80 : 40;
    }
</script>
```

With lazy height calculation, these effects can happen while scrolling:
- The scroll range changes as new rows are measured. The scroll thumb can lag or jump.
- When a scroll reveals rows that were not measured, rows below can shift down.
- Scroll speed can vary when row heights differ a lot.

These effects follow from measuring heights as rows enter the DOM. They are a trade-off for large datasets with complex templates.

## Limit Maximum Rendered Rows

`MaxPoolSize` caps the number of DOM rows rendered at once. The default is `500`. Buffer rows are capped at this value too.

Keep the default for good performance. Values above `1000` raise memory use. Raise the value only for tall viewports on fast devices.

## Scroll Event Throttling

`ScrollThrottle` sets the debounce delay for scroll events, in milliseconds. The default is `0`, which handles scroll events at once.

- Keep `0` for local data with DOM virtualization.
- For virtual scroll mode (`EnableVirtualization(true)`) on a slow network, use `300`.

## Virtual Scroll Mode

Virtual scroll mode loads data from the server as the user scrolls. It calculates every row position without rendering the rows first, then loads only the visible rows. Use it for datasets larger than the browser's DOM height limit, or when you use server-side paging.

```cshtml
@(Html.EJS().TreeGrid("TreeGrid")
    .EnableVirtualization(true)
    .PageSettings(p => p.PageSize(50))
    .Height(500)
    /* other settings */
    .Render())
```

### Request Size

`PageSettings.PageSize` sets how many rows each scroll request fetches.

- Faster networks: 100 or more rows per request.
- Slower networks: 25 to 50 rows per request, to reduce server load and timeouts.

## Detail Template Support

Set `DetailTemplateHeight` in pixels when you use a detail template with DOM virtualization. The Tree Grid needs this height to calculate scroll positions and decide which rows to render.

## Browser Support and Massive Row Counts

Each browser limits the height of a DOM element. These are the approximate limits from the source:

| Browser | Max div height | Max rows at 100 px |
|---------|----------------|--------------------|
| Chrome 120+ | ~32,000,000 px | ~320,000 |
| Firefox 121+ | ~32,000,000 px | ~320,000 |
| Safari 17+ | ~16,000,000 px | ~160,000 |
| Edge 120+ | ~32,000,000 px | ~320,000 |

For datasets above these limits, the Tree Grid maps logical row positions to screen positions with row offset calculations. The source says this supports 500,000 rows or more, while memory stays constant.

Configure a massive dataset (100,000 rows or more) with a small `RowBuffer`, to keep the DOM small.

Constraints with massive datasets:
- **Scroll speed:** the apparent scroll speed rises. For example, 1,000,000 rows fit into the available browser height, so the view moves faster per pixel of scrolling.
- **Scroll thumb:** the thumb shows the logical row position, not the screen position.
- **Pagination:** for datasets far above browser limits, combine virtualization with paging, or load data in steps from the server.

## Performance Best Practices

- Enable DOM row virtualization for datasets of 1,000 rows or more.
- Use a larger buffer (8 to 10) with local data for smoother scrolling. Use a smaller buffer (2 to 3) on memory-limited devices.
- Use a fixed `RowHeight` for very large datasets. It avoids measurement overhead.
- Avoid `AutoRowHeight` with 100,000 rows or more. Keep column templates simple, with plain text or light inline elements.

## Troubleshooting

**Blank rows or gaps appear while scrolling**
- Cause: the buffer is too small for the scroll pattern.
- Fix: set `RowBuffer` to 8 to 10.

**The Tree Grid freezes or stops responding**
- Cause: the buffer is too large, so too many DOM nodes render.
- Fix: for datasets above 100,000 rows, set `RowBuffer` to 2 to 3.

**The scrollbar position looks wrong or jumps**
- Cause: row heights are inconsistent, or dynamic height logic conflicts with virtualization.
- Fix: use a fixed `RowHeight`, or a `SetRowHeight` callback that returns the same value for the same row data.

**Memory grows during long scrolling sessions**
- Cause: the buffer is too large.
- Fix: set `RowBuffer` to 2 to 3 for very large datasets.

**Rows are blank or misaligned after sorting or filtering**
- Cause: the virtualization state is out of step with the data.
- Fix: call the `refresh` method after the data changes.
