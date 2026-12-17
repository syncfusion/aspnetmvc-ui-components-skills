# Mermaid Diagrams — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Rendering Diagrams](#rendering-diagrams)
- [Loading Mermaid](#loading-mermaid)
- [Supported Diagram Types](#supported-diagram-types)
- [Diagram Cards](#diagram-cards)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Limitations](#limitations)

---

## Overview

The AI AssistView control renders Mermaid code in responses as diagrams. Source: UG page "Mermaid diagrams in AI AssistView".

## Rendering Diagrams

A fenced code block with the `mermaid` language in a response is rendered as a diagram. Diagram source that fails to render is retried once after a repair of common label syntax errors; when rendering still fails, the raw code stays visible.

## Loading Mermaid

`LibraryLoaders` specifies how Mermaid is loaded. Set `LibraryLoaders.mermaid` to a function that returns a promise resolving to Mermaid. The default value is `null`, in which case Mermaid is loaded by AMD `require` or taken from the global.

Mermaid is loaded when the first diagram is shown and runs in Mermaid's strict security level. If Mermaid cannot be loaded, the diagram source is shown with a notice and the `renderError` runtime event is reported through the `AssistEvent` event with the library name.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .LibraryLoaders(new AIAssistViewLibraryLoaders { Mermaid = "loadMermaid" })
    .AssistEvent("onAssistEvent")
    .Render()
```

## Supported Diagram Types

A diagram is written as a fenced code block with `mermaid` as the language. A `%%` comment line may appear before the diagram keyword. The control does not restrict the diagram type; the diagram types supported by the loaded Mermaid version are rendered.

| Diagram type | Source keyword |
|---|---|
| Flowchart | `flowchart` or `graph` |
| Sequence diagram | `sequenceDiagram` |
| Class diagram | `classDiagram` |
| State diagram | `stateDiagram-v2` |
| Entity-relationship diagram | `erDiagram` |
| XY chart | `xychart-beta` |
| Gantt chart | `gantt` |
| Pie chart | `pie` |
| User journey | `journey` |
| Mind map | `mindmap` |
| Timeline | `timeline` |
| Git graph | `gitGraph` |
| Quadrant chart | `quadrantChart` |
| Sankey diagram | `sankey-beta` |
| Block diagram | `block-beta` |

A diagram type not supported by the loaded Mermaid version fails to render and is handled as described in [Rendering Diagrams](#rendering-diagrams).

## Diagram Cards

A Mermaid block in a response is shown as a diagram card with these actions:

| Action | Description |
|---|---|
| Diagram | Shows the rendered diagram. |
| Code | Shows the Mermaid source. |
| Copy diagram source | Copies the Mermaid source. |
| Open diagram in canvas | Opens the diagram in the canvas. |

While the response is being written, the card shows a progress message instead of the actions. When Mermaid cannot render the diagram or cannot be loaded, the card shows the source with a notice.

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `LibraryLoaders.mermaid` | Property | `null` | Loader function returning Mermaid. |
| `AssistEvent` | Event | — | Reports `renderError` with the library name. |

## Limitations

- The loader property `Mermaid` in the C# snippet follows the `mermaid` key of the UG; check it against your MVC wrapper.
- Names checked against `src/ai-assistview`: `libraryLoaders`, `assistEvent`.
