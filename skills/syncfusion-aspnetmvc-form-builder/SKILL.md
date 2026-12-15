---
name: syncfusion-aspnetmvc-form-builder
description: Comprehensive guide to implementing, configuring, and customizing Syncfusion ASP.NET MVC Form Builder forms. Use when creating an MVC HTML Helper form designer, loading an initial schema, configuring Form Builder properties, choosing toolbox fields, defining Razor templates, editing field properties inline, using AI-assisted authoring or wizard paging, previewing JSON, importing or exporting complete schemas, or preparing a schema for Form Renderer. Read the schema references for matrix and dynamic panel components, validation, conditions, expressions, dependent dropdowns, dynamic ranges, remote data, and Data Grid fields.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
---

# Syncfusion ASP.NET MVC Form Builder

Use this skill when a user needs to create, troubleshoot, or extend an editable ASP.NET MVC form with the Syncfusion Form Builder. The Form Builder is a visual designer that produces a schema-driven form definition: users can drag fields onto a canvas, configure them in the property panel, preview the result, and export the schema for use with Form Renderer.

## When to use this skill

Use this skill when the user needs to:

- create an ASP.NET MVC application and install the `Syncfusion.EJ2.MVC5` NuGet package
- render a visual form designer with a toolbox, canvas, property panel, code view, and preview
- load an initial form through the `schema` property
- define fields in `properties`, arrange them in `layout`, and set form-wide `settings`
- configure Form Builder properties such as export, preview, persistence, RTL, mode, templates, and toolbox items
- choose fields from Basic, Advanced, and Layout toolbox categories
- customize field properties, add or hide property-panel entries, and refresh the designer
- enable AI-assisted form creation or inline editing of field text
- create wizard-style, multi-page forms and position the design toolbar on the canvas
- define custom toolbox templates and synchronize template values with `setFieldValue`
- handle field drag-start, drag-over, drop, and property-changed events
- review, copy, import a complete schema (including optional file upload), or export a generated JSON schema
- define matrix fields and repeatable dynamic panel groups in a schema
- prepare schemas containing validation, conditions, expressions, dependent dropdowns, dynamic ranges, remote data, or Data Grid fields

This skill is for designing and editing forms. Use the ASP.NET MVC Form Renderer skill when the primary task is rendering a finished schema for end users, handling submitted values, or configuring renderer form actions.

## Documentation and Navigation Guide

### Component API and Events
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- All Form Builder properties, types, and defaults
- Simple and Developer modes
- `schema`, export, preview, persistence, RTL, templates, and toolbox configuration
- AI Assistant settings, inline editing, paging, design toolbar, and file-upload import
- Field drag-start, drag-over, drop, and property-changed event payloads

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- MVC project setup, namespace registration, CDN resources, and ScriptManager
- Basic Form Builder usage
- Binding the form schema to the component
- Minimal working example for authoring a form

### Schema and Initial Form Setup
📄 **Read first:** [references/form-schema.md](references/form-schema.md)
- The `schema` property and root schema structure
- Field definitions in `properties` and rendering order in `layout`
- Form settings, supported widgets, and layout containers
- Matching each requested field to its documented `widget` and `type`
- Matrix fields and dynamic panel layout/schema relationships

When a customer asks for an ASP.NET MVC Form Builder with an initial form, create the HTML Helper setup from `references/getting-started.md`, then define the initial C# schema using `references/form-schema.md`. Read the following references when the requested schema needs the corresponding behavior:

- **Validation rules:** [references/validations.md](references/validations.md)
- **Conditional behavior:** [references/conditions.md](references/conditions.md)
- **Calculated values:** [references/expressions.md](references/expressions.md)
- **Dependent dropdowns:** [references/dependent-dropdown.md](references/dependent-dropdown.md)
- **Dynamic numeric/date/time bounds:** [references/min-max-range.md](references/min-max-range.md)
- **Remote dropdown, multiselect, or checkbox-group data:** [references/remote-data-binding-in-components.md](references/remote-data-binding-in-components.md)
- **Data Grid fields and data sources:** [references/data-grid-features.md](references/data-grid-features.md)
- **Matrix and repeatable dynamic panels:** [references/matrix-and-dynamic-panel.md](references/matrix-and-dynamic-panel.md)

### Interactive Authoring and Design
📄 **Read:** [references/interactive-design-features.md](references/interactive-design-features.md)
- AI Assistant helper settings, prompt event, and a deterministic MVC callback sample
- Injectable Inline Editing and canvas text editing
- Wizard page schema, page toolbar actions, progress-bar placement, and `formType: "wizard"`
- Wizard thank-you page and restart-button settings
- Design toolbar orientation and position
- Complete-schema import and `EnableFileUploadImport`

### Field Components Panel
📄 **Read:** [references/field-components-panel.md](references/field-components-panel.md)
- Fields and Templates tabs
- Basic, Advanced, and Layout categories
- Matrix and Dynamic Panel toolbox components; toolbar-created wizard pages
- Search/filter behavior and toolbox customizations
- Custom template libraries and `formTemplates`

### Property Panel
📄 **Read:** [references/property-panel.md](references/property-panel.md)
- When the panel appears for selected fields
- Display, Validation, Conditions, Layout, and Data tabs
- `setProperty` and `getProperty` patterns
- Auto-save and property refresh behaviors

