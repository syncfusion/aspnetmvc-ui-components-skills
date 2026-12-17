# Generative UI — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Generative UI Overview](#generative-ui-overview)
- [Enable Generative UI](#enable-generative-ui)
- [Register UI Templates](#register-ui-templates)
  - [Template Context](#template-context)
  - [Example — Weather Card Template](#example--weather-card-template)
- [UI Specs from the Run Stream](#ui-specs-from-the-run-stream)
  - [UiSpec Fields](#uispec-fields)
  - [UI Part Status](#ui-part-status)
- [Handle UI Actions](#handle-ui-actions)
  - [Example — Recipe Form with Submit](#example--recipe-form-with-submit)
- [Configure AI for Generative UI Responses](#configure-ai-for-generative-ui-responses)
  - [System Prompt Pattern](#system-prompt-pattern)
- [Limitations](#limitations)

---

## Generative UI Overview

Generative UI lets the model answer with an interface instead of only text. The model returns a UI spec, and the AI AssistView renders it as a card, a form, buttons, or a host type that you render with your own template.

Two properties control it:

| Property | Type | Default | Description |
|---|---|---|---|
| `GenerativeUi` | bool | `null` | Lets the model show cards, forms and buttons. Overrides the provider option `generativeUi`. `null` uses the provider option. |
| `UiTemplates` | object (`{ [type: string]: string \| Function }`) | `null` | A template for each UI spec `type` that is not `card`, `form` or `buttons`. |

---

## Enable Generative UI

Turn it on in the view with the fluent API. Set the templates in script, because `UiTemplates` maps type names to HTML strings or functions.

```razor
@using Syncfusion.EJ2.InteractiveChat

@Html.EJS().AIAssistView("aiAssistView")
    .GenerativeUi(true)
    .EnableStreaming(true)
    .PromptRequest("onPromptRequest")
    .UiAction("onUiAction")
    .Render()

<script>
    var aiAssistViewInst = null;

    window.onload = function () {
        aiAssistViewInst = ej.base.getComponent(document.getElementById('aiAssistView'), 'aiassistview');
        aiAssistViewInst.uiTemplates = {
            weather: '<div class="e-card weather-card"><div class="e-card-header"><div class="e-card-header-caption"><div class="e-card-header-title">Weather</div></div></div></div>'
        };
    };
</script>
```

---

## Register UI Templates

`UiTemplates` is a map of UI spec `type` to a template. The key must match the `type` that the model sends in the spec. A template is either an HTML string or a function that returns the HTML.

```javascript
aiAssistViewInst.uiTemplates = {
    'weather': '<div class="e-card"><div class="e-card-header"><div class="e-card-header-title">Weather</div></div></div>',
    'recipe': function (context) {
        return '<div class="recipe-card"><h4>' + context.spec.title + '</h4></div>';
    }
};
```

### Template Context

A function template receives one object with these members:

| Member | Description |
|---|---|
| `part` | The UI part (`type: 'ui'`) of the message. |
| `message` | The assistant message that owns the interface. |
| `spec` | The `UiSpec` sent by the model. |
| `data` | The `spec.data` value, free data for your template. |

Buttons in a template that should answer the interface use `data-assist-action="ui-action"` and `data-action="<id>"`. The `id` is the action `id` from the spec.

### Example — Weather Card Template

```javascript
aiAssistViewInst.uiTemplates = {
    'weather': function (context) {
        var d = context.data || {};
        return '<div class="e-card weather-card">' +
            '<div class="e-card-header"><div class="e-card-header-caption">' +
            '<div class="e-card-header-title">' + (context.spec.title || 'Weather') + '</div>' +
            '<div class="e-card-sub-title">' + (d.city || '') + '</div>' +
            '</div></div></div>';
    }
};
```

---

## UI Specs from the Run Stream

When the model returns a generated interface during a run, the stream sends a `ui` event with these fields:

| Field | Type | Description |
|---|---|---|
| `uiId` | string | Identifier of the generated interface. |
| `spec` | `UiSpec` | The interface definition. |
| `blocking` | bool (optional) | When `true`, the run waits for the user to answer the interface. |

The component adds the interface to the message as a `ui` part.

### UiSpec Fields

| Field | Type | Description |
|---|---|---|
| `type` | string | `card`, `form`, `buttons`, or a type with a `UiTemplates` entry. Required. |
| `title` | string | Title of the interface. |
| `subtitle` | string | Subtitle of the interface. |
| `body` | string | Markdown content. The only field inserted as HTML, after Markdown conversion. |
| `image` | `{ src, alt? }` | Image of the interface. |
| `facts` | `{ label, value }[]` | Label and value rows. |
| `fields` | `UiField[]` | Form fields. Each field has `id`, `type`, `label`, and optional `required`, `options`, `value`. |
| `actions` | `UiAction[]` | Buttons. Each action has `id`, `label`, and optional `variant` and `url`. |
| `data` | any | Free data for a `UiTemplates` entry. |

### UI Part Status

A `ui` part has one of these statuses:

| Status | Meaning |
|---|---|
| `active` | The interface is waiting for the user. |
| `submitted` | The user answered the interface. |
| `cancelled` | The interface was cancelled. |

---

## Handle UI Actions

When the user chooses an action of a card or form, the `uiAction` event fires. Set `cancel` in the event args to handle the action yourself.

```javascript
function onUiAction(args) {
    // args identifies the message and the interface that the action belongs to.
    console.log('UI action on interface', args);
}
```

### Example — Recipe Form with Submit

```javascript
aiAssistViewInst.uiTemplates = {
    'recipe': function (context) {
        return '<div class="recipe-card"><h4>' + (context.spec.title || 'Recipe') + '</h4>' +
            '<button class="e-control e-btn" data-assist-action="ui-action" data-action="check-score">Check Recipe Score</button>' +
            '</div>';
    }
};
```

---

## Configure AI for Generative UI Responses

Ask the model to return the UI spec in a fixed JSON shape through the system prompt. The model must use only the types that you registered in `UiTemplates`, or the built-in `card`, `form` and `buttons`.

### System Prompt Pattern

```text
When a visual answer helps, call the show_ui function with a UiSpec:
- type: "card", "form", "buttons", or one of: weather, recipe
- title, subtitle, body (Markdown), facts (label/value rows)
- actions: buttons with an id and a label
Use only the types listed above. Do not invent other types.
```

---

## Limitations

- The Syncfusion user guide describes a block-based generative UI API with block types, tool names and per-tool properties. The ASP.NET MVC source in `src/ai-assistview` does not declare that API, so this skill follows the source: UI parts arrive as `ui` events and render through `UiTemplates`. Do not use the block form of `addPromptResponse`.
- `UiTemplates` renders only the spec types that you register. A spec of an unregistered type is not rendered by a custom template.
- Generated interfaces depend on the model and the provider. `GenerativeUi` must be enabled for the model to return them.
