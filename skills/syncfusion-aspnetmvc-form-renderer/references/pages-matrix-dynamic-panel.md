# Pages, Matrix, and Dynamic Panel

The ASP.NET MVC Form Renderer consumes these structures from the same schema object passed to `.Schema(...)`. Keep all field definitions in root `properties`; use `layout` to place fields and containers.

## Wizard pages

Use `page` nodes in `layout` for multi-step forms. A page may set `pageTitle` and `pageSubtitle`; its `children` contain field or container nodes that reference root property keys. Set `settings.formType` to `"wizard"`:

```json
{
  "version": "0.1.0",
  "properties": {
    "firstName": {
      "id": "textbox_first_name",
      "name": "firstName",
      "type": "string",
      "label": "First Name",
      "widget": "textbox"
    },
    "email": {
      "id": "textbox_email",
      "name": "email",
      "type": "string",
      "label": "Email Address",
      "widget": "textbox"
    }
  },
  "layout": [
    {
      "type": "page",
      "id": "page_contact",
      "name": "contact",
      "pageTitle": "Contact",
      "pageSubtitle": "Your contact details",
      "children": [
        { "type": "field", "propertyId": "firstName" },
        { "type": "field", "propertyId": "email" }
      ]
    }
  ],
  "settings": {
    "name": "Contact Form",
    "formType": "wizard"
  }
}
```

The page node controls placement, not field definitions. Every page child `propertyId` must match a key in `properties`.

## Matrix

A matrix is a field using `type: "matrix"` and `widget: "matrix"`. Set `inputType` to the response control, provide row objects with stable `name` and display `label` values in `matrixRows`, and provide column labels in `matrixOptions`.

```json
{
  "matrix": {
    "id": "matrix_satisfaction",
    "name": "satisfaction",
    "type": "matrix",
    "label": "Satisfaction",
    "widget": "matrix",
    "inputType": "radio",
    "matrixRows": [
      { "name": "service", "label": "Service" },
      { "name": "quality", "label": "Quality" }
    ],
    "matrixOptions": ["Poor", "Good", "Excellent"]
  }
}
```

Add it to `layout` as an ordinary field node: `{ "type": "field", "propertyId": "matrix" }`.

## Dynamic panel

A dynamic panel models repeated instances of a group. Its property uses `type: "array"` and `widget: "dynamicPanel"`. Its layout node uses `type: "dynamicPanel"` and places repeated fields in `children`. Define those child fields in root `properties`:

```json
{
  "properties": {
    "contacts": {
      "id": "dynamicPanel_contacts",
      "name": "contacts",
      "type": "array",
      "label": "Contacts",
      "widget": "dynamicPanel",
      "viewType": "list"
    },
    "contactName": {
      "id": "textbox_contact_name",
      "name": "contactName",
      "type": "string",
      "label": "Contact Name",
      "widget": "textbox"
    },
    "contactEmail": {
      "id": "textbox_contact_email",
      "name": "contactEmail",
      "type": "string",
      "label": "Contact Email",
      "textboxType": "email",
      "widget": "textbox"
    }
  },
  "layout": [
    {
      "type": "dynamicPanel",
      "propertyId": "contacts",
      "children": [
        { "type": "field", "propertyId": "contactName" },
        { "type": "field", "propertyId": "contactEmail" }
      ]
    }
  ]
}
```

The sample uses `viewType: "list"`. Keep the repeated field nodes inside the panel's `children`; do not move their definitions out of root `properties`.

## Complete ASP.NET MVC example

`JObject.Parse` preserves the full schema shape, including page and dynamic-panel children, without requiring a custom C# class for every layout node. This controller example creates a two-page wizard with a matrix on the first page and a repeatable contact group on the second:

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
            ""satisfaction"": {
              ""id"": ""matrix_satisfaction"",
              ""name"": ""satisfaction"",
              ""type"": ""matrix"",
              ""label"": ""Satisfaction"",
              ""widget"": ""matrix"",
              ""inputType"": ""radio"",
              ""matrixRows"": [
                { ""name"": ""service"", ""label"": ""Service"" },
                { ""name"": ""quality"", ""label"": ""Quality"" }
              ],
              ""matrixOptions"": [""Poor"", ""Good"", ""Excellent""]
            },
            ""contacts"": {
              ""id"": ""dynamicPanel_contacts"",
              ""name"": ""contacts"",
              ""type"": ""array"",
              ""label"": ""Contacts"",
              ""widget"": ""dynamicPanel"",
              ""viewType"": ""list""
            },
            ""contactName"": {
              ""id"": ""textbox_contact_name"",
              ""name"": ""contactName"",
              ""type"": ""string"",
              ""label"": ""Contact Name"",
              ""widget"": ""textbox""
            },
            ""contactEmail"": {
              ""id"": ""textbox_contact_email"",
              ""name"": ""contactEmail"",
              ""type"": ""string"",
              ""label"": ""Contact Email"",
              ""textboxType"": ""email"",
              ""widget"": ""textbox""
            },
            ""submit"": {
              ""id"": ""submit_button"",
              ""name"": ""submit"",
              ""type"": ""button"",
              ""label"": ""Submit"",
              ""buttonType"": ""submit"",
              ""widget"": ""button""
            }
          },
          ""layout"": [
            {
              ""type"": ""page"",
              ""id"": ""page_feedback"",
              ""name"": ""feedback"",
              ""pageTitle"": ""Feedback"",
              ""pageSubtitle"": """",
              ""children"": [
                { ""type"": ""field"", ""propertyId"": ""satisfaction"" }
              ]
            },
            {
              ""type"": ""page"",
              ""id"": ""page_contacts"",
              ""name"": ""contactsPage"",
              ""pageTitle"": ""Contacts"",
              ""pageSubtitle"": """",
              ""children"": [
                {
                  ""type"": ""dynamicPanel"",
                  ""propertyId"": ""contacts"",
                  ""children"": [
                    { ""type"": ""field"", ""propertyId"": ""contactName"" },
                    { ""type"": ""field"", ""propertyId"": ""contactEmail"" }
                  ]
                },
                { ""type"": ""field"", ""propertyId"": ""submit"" }
              ]
            }
          ],
          ""settings"": {
            ""name"": ""Feedback Form"",
            ""formType"": ""wizard""
          }
        }");
        return View();
    }
}
```

Render the schema and handle submission in the Razor view:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormRenderer

@Html.EJS().FormRenderer("form-renderer-control")
    .Schema(ViewData["formSchema"])
    .Submit("onSubmit")
    .Render()

<script>
    function onSubmit(args) {
        if (args && args.isValid) {
            console.log(args.data);
        }
    }
</script>
```

For the full field inventory and other containers, see [Form Schema](form-schema.md).
