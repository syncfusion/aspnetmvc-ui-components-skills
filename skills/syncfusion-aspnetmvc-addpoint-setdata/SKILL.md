---
name: syncfusion-aspnetmvc-addpoint-setdata
description: Guide for using the Syncfusion ASP.NET MVC Stock Chart series APIs `setData()` and `addPoint()` to stream live OHLCV candles. Use this skill when the user mentions `series.setData`, `series.addPoint`, live stock chart, real-time candlestick streaming, tick-by-tick OHLC updates, appending or replacing the last candle in a Stock Chart, or an ASP.NET MVC Stock Chart that updates in place without a full re-render. Trigger immediately for any `setData` / `addPoint` / live-streaming stock chart query on the ASP.NET MVC platform.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization - Financial Charts"
---

# Live Stock Chart with `setData` and `addPoint` (ASP.NET MVC)

A focused guide for streaming live OHLCV candles into a Syncfusion ASP.NET MVC Stock Chart using the two series APIs:

- **`series.setData(candle, duration)`** — replace the **last** point of the series (same bar/candle updated)
- **`series.addPoint(candle, duration)`** — append a **new** point to the end of the series (new bar/candle)

These two methods are the key to a real-time stock chart that does **not** do a full re-render on every tick.

## When to Use This Skill

Use this skill when the user needs to:

- Update the current candle in place via `series.setData(...)` when a tick belongs to the same minute/bar
- Append a new candle via `series.addPoint(...)` when the timestamp crosses into the next bar
- Drive a live Stock Chart from `setInterval`, `WebSocket`, polling, or any tick source
- Resolve the underlying Candle series from a Razor-rendered StockChart (`stockChart.series` / `stockChart.chart.series`)
- Start the tick loop only after the chart is fully rendered (`loaded` event)
- Clean up the tick loop on `beforeunload` / `pagehide` and when the sample is re-evaluated

For static OHLC data, polling, or array-replacement patterns, use the broader `syncfusion-aspnetmvc-stock-chart` skill.

## The Two APIs

| Method | Purpose | When to call | Animation |
|--------|---------|--------------|-----------|
| `series.setData(point, duration?)` | Replace the last point of the series | New tick belongs to the **same bar** as the previous point | `0` (no animation) |
| `series.addPoint(point, duration?)` | Append a new point to the end of the series | New tick belongs to a **new bar** | `100` (short draw-in) |

```text
incoming tick ──▶ same timestamp as last candle?
                        │
                yes ────┴──── no
                │                │
                ▼                ▼
        series.setData      series.addPoint
        (point, 0)          (point, 100)
```

**Pair every call with a mutation of the local `stockData` array** that the series is bound to:

| Series call | Local-array mutation |
|-------------|----------------------|
| `series.setData(candle, 0)` | `stockData[lastIndex] = candle` |
| `series.addPoint(candle, 100)` | `stockData.push(candle)` |

## Quick Start

`~/Controllers/StockChartController.cs`

```csharp
using System.Web.Mvc;

namespace EJ2MVCSampleBrowser.Controllers
{
    public partial class StockChartController : Controller
    {
        // GET: LiveCandlestickChart
        public ActionResult LiveCandlestickChart()
        {
            return View();
        }
    }
}
```

`~/Views/StockChart/LiveCandlestickChart.cshtml`

