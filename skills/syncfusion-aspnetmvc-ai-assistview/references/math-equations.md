# Math Equations — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Supported Syntax](#supported-syntax)
- [Loading KaTeX](#loading-katex)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Limitations](#limitations)

---

## Overview

The AI AssistView control renders LaTeX in responses as math equations using KaTeX. Source: UG page "Math equations in AI AssistView".

## Supported Syntax

Inline math is written as `\(...\)` or `$...$`. The `$...$` form follows a currency-safe rule so that amounts such as prices are not treated as math. Block math is written between `$$` lines or between `\[` and `\]` lines. While a block is still streaming, a typesetting placeholder is shown until the block is complete.

## Loading KaTeX

`LibraryLoaders` specifies how KaTeX is loaded. Set `LibraryLoaders.katex` to a function that returns a promise resolving to KaTeX. The default value is `null`, in which case KaTeX is loaded by AMD `require` or taken from the global. If the library fails to load, the `AssistEvent` event reports a `renderError` with the library name. If KaTeX cannot be loaded, the TeX stays readable as code and a note explains that it is not typeset.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .LibraryLoaders(new AIAssistViewLibraryLoaders { Katex = "loadKatex" })
    .AssistEvent("onAssistEvent")
    .Render()
```

```javascript
function loadKatex() {
    return new Promise(function (resolve, reject) {
        var s = document.createElement('script');
        s.src = 'https://cdn.jsdelivr.net/npm/katex@latest/dist/katex.min.js';
        s.onload = function () { resolve(window.katex); };
        s.onerror = reject;
        document.head.appendChild(s);
    });
}
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `LibraryLoaders` | Property | `null` | `katex` loader function. |
| `AssistEvent` | Event | — | Reports `renderError` with the library name. |

## Default Behavior

- KaTeX is loaded by AMD `require` or taken from the global object when no loader is set.

## Limitations

- The loader property name `Katex` in the C# snippet follows the `katex` key of the UG; check it against your MVC wrapper.
- Names checked against `src/ai-assistview`: `libraryLoaders`, `assistEvent`.
