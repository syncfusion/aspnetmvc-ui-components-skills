# Interactive Authoring and Design

This reference covers the ASP.NET MVC Form Builder's AI Assistant, inline editing, wizard paging, design toolbar placement, and complete-schema import. Examples use the MVC HTML Helper and the client-side Form Builder instance.

## AI Assistant

Enable the AI Assistant through `AiAssistantSettings` and bind the prompt callback with `AiAssistantPromptRequest`. The sample below uses a local prompt-to-schema map so the interaction works without an external AI service; replace the map with your AI service when you need free-form prompt generation.

Configure the helper and callback:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("ai-form-builder-control")
    .AiAssistantSettings(ai => ai
        .Enable(true)
        .Placeholder("Ask AI to create or update your form")
        .PromptSuggestions(new[]
        {
            "Create a contact form"
        }))
    .AiAssistantPromptRequest("onAIAssistantPromptRequest")
    .Render())
```

The matching client-side handler returns a complete schema for the known prompt, updates preview data when the assistant is opened from Preview, and responds to unsupported prompts without silently changing the form:

```html
<script>
    var contactSchema = {
        version: "0.1.0",
        properties: {
            fullName: {
                id: "textbox_full_name",
                name: "fullName",
                type: "string",
                label: "Full Name",
                widget: "textbox",
                required: true
            },
            email: {
                id: "textbox_email",
                name: "email",
                type: "string",
                label: "Email Address",
                textboxType: "email",
                widget: "textbox",
                required: true
            },
            submit: {
                id: "submit_button",
                name: "submit",
                type: "button",
                label: "Submit",
                buttonType: "submit",
                widget: "button"
            }
        },
        layout: [
            { type: "field", propertyId: "fullName" },
            { type: "field", propertyId: "email" },
            { type: "field", propertyId: "submit" }
        ],
        settings: { name: "Contact Form" }
    };

    function onAIAssistantPromptRequest(args) {
        var element = document.getElementById("ai-form-builder-control");
        var builder = element && element.ej2_instances[0];

        if (!builder) {
            console.error("The Form Builder instance is not available.");
            return;
        }

        if (!args || args.prompt !== "Create a contact form") {
            builder.addAIPromptResponse(
                "Try the suggested prompt: Create a contact form.",
                true,
                true
            );
            return;
        }

        if (args.source === "build") {
            builder.setSchema(contactSchema);
        } else if (args.source === "preview") {
            builder.setPreviewFormData({
                fullName: "Ada Lovelace",
                email: "ada@example.com"
            });
        }

        builder.addAIPromptResponse("The contact form is ready.", true, true);
    }
</script>
```

The callback receives `prompt`, `request`, and `source` (`build` or `preview`). For a real AI integration, send the prompt to your server-side AI service, validate its result as a complete schema or preview data, then call `setSchema` or `setPreviewFormData` as appropriate.

## Inline editing

Inline editing lets authors update supported text, including field labels and descriptions, directly on the design canvas. Set `EnableInlineEditing(true)` in the MVC helper:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("inline-editing-form-builder")
    .Schema(ViewData["formSchema"])
    .EnableInlineEditing(true)
    .Render())
```

Populate `ViewData["formSchema"]` in the controller as shown in [Getting Started](getting-started.md), so the canvas contains fields to edit.

The AI Assistant and inline editing can be enabled on the same helper by combining `AiAssistantSettings(...)` and `EnableInlineEditing(true)`.

Use the property panel for field settings that are not supported as inline text edits.

## Wizard paging

Use the design toolbar's **Add page** action to start a page-based form or add another page. Each page can contain field and layout nodes; the toolbar supports page navigation and collapsing or expanding page contents. Wizard pages are represented in the schema as `page` nodes, and wizard forms set `settings.formType` to `"wizard"`.

Wizard-specific settings control the progress indicator and post-submission experience:

- `showProgressbar: true` displays a progress bar for a multi-page wizard. Set `progressbarPosition` to `Top` or `Bottom`.
- `showThankYouPage: true` displays a completion page after successful submission. Use `thankYouPageContent` to customize its HTML content.
- `showRestartButton: true` enables a restart button on the completion page. `restartButton` is an array of button options; each option can set `label`, `type`, `style`, `iconCss`, `iconPosition`, and `disabled`.

These settings belong under the root `settings` object, not on individual page nodes. The schema below includes page-specific options and a customized restart button; validation feedback settings are documented separately above.

The schema below follows the Form Builder's exported page shape. Field definitions remain in `properties`; page children refer to their property keys:

