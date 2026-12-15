# Matrix and Dynamic Panel

Use these schema patterns when an ASP.NET MVC form needs a matrix question or a repeatable field group. In both cases, keep field definitions in `properties` and layout order in `layout`:

- A matrix is a field definition referenced by a normal `{ "type": "field" }` layout node.
- A dynamic panel has a property definition and a `dynamicPanel` layout node; its `children` contain the fields repeated inside each panel.

## Matrix

Use `type: "matrix"` and `widget: "matrix"`. `matrixRows` is a list of row objects with stable `name` values and visible `label`s. `matrixOptions` is a list of column labels. Set `inputType` to the required response control.

```json
{
  "version": "0.1.0",
  "properties": {
    "matrix": {
      "id": "matrix_1797061495342_887",
      "name": "matrix_192",
      "type": "matrix",
      "label": "Matrix",
      "widget": "matrix",
      "inputType": "radio",
      "matrixRows": [
        { "name": "row1", "label": "Row 1" },
        { "name": "row_2", "label": "Row 2" },
        { "name": "row_3", "label": "Row 3" }
      ],
      "matrixOptions": ["Column 1", "Column 2", "Column 3"]
    },
    "submit": {
      "id": "default-submit-button",
      "name": "defaultSubmit",
      "type": "button",
      "label": "Submit",
      "buttonType": "submit",
      "widget": "button"
    }
  },
  "layout": [
    { "type": "field", "propertyId": "matrix" },
    { "type": "field", "propertyId": "submit" }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

The matrix is a field, not a container. Keep its layout node's `propertyId` equal to the key in `properties`.

## Dynamic panel

A dynamic panel models a repeatable group. Its property definition uses `type: "array"` and `widget: "dynamicPanel"`. The layout node uses `type: "dynamicPanel"` and includes `children` field nodes. Define each repeated field in the root `properties` object and refer to it by key:

```json
{
  "version": "0.1.0",
  "properties": {
    "dynamicPanel": {
      "id": "dynamicPanel_1797061528622_276",
      "name": "dynamicPanel_109",
      "type": "array",
      "label": "Dynamic Panel",
      "widget": "dynamicPanel",
      "viewType": "list"
    },
    "emailAddress": {
      "id": "textbox_1797061544335_328",
      "name": "emailAddress",
      "type": "string",
      "label": "Email Address",
      "textboxType": "email",
      "required": true,
      "widget": "textbox"
    },
    "password": {
      "id": "textbox_1797061544335_66",
      "name": "password",
      "type": "string",
      "label": "Password",
      "textboxType": "password",
      "required": true,
      "minLength": 6,
      "widget": "textbox"
    },
    "rememberMe": {
      "id": "checkbox_1797061544335_714",
      "name": "remember",
      "type": "boolean",
      "label": "Remember Me",
      "widget": "checkbox"
    },
    "submit": {
      "id": "default-submit-button",
      "name": "defaultSubmit",
      "type": "button",
      "label": "Submit",
      "buttonType": "submit",
      "widget": "button"
    }
  },
  "layout": [
    {
      "type": "dynamicPanel",
      "propertyId": "dynamicPanel",
      "children": [
        { "type": "field", "propertyId": "emailAddress" },
        { "type": "field", "propertyId": "password" },
        { "type": "field", "propertyId": "rememberMe" }
      ]
    },
    { "type": "field", "propertyId": "submit" }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

`viewType` controls the repeated panel presentation; this sample uses `"list"`. Keep repeated child field nodes inside the panel's `children`, not as siblings in the root layout.

## Load the schema in ASP.NET MVC

Use `JObject.Parse` when the schema contains extended field or layout properties. This passes the complete JSON structure through the MVC helper without requiring a C# model class for each node:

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
            ""matrix"": {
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
            ""dynamicPanel"": {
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
            }
          },
          ""layout"": [
            { ""type"": ""field"", ""propertyId"": ""matrix"" },
            {
              ""type"": ""dynamicPanel"",
              ""propertyId"": ""dynamicPanel"",
              ""children"": [
                { ""type"": ""field"", ""propertyId"": ""contactName"" },
                { ""type"": ""field"", ""propertyId"": ""contactEmail"" }
              ]
            }
          ],
          ""settings"": { ""name"": ""Feedback and Contacts"" }
        }");
        return View();
    }
}
```

Render the controller-provided schema:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("form-builder-control")
    .Schema(ViewData["formSchema"])
    .Render())
```

For wizard page schemas and design-time features, see [Interactive Authoring and Design](interactive-design-features.md). For the general schema model, see [Form Schema](form-schema.md).