```cshtml
@using Syncfusion.EJ2

<div id="stockChart"></div>

<script src="~/Scripts/StockChartData/theme-color.js"></script>
<script>
    (function () {
        'use strict';

        /* ===== Configuration ===== */
        var ONE_MINUTE_MS = 60 * 1000;
        var UPDATE_INTERVAL_MS = 100;
        var UPDATES_PER_CANDLE = 10;
        var UPDATE_ANIMATION_DURATION = 0;   // same-bar updates: no animation
        var ADD_ANIMATION_DURATION = 100;    // new-bar append: subtle draw-in
        var PRICE_MOVEMENT_MULTIPLIER = 2;
        var INITIAL_CANDLE_COUNT = 120;
        var INITIAL_PRICE = 375;

        /* ===== Sample state ===== */
        var stockData = [];
        var stockChart = null;
        var updateTimer = null;
        var updateIndex = 0;
        var isSampleDisposing = false;
        var beforeUnloadHandler = null;
        var pageHideHandler = null;

        /* ===== Data helpers ===== */
        function correctFloat(value) { return Number(value.toFixed(4)); }
        function randomBetween(min, max) { return min + Math.random() * (max - min); }
        function getCurrentMinute() {
            return Math.floor(Date.now() / ONE_MINUTE_MS) * ONE_MINUTE_MS;
        }

        function createInitialLocalData() {
            var currentMinute = getCurrentMinute();
            var startingTime = currentMinute - (INITIAL_CANDLE_COUNT - 1) * ONE_MINUTE_MS;
            var price = INITIAL_PRICE;
            stockData = [];

            for (var i = 0; i < INITIAL_CANDLE_COUNT; i++) {
                var ts = startingTime + i * ONE_MINUTE_MS;
                var movement = randomBetween(-1.5, 1.5);
                var close = correctFloat(Math.max(1, price + movement));
                var high = correctFloat(Math.max(price, close) + randomBetween(0.05, 0.7));
                var low = correctFloat(Math.max(1, Math.min(price, close) - randomBetween(0.05, 0.7)));

                stockData.push({
                    x: new Date(ts),
                    open: correctFloat(price),
                    high: high,
                    low: low,
                    close: close,
                    volume: correctFloat(randomBetween(1, 30))
                });
                price = close;
            }
        }

        function createUpdatedCandle(currentCandle) {
            var movement = correctFloat((Math.random() - 0.5) * PRICE_MOVEMENT_MULTIPLIER);
            var newClose = correctFloat(Math.max(1, currentCandle.close + movement));

            return {
                x: currentCandle.x,                     // <-- same timestamp
                open: currentCandle.open,               // <-- open is preserved
                high: correctFloat(Math.max(currentCandle.high, newClose)),
                low: correctFloat(Math.min(currentCandle.low, newClose)),
                close: newClose,
                volume: correctFloat(currentCandle.volume + randomBetween(0.01, 0.3))
            };
        }

        function createNewCandle(previousCandle) {
            var openingPrice = previousCandle.close;
            return {
                x: new Date(previousCandle.x.getTime() + ONE_MINUTE_MS),
                open: openingPrice,
                high: openingPrice,
                low: openingPrice,
                close: openingPrice,                    // placeholder
                volume: correctFloat(randomBetween(0.1, 1))
            };
        }

        /* ===== Series resolution (handles wrapper vs inner Chart) ===== */
        function getCandleSeries() {
            if (isSampleDisposing || !stockChart || stockChart.isDestroyed) return null;

            try {
                var directSeries = stockChart.series && stockChart.series.length
                    ? stockChart.series[0] : null;
                if (directSeries && typeof directSeries.setData === 'function'
                    && typeof directSeries.addPoint === 'function') {
                    return directSeries;
                }

                var innerChart = stockChart.chart;
                if (!innerChart || innerChart.isDestroyed) return null;
                var innerSeries = innerChart.series && innerChart.series.length
                    ? innerChart.series[0] : null;
                if (innerSeries && typeof innerSeries.setData === 'function'
                    && typeof innerSeries.addPoint === 'function') {
                    return innerSeries;
                }
            } catch (e) { return null; }
            return null;
        }

        // >>> series.setData() — same candle, updated in place <<<
        function updateCurrentPoint(candle) {
            var series = getCandleSeries();
            if (!series) return false;
            try { series.setData(candle, UPDATE_ANIMATION_DURATION); return true; }
            catch (e) { return false; }
        }

        // >>> series.addPoint() — new candle, appended with animation <<<
        function addNewPoint(candle) {
            var series = getCandleSeries();
            if (!series) return false;
            try { series.addPoint(candle, ADD_ANIMATION_DURATION); return true; }
            catch (e) { return false; }
        }

        /* ===== Tick loop ===== */
        function processDynamicUpdate() {
            if (isSampleDisposing) return;
            if (!stockData.length || !getCandleSeries()) return;

            var lastIndex = stockData.length - 1;
            var current = stockData[lastIndex];
            var rollOver = updateIndex > 0 && updateIndex % UPDATES_PER_CANDLE === 0;

            if (rollOver) {
                var next = createNewCandle(current);
                if (!addNewPoint(next)) return;   // <-- series.addPoint
                stockData.push(next);             // <-- local-array push
            } else {
                var updated = createUpdatedCandle(current);
                if (!updateCurrentPoint(updated)) return; // <-- series.setData
                stockData[lastIndex] = updated;           // <-- local-array update
            }
            updateIndex++;
        }

        function startDynamicUpdates() {
            if (updateTimer !== null) return;
            updateTimer = window.setInterval(processDynamicUpdate, UPDATE_INTERVAL_MS);
        }
        function stopDynamicUpdates() {
            if (updateTimer !== null) { window.clearInterval(updateTimer); updateTimer = null; }
        }

        /* ===== Lifecycle ===== */
        function disposeSample() {
            if (isSampleDisposing) return;
            isSampleDisposing = true;
            stopDynamicUpdates();
            if (beforeUnloadHandler) window.removeEventListener('beforeunload', beforeUnloadHandler);
            if (pageHideHandler) window.removeEventListener('pagehide', pageHideHandler);
            if (stockChart && !stockChart.isDestroyed) { try { stockChart.destroy(); } catch (e) {} }
            stockChart = null; stockData = []; updateIndex = 0;
        }

        /* ===== Chart initialization ===== */
        createInitialLocalData();
        beforeUnloadHandler = disposeSample;
        pageHideHandler = disposeSample;
        window.addEventListener('beforeunload', beforeUnloadHandler);
        window.addEventListener('pagehide', pageHideHandler);

        stockChart = new ej.charts.StockChart({
            width: '100%',
            height: '100%',
            title: 'Real-Time Stock Market Data',
            primaryXAxis: {
                valueType: 'DateTime',
                intervalType: 'Auto',
                labelFormat: 'HH:mm'
            },
            primaryYAxis: { labelPosition: 'Outside' },
            series: [{
                dataSource: stockData,
                type: 'Candle',
                xName: 'x',
                open: 'open',
                high: 'high',
                low: 'low',
                close: 'close',
                volume: 'volume',
                bullFillColor: '#90EE90',
                bearFillColor: '#FF7F7F',
                enableSolidCandles: true,
                animation: { enable: false }
            }],
            load: function (args) { loadStockChartTheme(args); },
            loaded: function () {
                if (isSampleDisposing) return;
                startDynamicUpdates(); // start the loop only here
            }
        });
        stockChart.appendTo('#stockChart');
    }());
</script>
```

