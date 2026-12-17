# Sources and Citations — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Adding Sources](#adding-sources)
- [Citation Markers](#citation-markers)
- [Showing or Hiding Citations](#showing-or-hiding-citations)
- [Opening Sources](#opening-sources)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Limitations](#limitations)

---

## Overview

The AI AssistView control can show the sources a response is based on and turn numbered references in the response text into citation markers. Source: UG page "Sources and citations in AI AssistView".

## Adding Sources

Pass `Sources` in the details object of `AddPromptResponse`, or set it on a prompt item. Each source has `Title`, `Url`, `Domain`, and optionally `Snippet` and `Index`.

```javascript
assistObj.addPromptResponse({
    response: 'Syncfusion ships AI AssistView for ASP.NET MVC [1].',
    sources: [{ title: 'Syncfusion docs', url: 'https://help.syncfusion.com', domain: 'help.syncfusion.com' }]
});
```

## Citation Markers

When the response text contains `[n]`, the marker becomes a citation chip if a source matches it. The number `n` is the source `Index`; when `Index` is not set, it is the 1-based position of the source in `Sources`. Hover over a chip or click it to open the source preview.

## Showing or Hiding Citations

`ShowCitations` specifies whether `[n]` references render as citation chips. The default value is `true`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ShowCitations(true)
    .Render()
```

## Opening Sources

Clicking a citation chip opens the sources panel, which lists every source of the response and highlights the one clicked. Hovering over a chip shows a source card with the domain, title, snippet and a **Copy link** button. A title is a link only when the `url` of the source is a safe URL, and it opens in a new tab.

When a link in the sources panel is opened, `ConfirmExternalLinks` decides whether the user is asked to confirm before the site opens in a new tab. The default value is `true`. A link whose domain is listed in `TrustedLinkDomains` opens without the confirmation.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ConfirmExternalLinks(true)
    .TrustedLinkDomains(new string[] { "help.syncfusion.com" })
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `ShowCitations` | Property (`bool`) | `true` | Renders `[n]` as citation chips. |
| `ConfirmExternalLinks` | Property (`bool`) | `true` | Asks before a source link opens. |
| `TrustedLinkDomains` | Property (array) | — | Domains that open without confirmation. |
| `AddPromptResponse` details `sources` | Method argument | — | Sources of a response (`title`, `url`, `domain`, `snippet`, `index`). |

## Default Behavior

- Citation markers are shown as chips.
- Opening an external link asks for confirmation.

## Edge Cases and Restrictions

- A title is a link only when the source `url` is safe.
- When `Index` is not set, the marker number is the source's position in `Sources`.

## Limitations

- The UG page shows the source fields in C# case (`Title`, `Url`, `Domain`); the JavaScript example above uses the camel case form used by the component.
- Names checked against `src/ai-assistview`: `showCitations`, `confirmExternalLinks`, `trustedLinkDomains`.
