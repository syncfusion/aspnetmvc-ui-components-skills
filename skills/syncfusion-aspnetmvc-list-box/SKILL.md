---
name: syncfusion-aspnetmvc-list-box
description: "Implement the Syncfusion ASP.NET MVC ListBox component. Use this skill whenever the user needs to create a ListBox, add items, enable multi-select, configure data binding, implement sorting/grouping, drag-and-drop, filtering, or handle selection events. Includes single and multiple selection modes, local and remote data sources, accessibility features, and advanced patterns like dual-list boxes."
license: "SEE LICENSE IN license"
metadata:
  author: "Syncfusion"
  version: "36.1.28"
  category: "Dropdowns & Lists"
---

# Implementing Syncfusion ASP.NET MVC ListBox

The Syncfusion ListBox is a dropdown component that displays a list of items in a box with support for selection, sorting, grouping, filtering, and drag-and-drop operations. It's ideal for scenarios where users need to select one or multiple items from a predefined list.

## When to Use This Skill

- **Basic ListBox** - Creating a simple list of items with selection
- **Data Binding** - Binding local or remote data sources to populate items
- **Selection Modes** - Implementing single or multiple item selection
- **Sorting & Grouping** - Organizing items by categories or custom sort orders
- **Advanced Features** - Filtering items, enabling drag-drop, dual-list boxes
- **Styling & Customization** - Applying themes, custom icons, and templates
- **Accessibility** - Ensuring WCAG compliance and keyboard navigation
- **Integration** - Using ListBox in forms and handling change events

## Component Overview

**ListBox Key Features:**
- Single and multiple selection modes
- Local and remote data binding with field mapping
- Sorting and grouping capabilities
- Drag-and-drop with dual-list box pattern
- Filtering with custom predicates
- Icon and template support
- Accessibility (WCAG, keyboard navigation, ARIA)
- Theme customization and styling

## Documentation & Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installation and NuGet package setup
- Adding namespaces and CSS/JS references
- Basic ListBox implementation
- HTML helper syntax
- Your first ListBox example

### Data Binding
📄 **Read:** [references/data-binding.md](references/data-binding.md)
- Local data sources (string arrays, objects, complex objects)
- Field mapping configuration
- Remote data with DataManager
- Array of string vs. array of objects
- Complex nested data structures

### Selection Modes
📄 **Read:** [references/selection.md](references/selection.md)
- Single selection mode
- Multiple selection mode
- Select All functionality
- Change event handling
- Programmatic selection and access
- Selected items retrieval

### Sorting & Grouping
📄 **Read:** [references/sorting-and-grouping.md](references/sorting-and-grouping.md)
- Enabling sort functionality
- Grouping items by category
- Custom sort orders
- Group templates and rendering
- Sort mode configuration

### Drag & Drop
📄 **Read:** [references/drag-and-drop.md](references/drag-and-drop.md)
- Enabling drag-and-drop operations
- Dual-list box pattern (source → target)
- Drop zone configuration
- Disabled items during drag
- Custom drag-drop styling

### Advanced Features
📄 **Read:** [references/advanced-features.md](references/advanced-features.md)
- Filtering and searching items
- Icons and custom templates
- Accessibility (WCAG, keyboard shortcuts, ARIA attributes)
- Styling and theming
- Enabling/disabling items
- Virtual scrolling and performance (`EnableVirtualization(true)` with a fixed `Height`; no module injection needed)
- Form submission integration
- Common edge cases and troubleshooting

## Quick Start Example

```csharp
// HomeController.cs
public ActionResult Index()
{
    List<string> cars = new List<string>() 
    { 
        "Audi A4", "Bugatti Chiron", "Ferrari FF", "Koenigsegg CCR"
    };
    return View(cars);
}

// Index.cshtml (View)
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewData["Data"])
    .Render()
```

**Result:** A clickable list of cars where users can select items (multiple by default).

## Common Patterns

### Pattern 1: Multiple Selection with Label
```csharp
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewBag.Cars)
    .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple).ShowSelectAll(true))
    .Render()
```

### Pattern 2: Object Data with Field Mapping
```csharp
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<object>)ViewBag.Products)
    .Fields(f => f.Text("name").Value("productId"))
    .Render()
```

### Pattern 3: Sorted and Grouped
```csharp
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f.Text("text").GroupBy("category").Value("id"))
    .SortOrder(SortOrder.Ascending)
    .Render()
```

### Pattern 4: Dual-List Box (Drag from Source to Target)
```csharp
<!-- Source List -->
@Html.EJS()
    .ListBox("source")
    .DataSource((IEnumerable<object>)ViewBag.AvailableItems)
    .AllowDragAndDrop(true)
    .Scope("combined")
    .Render()

<!-- Target List -->
@Html.EJS()
    .ListBox("target")
    .AllowDragAndDrop(true)
    .Scope("combined")
    .Render()
```

## Key Properties

| Property | Type | Purpose |
|----------|------|---------|
| `DataSource` | IEnumerable | Items to display in the list |
| `Fields` | ListBoxFieldSettings | Maps data fields (Text, Value, GroupBy, IconCss) |
| `SelectionSettings` | ListBoxSelectionSettings | Configures selection mode and options |
| `SortOrder` | SortOrder | Ascending/Descending sort order |
| `AllowDragAndDrop` | bool | Enables drag-and-drop functionality |
| `Scope` | string | Groups multiple ListBox instances for drag-drop |
| `Enabled` | bool | Enables/disables the entire ListBox |

## Common Use Cases

1. **Multi-select Dropdown Replacement** - When you need to show all options visible
2. **Item Transfer Interface** - Dual-list box for moving items between categories
3. **Category Selector** - Grouped items by type or department
4. **Filtered Selection** - Dynamically filtered list based on user search
5. **Form Field** - ListBox within a form for structured data collection

## Related Skills
- [Implementing Syncfusion ASP.NET MVC Components](../../SKILL.md) - Other components and setup