## Detailed Reference

📄 **Read:** [references/addpoint-and-setdata.md](references/addpoint-and-setdata.md)

Covers:

- Resolving the series with `getCandleSeries()` (StockChart vs inner Chart fallback)
- Building the updated candle for `setData` (preserve `open`, only `high`/`low` grow/shrink)
- Building the new candle for `addPoint` (`open = previous.close`)
- Tick loop with `setInterval` and the `UPDATES_PER_CANDLE` rollover counter
- Pairing the series API with the local `stockData` array
- WebSocket / polling variants of the same pattern
- Common mistakes (calling before `loaded`, mutating only the array, forgetting teardown, sample re-evaluation)

## Common Patterns

**Same timestamp → `setData`**
- Preserve `open`. Grow `high` (`Math.max`), shrink `low` (`Math.min`). Mutate `close` and `volume`.
- Pass `0` as the duration so rapid updates don't flash.
- Assign back to `stockData[lastIndex] = updated` to keep any OHLCV info panel in sync.

**New timestamp → `addPoint`**
- `x` is `previous.x + ONE_MINUTE_MS`. `open = previous.close`. Initialize `high/low/close = open` and a small `volume`.
- Push to `stockData` first, then call `addPoint` with `100ms` for a subtle draw-in.

**Seed synchronously**
- Build the initial array **before** `new ej.charts.StockChart(...)`. The control must mount with a non-empty `dataSource` so the axes, range selector, and `LastValueLabel` position correctly on first paint.

**Start in `loaded`, stop in `beforeunload` / `pagehide`**
- The series instance doesn't exist before `loaded` fires — calling `setData` / `addPoint` too early no-ops.
- The `setInterval` must be cleared on `beforeunload` and `pagehide`, otherwise it keeps firing on a destroyed chart.
- For sample-browser pages that re-evaluate the script on culture/theme changes, register a global dispose hook (e.g. `window._liveCandlestickSampleRegistry.dispose`) and call the previous instance's dispose before creating a new one.

## Key APIs

| Symbol | Purpose |
|--------|---------|
| `series.setData(point, duration?)` | Replace the last point of the series |
| `series.addPoint(point, duration?)` | Append a new point to the end of the series |
| `stockChart.series[0]` | StockChart's series (preferred) |
| `stockChart.chart.series[0]` | Inner Chart's series (older builds fallback) |
| `stockChart.isDestroyed` | Boolean flag — guard every series call |
| `loaded` event | Chart fully rendered — start the tick loop here |
| `beforeunload` / `pagehide` | Clear the tick loop and destroy the chart |

## Next Steps

1. Install `Syncfusion.EJ2.MVC5` (or `Syncfusion.EJ2.AspNet.Mvc4`) NuGet package
2. Read [references/addpoint-and-setdata.md](references/addpoint-and-setdata.md) for the full pattern
3. If you also need static data binding, polling, or API loading, use the broader `syncfusion-aspnetmvc-stock-chart` skill
