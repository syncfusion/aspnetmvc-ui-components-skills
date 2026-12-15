# DOM Virtualization in ASP.NET MVC Grid

## Table of Contents
- [Rules](#rules)
- [What is DOM Virtualization](#what-is-dom-virtualization)
- [When to Use](#when-to-use)
- [Quick Start](#quick-start)
- [Basic Setup](#basic-setup)
- [Configuration](#configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Rules

> ⚠️ **Fixed Height Required** — You must set a fixed `Height` on the Grid. Virtualization cannot work without knowing the viewport size.

> ℹ️ **Paging & Scrolling** — `EnableDomVirtualization(true)` can be combined with `AllowPaging()`, `EnableVirtualization()`, or `EnableInfiniteScrolling()` to keep only viewport-visible rows in the DOM.

## What is DOM Virtualization

Only show rows the user can see right now. Hide all other rows.

Instead of creating 100,000 HTML elements for 100,000 rows, virtualization only creates elements for rows visible on screen (~30-50 rows). When the user scrolls, the Grid removes old rows and adds new ones.

**Without virtualization:**
- 100,000 rows = 100,000 DOM elements
- Browser must render all of them
- Slow and uses lots of memory

**With virtualization:**
- 100,000 rows = only ~50 DOM elements at a time
- Browser renders only visible rows
- Fast scrolling and less memory used

## When to Use

**Use virtualization when:**
- ✅ You have 1,000+ rows of data
- ✅ All data is already loaded in memory (not fetched from server)
- ✅ User needs to scroll through data quickly

## Quick Start

The simplest way to enable virtualization:
```cshtml
@Html.EJS().Grid("Grid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .Height("500")
    .Columns(col =>
    {
        col.Field("EmployeeID").HeaderText("ID").Width("80").Add();
        col.Field("Name").HeaderText("Name").Width("150").Add();
    })
    .Render()
```

**Two required steps:**
1. Set `Height(500)` - Grid needs a fixed height to know how many rows to show
2. Add `EnableDomVirtualization(true)` - Turns on virtualization

## Basic Setup

### Simple Example with 100,000 Rows
```cs
public ActionResult Index()
{
    var data = Enumerable.Range(1, 100000).Select(i => new
    {
        id = i,
        name = "Employee " + i,
        salary = new Random().Next(100000)
    }).ToList();

    ViewBag.Data = data;
    return View();
}
```

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .Height("600")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

## Configuration

### Basic Setup (Works for Most Cases)

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .Height("600")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

### Faster: Add Fixed Row Height

For best performance with large datasets, set all rows to the same height:

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .Height("600")
    .RowHeight("40")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

**Why fixed height is faster:** Grid doesn't need to calculate row heights while scrolling.

### Custom: Adjust Buffer Size

Buffer = extra rows rendered above/below visible area (default is 5)

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .DomVirtualizationSettings(domVirtual => domVirtual.RowBuffer(10))
    .Height("600")
    .RowHeight("40")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

**When to adjust buffer:**
- **Increase (10-15):** Smoother scrolling on slow devices (uses more memory)
- **Decrease (2-3):** Save memory on devices with limited RAM

## Common Settings

| Setting | What It Does | Example | Notes |
|---------|-------------|---------|-------|
| `Height` | Viewport height | `Height("600")` | **Required** - must be in pixels |
| `EnableDomVirtualization` | Turn on virtualization | `true` | **Required** |
| `EnableVirtualMaskRow` | Show mask rows while scrolling | `true` | Improves perceived loading |
| `RowHeight` | Row height in pixels | `RowHeight("40")` | Use fixed height for best performance |
| `DomVirtualizationSettings` | Configure buffer, auto height, and DOM type | `DomVirtualizationSettings(d => d.RowBuffer(6).AutoRowHeight(true).VirtualDomType("Row"))` | Default `RowBuffer` is `5` |

## Troubleshooting

### Problem: Scrolling feels choppy/laggy

**Causes & Solutions:**
1. **Complex column templates** → Simplify them (remove heavy components)
2. **Row height not fixed** → Use `RowHeight("40")`
3. **Buffer too small** → Increase `RowBuffer(8)`

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .DomVirtualizationSettings(domVirtual => domVirtual.RowBuffer(10))
    .Height("600")
    .RowHeight("40")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

### Problem: Seeing white gaps when scrolling fast

**Cause:** Buffer size too small

**Solution:**

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .DomVirtualizationSettings(domVirtual => domVirtual.RowBuffer(10))
    .Height("500")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

### Problem: Virtualization not working

**Cause:** Missing fixed height

**Solution:**
```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .Height("600")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```

### Problem: Grid is too slow with 100,000+ rows

**Solutions (in order):**
1. Use fixed `RowHeight` (biggest impact)
2. Simplify column templates
3. Reduce buffer size if memory is low

```cshtml
@Html.EJS().Grid("LargeGrid")
    .DataSource((IEnumerable<object>)ViewBag.Data)
    .EnableDomVirtualization(true)
    .DomVirtualizationSettings(domVirtual => domVirtual.RowBuffer(5))
    .Height("600")
    .RowHeight("40")
    .Columns(col =>
    {
        col.Field("id").HeaderText("ID").Width("80").Add();
        col.Field("name").HeaderText("Name").Width("200").Add();
    })
    .Render()
```