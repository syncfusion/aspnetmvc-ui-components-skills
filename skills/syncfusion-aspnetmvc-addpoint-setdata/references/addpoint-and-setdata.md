# `series.setData` and `series.addPoint` for Live Stock Charts (ASP.NET MVC)

## Table of Contents

- [Why these two APIs](#why-these-two-apis)
- [Resolving the Series](#resolving-the-series)
- [`series.setData` — Update the Current Candle](#seriessetdata--update-the-current-candle)
- [`series.addPoint` — Append a New Candle](#seriesaddpoint--append-a-new-candle)
- [The Tick Loop](#the-tick-loop)
- [Pairing with the Local `stockData` Array](#pairing-with-the-local-stockdata-array)
- [Starting and Stopping the Loop](#starting-and-stopping-the-loop)
- [Sample-Browser Re-Evaluation](#sample-browser-re-evaluation)
- [WebSocket / Polling Variants](#websocket--polling-variants)
- [Common Mistakes](#common-mistakes)

## Why these two APIs

A live stock chart receives a continuous stream of price ticks. Each tick is one of two kinds:

| Tick Kind | Meaning | Series API |
|-----------|---------|------------|
| **Same bar** | The tick's timestamp still falls inside the current candle (e.g. same minute) | `series.setData(candle, 0)` |
| **New bar** | The tick's timestamp has crossed into the next interval (e.g. next minute) | `series.addPoint(candle, 100)` |

By calling one of these two methods, you tell Syncfusion to mutate the underlying data store **in place** — no full re-render, no `refresh()` round-trip. The chart stays smooth even with frequent updates.

```text
        ┌──────────────────────────┐
incoming│   new tick (price + ts)  │
tick ──▶│                          │
        └──────────┬───────────────┘
                   │
                   ▼
       ┌────────────────────────────┐
       │ same timestamp as last?    │
       └──────────┬─────────────────┘
            yes   │   no
        ┌─────────┴─────────┐
        ▼                   ▼
series.setData        series.addPoint
(point, 0)            (point, 100)
```

## Resolving the Series

The `setData` and `addPoint` methods live on the underlying **Series** object, not on the StockChart itself. In ASP.NET MVC (Razor + plain JavaScript) the chart instance is held in a local variable inside the `<script>` block.

**Store the instance once and reach the series through it**

```cshtml
<script>
    var stockChart = null;

    // ... after appendTo('#stockChart') ...

    // Most builds: stockChart.series is the array of series.
    // Older builds fall back to stockChart.chart.series (the inner Chart).
    var directSeries = stockChart.series && stockChart.series.length
        ? stockChart.series[0] : null;
</script>
```

**Helper that handles both wrapper versions**

```javascript
function getCandleSeries() {
    if (isSampleDisposing || !stockChart || stockChart.isDestroyed) return null;

    try {
        var directSeries = stockChart.series && stockChart.series.length
            ? stockChart.series[0] : null;
        if (directSeries
            && typeof directSeries.setData === 'function'
            && typeof directSeries.addPoint === 'function') {
            return directSeries;
        }

        var innerChart = stockChart.chart;
        if (!innerChart || innerChart.isDestroyed) return null;

        var innerSeries = innerChart.series && innerChart.series.length
            ? innerChart.series[0] : null;
        if (innerSeries
            && typeof innerSeries.setData === 'function'
            && typeof innerSeries.addPoint === 'function') {
            return innerSeries;
        }
    } catch (e) {
        return null;
    }
    return null;
}
```

If the chart has not been created yet, the element has been removed, or the inner Chart is already destroyed, `getCandleSeries()` returns `null` and the tick loop no-ops safely.

## `series.setData` — Update the Current Candle

When the new tick belongs to the current candle, you replace the **last point** of the series with an updated candle. Use `duration = 0` so the change is invisible — the candle body just adjusts as if a real exchange pushed a new trade.

```javascript
function updateCurrentPoint(candle) {
    var series = getCandleSeries();
    if (!series) return false;
    try {
        series.setData(candle, 0); // 0 = no animation
        return true;
    } catch (e) {
        return false;
    }
}
```

**Constructing the updated candle**

```javascript
var PRICE_MOVEMENT_MULTIPLIER = 2;

function createUpdatedCandle(currentCandle) {
    var movement = (Math.random() - 0.5) * PRICE_MOVEMENT_MULTIPLIER;
    var newClose = Math.max(1, currentCandle.close + movement);

    return {
        x: currentCandle.x,                       // <-- same timestamp
        open: currentCandle.open,                 // <-- open is preserved
        high: Math.max(currentCandle.high, newClose),
        low: Math.min(currentCandle.low, newClose),
        close: newClose,
        volume: currentCandle.volume + (Math.random() * 0.29 + 0.01)
    };
}
```

**Important rules**
- `open` is preserved — you do not "re-open" a candle mid-minute.
- `high` only grows (`Math.max`), `low` only shrinks (`Math.min`) — never look back in time.
- `close` is the only field that may move in either direction.
- `volume` is monotonically increasing; add the trade's volume to the running total.

## `series.addPoint` — Append a New Candle

When the tick's timestamp has crossed into the next minute, you append a brand new candle. The new candle's `open` equals the previous candle's `close` so there is no gap on the chart.

```javascript
function addNewPoint(candle) {
    var series = getCandleSeries();
    if (!series) return false;
    try {
        series.addPoint(candle, 100); // 100ms draw-in animation
        return true;
    } catch (e) {
        return false;
    }
}
```

**Constructing the next candle**

```javascript
var ONE_MINUTE_MS = 60 * 1000;

function createNewCandle(previousCandle) {
    var openingPrice = previousCandle.close;
    return {
        x: new Date(previousCandle.x.getTime() + ONE_MINUTE_MS),
        open: openingPrice,
        high: openingPrice,
        low: openingPrice,
        close: openingPrice,                    // placeholder
        volume: Math.random() * 0.9 + 0.1      // placeholder
    };
}
```

The placeholder `high`, `low`, `close`, `volume` values are immediately overwritten on the next same-timestamp tick, so it is fine to start with the open price.

## The Tick Loop

A single `setInterval` drives both code paths. Use a counter that "rolls over" every `UPDATES_PER_CANDLE` ticks to decide between same-bar updates and new-bar appends.

```javascript
var UPDATE_INTERVAL_MS = 100;
var UPDATES_PER_CANDLE = 10;

function processDynamicUpdate() {
    if (isSampleDisposing) return;
    if (!stockData.length || !getCandleSeries()) return;

    var lastIndex = stockData.length - 1;
    var currentCandle = stockData[lastIndex];
    var shouldAddNewCandle =
        updateIndex > 0 && updateIndex % UPDATES_PER_CANDLE === 0;

    if (shouldAddNewCandle) {
        var newCandle = createNewCandle(currentCandle);
        if (!addNewPoint(newCandle)) return;        // <-- series.addPoint
        stockData.push(newCandle);                  // <-- local-array push
    } else {
        var updatedCandle = createUpdatedCandle(currentCandle);
        if (!updateCurrentPoint(updatedCandle)) return; // <-- series.setData
        stockData[lastIndex] = updatedCandle;            // <-- local-array update
    }
    updateIndex++;
}

function startDynamicUpdates() {
    if (updateTimer !== null) return;
    updateTimer = window.setInterval(processDynamicUpdate, UPDATE_INTERVAL_MS);
}

function stopDynamicUpdates() {
    if (updateTimer !== null) {
        window.clearInterval(updateTimer);
        updateTimer = null;
    }
}
```

## Pairing with the Local `stockData` Array

Always pair the series-API call with a local-array mutation. Syncfusion's `setData` / `addPoint` updates the internal data store, but the chart's `dataSource` reference is the same `stockData` array. If you forget to mutate the array, any consumer that reads `stockData` directly (like an OHLCV info panel) will drift out of sync.

| Scenario | Series call | Local-array mutation |
|----------|-------------|----------------------|
| Same bar | `series.setData(candle, 0)` | `stockData[lastIndex] = candle` |
| New bar | `series.addPoint(candle, 100)` | `stockData.push(candle)` |

> The MVC pattern differs from the Vue/React pattern in one important way: there is no reactivity system, so you must call the series API and mutate the array in the same handler. Calling only the series API leaves `stockData` stale; mutating only the array leaves the chart out of sync.

## Starting and Stopping the Loop

The tick loop must start **only after the chart is fully rendered**, otherwise the series instance may not exist yet.

```javascript
var stockChart = new ej.charts.StockChart({
    // ... series, axes, title, etc. ...
    load: function (args) { loadStockChartTheme(args); },
    loaded: function () {
        if (isSampleDisposing) return;
        startDynamicUpdates(); // start the loop only here
    }
});
stockChart.appendTo('#stockChart');
```

**Cleanup on page events**

```javascript
function disposeSample() {
    if (isSampleDisposing) return;
    isSampleDisposing = true;

    stopDynamicUpdates();

    if (beforeUnloadHandler) {
        window.removeEventListener('beforeunload', beforeUnloadHandler);
        beforeUnloadHandler = null;
    }
    if (pageHideHandler) {
        window.removeEventListener('pagehide', pageHideHandler);
        pageHideHandler = null;
    }

    if (stockChart && !stockChart.isDestroyed) {
        try { stockChart.destroy(); } catch (e) { /* already destroyed */ }
    }
    stockChart = null;
    stockData = [];
    updateIndex = 0;
}

beforeUnloadHandler = disposeSample;
pageHideHandler = disposeSample;
window.addEventListener('beforeunload', beforeUnloadHandler);
window.addEventListener('pagehide', pageHideHandler);
```

The `loaded` event fires after the chart's first paint. `load` (which runs earlier) is a good place to apply theme overrides.

## Sample-Browser Re-Evaluation

In the Syncfusion ASP.NET MVC sample browser, Razor sample scripts are re-evaluated when the user changes culture or theme without unloading the page. Without explicit handling, a fresh interval and chart instance are created on top of the old ones, leading to leaks and double updates.

Use a global registry so the second evaluation can dispose the first:

```javascript
var REGISTRY_KEY = '_liveCandlestickSampleRegistry';
var registry = window[REGISTRY_KEY] = window[REGISTRY_KEY] || {};

// Dispose the previous execution before creating a new one.
if (typeof registry.dispose === 'function') {
    try { registry.dispose(); } catch (e) { /* previous sample may already be disposed */ }
}
registry.dispose = disposeSample;

// ... then create the chart and start the loop ...
```

You can additionally guard with a per-instance token if you want strict ownership tracking:

```javascript
var sampleInstanceId = 0;

function disposeSample() {
    if (isSampleDisposing) return;
    isSampleDisposing = true;
    sampleInstanceId++;          // invalidate any queued interval callback
    // ... stop the interval, destroy the chart ...
}

function startDynamicUpdates() {
    if (isSampleDisposing) return;
    var myInstanceId = sampleInstanceId;
    updateTimer = window.setInterval(function () {
        if (myInstanceId !== sampleInstanceId) return; // <-- stale callback
        processDynamicUpdate();
    }, UPDATE_INTERVAL_MS);
}
```

## WebSocket / Polling Variants

The same `setData` / `addPoint` pattern works for any tick source. Replace the local generator with a network-driven one and the rest of the loop is identical.

**WebSocket variant**

```javascript
function connectWebSocket() {
    var ws = new WebSocket('wss://api.example.com/stock-prices');

    ws.onmessage = function (event) {
        var tick = JSON.parse(event.data); // { timestamp, price, volume }
        handleIncomingTick(tick);
    };
    ws.onerror = function (err) { console.error('WebSocket error:', err); };
}

function handleIncomingTick(tick) {
    if (isSampleDisposing) return;
    if (!stockData.length) return;

    var lastIndex = stockData.length - 1;
    var current = stockData[lastIndex];
    var sameMinute =
        Math.floor(new Date(tick.timestamp).getTime() / 60000) ===
        Math.floor(current.x.getTime() / 60000);

    if (sameMinute) {
        var updated = {
            x: current.x,
            open: current.open,
            high: Math.max(current.high, tick.price),
            low: Math.min(current.low, tick.price),
            close: tick.price,
            volume: current.volume + (tick.volume || 0)
        };
        stockData[lastIndex] = updated;
        updateCurrentPoint(updated); // <-- series.setData
    } else {
        var next = {
            x: new Date(tick.timestamp),
            open: tick.price,
            high: tick.price,
            low: tick.price,
            close: tick.price,
            volume: tick.volume || 0
        };
        stockData.push(next);
        addNewPoint(next); // <-- series.addPoint
    }
}
```

**Polling variant**

```javascript
function startPolling(intervalMs) {
    stopPolling();
    pollInterval = window.setInterval(function () {
        fetch('/api/latest-price')
            .then(function (r) { return r.json(); })
            .then(function (tick) { handleIncomingTick(tick); });
    }, intervalMs || 3000);
}
```

The polling / WebSocket variant differs from the timer-driven one only in **what triggers a tick**; the `setData` / `addPoint` decision logic is the same.

## Common Mistakes

- **Calling `setData` / `addPoint` before `loaded` fires.** The series instance may not exist yet, so the helper returns `null` and the call silently no-ops. Always start the loop in the `loaded` handler.
- **Mutating the array without calling the series API (or vice versa).** If you only call `series.setData` but don't update `stockData`, anything that reads the array (an OHLCV info panel, a debug `console.log`) will read stale values. If you only push into `stockData` but forget `series.addPoint`, the chart will not redraw.
- **Forgetting `duration` and getting jarring animations.** Pass `0` for same-bar updates (`setData`) and a small value like `100` for new candles (`addPoint`). The defaults can produce a visible "flash" on rapid updates.
- **Not stopping the interval.** Always clear the `setInterval` on `beforeunload` and `pagehide`, otherwise the timer keeps firing after the chart is destroyed and tries to mutate a dead chart.
- **Calling the API after `destroy()`.** Always check `stockChart.isDestroyed` (and the inner `stockChart.chart.isDestroyed` if you go through the fallback). A queued interval callback can fire after destruction in the same tick.
- **Empty initial data.** If `stockData` is `[]` on first render, the axes, range selector, and `LastValueLabel` will not position correctly. Always seed the array **before** instantiating the chart.
- **Not handling sample-browser re-evaluation.** Culture and theme changes re-evaluate the Razor script. Use the `_liveCandlestickSampleRegistry` global so the previous instance is disposed before a new one is created.
- **Reaching into `stockChart.chart.series` directly.** The wrapper version determines whether the series is at `stockChart.series[0]` or `stockChart.chart.series[0]`. Use the `getCandleSeries()` helper with the documented fallback order instead of hard-coding one path.