### Preview and JSON
📄 **Read:** [references/preview-tab.md](references/preview-tab.md)
- Preview tab workflow
- Disabling preview with `enablePreview`
- JSON schema review and copy actions

### Templates
📄 **Read:** [references/templates.md](references/templates.md)
- Defining custom toolbox templates with `ToolboxItemSetting`
- Using `templateId` during export
- Mapping third-party components to the schema

### Form Settings
📄 **Read:** [references/form-settings.md](references/form-settings.md)
- Global form title and width
- Layout-level settings like Hide Label, Size, and Float Label Type
- Applying form-wide configuration without affecting individual fields

### Export and Import
📄 **Read:** [references/export-import.md](references/export-import.md)
- Exporting the schema for Form Renderer reuse
- Importing an existing schema back into Form Builder
- Importing a complete schema and enabling file upload with `EnableFileUploadImport`
- Disabling export with `allowExport`

## Quick Start

1. Install the package:

```bash
Install-Package Syncfusion.EJ2.MVC5
```

2. Render the HTML Helper and bind an initial schema:

```cshtml
@using Syncfusion.EJ2
@using Syncfusion.EJ2.FormBuilder

@(Html.EJS().FormBuilder("form-builder-control")
    .Schema(ViewData["formSchema"])
    .Render())
```

For a multiline fluent helper chain, use the explicit Razor expression `@(Html...)` and close it after `.Render()`. The implicit `@Html...` expression is single-line in ASP.NET MVC 5; a newline ends that expression.

3. Run the MVC application, then use the toolbox and property panel to edit the form. Read [references/getting-started.md](references/getting-started.md) for package setup, namespace and CDN resources, ScriptManager, and the complete initial setup.

## Common Patterns

### Customizing the toolbox
Use `toolboxCategories` to control which field types appear in the toolbox and in which category they are grouped.

```csharp
var toolboxCategories = new List<ToolboxCategories>
{
  new ToolboxCategories
  {
    Category = "basic",
    Items = new[] { "textbox", "textarea" }
  },
  new ToolboxCategories
  {
    Category = "advanced",
    Items = new[] { "date", "dateRange" }
  },
  new ToolboxCategories
  {
    Category = "layout",
    Items = new[] { "panel", "card" }
  }
};

@(Html.EJS().FormBuilder("form-builder-control")
  .ToolboxCategories(toolboxCategories)
  .Render())
```

### Adding a property dynamically
Use `setProperty` to add a custom property to a widget and `refresh()` to update the panel.

```ts
var formBuilder = document.getElementById('form-builder-control').ej2_instances[0];
formBuilder.setProperty('textarea', {
  key: 'enableRtl',
  label: 'Enable RTL',
  type: 'boolean',
  default: false
});
```

### Registering a custom template
Define a third-party custom control with `ToolboxItemSetting` and a Razor template.

```cshtml
@(Html.EJS().FormBuilder("form-builder-control")
  .ToolboxItems(toolboxItems)
  .Render())
```

### Using preview and JSON output
Switch to the Preview tab to validate layout and interactions, then open the JSON tab to inspect the exported schema and copy it for use in Form Renderer.

## Common patterns

- Keep every field in `properties` and reference it from `layout` using its `propertyId`.
- Matrix fields are property definitions with ordinary field layout nodes; dynamic panels use a `dynamicPanel` layout node whose child fields reference root `properties`.
- Wizard pages are `page` nodes in `layout`; retain `settings.formType: "wizard"` and keep every page child reference valid.
- Give each field a stable unique `name` and `id`; use the documented `id` and `name` references for conditions, expressions, and dependent data.
- Match each requested field's `widget` and `type` to the supported schema inventory in [references/form-schema.md](references/form-schema.md).
- Use `toolboxCategories` or `toolboxItems` to control the fields available in the visual toolbox.
- Use `formTemplates` for reusable complete schemas and custom toolbox templates for third-party controls.
- Validate the form in Preview, inspect the JSON tab, and export only after the schema and layout are correct.

## Implementation checklist

When building or fixing a Form Builder form, confirm:

- the `Syncfusion.EJ2.MVC5` package, namespace, CDN resources, and ScriptManager are configured
- the `schema` value is an object, JSON string, or supported schema instance
- every field has a unique `name`, stable `id`, supported `widget`, and matching `type`
- every `layout` field node references a valid `propertyId`
- matrix rows/columns, dynamic panel children, and page children use the schema shapes documented in their references
- wizard page schemas preserve `settings.formType: "wizard"`
- layout containers remain in `layout`, while their child fields remain in `properties`
- validation, conditions, expressions, ranges, and data sources use the documented reference shape
- custom templates use `ToolboxItemSetting` and a matching template identifier
- AI Assistant and inline-editing helper settings are enabled when requested, and the AI prompt callback is configured
- file-based schema import is enabled only when needed with `EnableFileUploadImport`
- `DesignToolbarSettings` matches the requested orientation and canvas position
- preview and export are enabled or disabled according to the requested workflow
- HTML Helper values are passed through `ViewData` or controller model properties

## Typical workflows

- Start by creating the base schema and loading it into the builder.
- Use toolbox categories and predefined templates to structure the form design.
- Edit field properties in the right pane for validation, layout, and display behavior.
- Validate the final form in Preview before exporting the schema.
- Reimport the schema later to continue editing or adjust a generated form.