```json
{
  "version": "0.1.0",
  "properties": {
    "textBox": {
      "id": "textbox_1797061463235_282",
      "name": "textbox_207",
      "type": "string",
      "label": "Text Box",
      "widget": "textbox"
    },
    "textBox_535": {
      "id": "textbox_1797061465371_535",
      "name": "textbox_103",
      "type": "string",
      "label": "Text Box",
      "widget": "textbox"
    }
  },
  "layout": [
    {
      "type": "page",
      "id": "page_1797061460743_317",
      "name": "page_409",
      "pageTitle": "Page 1",
      "pageSubtitle": "",
      "children": [
        { "type": "field", "propertyId": "textBox" }
      ]
    },
    {
      "type": "page",
      "id": "page_1797061460743_468",
      "name": "page_874",
      "pageTitle": "Page 2",
      "pageSubtitle": "",
      "children": [
        { "type": "field", "propertyId": "textBox_535" }
      ]
    }
  ],
  "settings": {
    "name": "Untitled Form",
    "formType": "wizard",
    "showProgressbar": true,
    "progressbarPosition": "Bottom",
    "showThankYouPage": true,
    "showRestartButton": true,
    "restartButton": [
      {
        "label": "Restart form",
        "style": "success",
        "iconCss": "",
        "iconPosition": "Left",
        "disabled": false
      }
    ]
  }
}
```

For an MVC5 controller, `JObject.Parse` preserves the full schema shape without requiring a custom C# class for each node:

```csharp
using Newtonsoft.Json.Linq;
using System.Web.Mvc;

public class HomeController : Controller
{
    public ActionResult Index()
    {
        ViewData["formSchema"] = JObject.Parse(@"{
          ""version"": ""0.1.0"",
          ""properties"": {
            ""textBox"": {
              ""id"": ""textbox_page_1"",
              ""name"": ""firstPageField"",
              ""type"": ""string"",
              ""label"": ""First page field"",
              ""widget"": ""textbox""
            },
            ""textBox_2"": {
              ""id"": ""textbox_page_2"",
              ""name"": ""secondPageField"",
              ""type"": ""string"",
              ""label"": ""Second page field"",
              ""widget"": ""textbox""
            }
          },
          ""layout"": [
            {
              ""type"": ""page"",
              ""id"": ""page_1"",
              ""name"": ""page_1"",
              ""pageTitle"": ""Page 1"",
              ""pageSubtitle"": """",
              ""children"": [
                { ""type"": ""field"", ""propertyId"": ""textBox"" }
              ]
            },
            {
              ""type"": ""page"",
              ""id"": ""page_2"",
              ""name"": ""page_2"",
              ""pageTitle"": ""Page 2"",
              ""pageSubtitle"": """",
              ""children"": [
                { ""type"": ""field"", ""propertyId"": ""textBox_2"" }
              ]
            }
          ],
          ""settings"": {
            ""name"": ""Wizard Form"",
            ""formType"": ""wizard"",
            ""showProgressbar"": true,
            ""progressbarPosition"": ""Bottom"",
            ""showThankYouPage"": true,
            ""showRestartButton"": true,
            ""restartButton"": [
              {
                ""label"": ""Restart form"",
                ""style"": ""success"",
                ""iconCss"": """",
                ""iconPosition"": ""Left"",
                ""disabled"": false
              }
            ]
          }
        }");
        return View();
    }
}
```

Bind it in the Razor view:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("form-builder-control")
    .Schema(ViewData["formSchema"])
    .Render())
```

Use a unique `id` and `name` for every page and field. Every child `propertyId` must match a key in `properties`.

## Design toolbar positioning

Set `DesignToolbarSettings` on the MVC helper to position the toolbar. Supported positions are `TopCenter`, `BottomCenter`, `TopLeft`, `TopRight`, `BottomLeft`, and `BottomRight`; orientation is `Horizontal` or `Vertical`. Use corner positions for vertical orientation.

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("form-builder-control")
    .DesignToolbarSettings(new DesignToolbarSettings
    {
        Orientation = ToolbarOrientation.Vertical,
        Position = ToolbarPosition.TopLeft
    })
    .Render())
```

The default placement is horizontal at `BottomCenter`. Toolbar placement affects the designer canvas, not the exported form schema.

## Import a complete schema

The import action accepts the entire form schema, including `properties`, `layout`, and `settings`; nested page, matrix, and dynamic panel structures must remain intact. Enable file selection in the import dialog with `EnableFileUploadImport(true)`:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("form-builder-control")
    .EnableFileUploadImport(true)
    .Schema(ViewData["formSchema"])
    .Render())
```

File upload is disabled by default. Existing paste/import behavior remains available when the setting is false. For matrix and dynamic panel schemas, see [Matrix and Dynamic Panel](matrix-and-dynamic-panel.md).
