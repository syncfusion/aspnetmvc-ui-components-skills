# Selection in ASP.NET MVC ListBox

## Table of Contents
- [Overview](#overview)
- [Selection Modes](#selection-modes)
- [Single Selection Mode](#single-selection-mode)
- [Multiple Selection Mode](#multiple-selection-mode)
- [Select All Functionality](#select-all-functionality)
- [Handling Selection Events](#handling-selection-events)
- [Programmatic Selection](#programmatic-selection)
- [Getting Selected Values](#getting-selected-values)

## Overview

The ListBox supports two selection modes controlled via `SelectionSettings`:
- **Single** - Select one item at a time
- **Multiple** - Select multiple items (default behavior)

**Key Events:**
- `Change` - Fires when selection changes
- `Select` - Fires when item is selected (JavaScript)
- `Unselect` - Fires when item is deselected (JavaScript)

## Selection Modes

### Mode Property Values

| Mode | Behavior | Keyboard Shortcut | Use Case |
|------|----------|------------------|----------|
| `Single` | One item selected | Click item | Radio button alternative |
| `Multiple` | Multiple items selectable | Shift+Click, Ctrl+Click | Checkbox alternative |

**Default:** Multiple selection mode

## Single Selection Mode

Only one item can be selected at a time. Selecting a new item deselects the previous one.

### Implementation

**Controller:**
```csharp
public ActionResult Index()
{
    List<string> countries = new List<string>
    {
        "United States",
        "Canada",
        "Mexico",
        "Germany",
        "France",
        "India",
        "Japan"
    };
    ViewBag.Countries = countries;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("countries")
    .DataSource((IEnumerable<string>)ViewBag.Countries)
    .SelectionSettings(sel => sel
        .Mode(SelectionMode.Single)  // Single selection
    )
    .Render()
```

**Result:**
```
☐ United States
☑ Canada         ← Only this item selected
☐ Mexico
☐ Germany
```

Clicking "Germany" automatically deselects "Canada".

### Use Cases

- **Radio Button Replacement** - When you need single choice from many options
- **Country/State Selector** - Pick one location from list
- **Theme Selection** - Choose single theme from available themes
- **Menu Category** - Select one category to filter content

## Multiple Selection Mode

Multiple items can be selected simultaneously using keyboard modifiers.

### Implementation

**Controller:**
```csharp
public ActionResult Index()
{
    List<string> skills = new List<string>
    {
        "C#",
        "JavaScript",
        "Python",
        "SQL",
        "HTML",
        "CSS",
        "React",
        "Angular"
    };
    ViewBag.Skills = skills;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("skills")
    .DataSource((IEnumerable<string>)ViewBag.Skills)
    .SelectionSettings(sel => sel
        .Mode(SelectionMode.Multiple)  // Multiple selection (default)
    )
    .Render()
```

### Selection Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Click** | Select/deselect single item |
| **Shift + Click** | Select range from current to target |
| **Ctrl + Click** | Toggle individual items |
| **Arrow Keys** | Navigate between items |
| **Space** | Select/deselect focused item |
| **Ctrl + A** | Select all items |

### Example Workflow

```
Initial state:
☐ C#
☐ JavaScript
☐ Python
☐ SQL

User clicks "C#":
☑ C#
☐ JavaScript
☐ Python
☐ SQL

User Ctrl+Clicks "SQL":
☑ C#
☐ JavaScript
☐ Python
☑ SQL

User Shift+Clicks "Python":
☑ C#            (selected before)
☑ JavaScript    (range filled)
☑ Python        (click target)
☑ SQL           (selected before)
```

### Use Cases

- **Skills/Interests Selection** - Pick multiple relevant items
- **Multi-select Filters** - Filter by multiple categories
- **Bulk Operations** - Select multiple items for batch processing
- **Permission Assignment** - Grant multiple permissions to user
- **Feature Requests** - Select multiple features for product

## Select All Functionality

Show a "Select All" checkbox at the top of the list.

### Implementation

**View:**
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<string>)ViewBag.Items)
    .SelectionSettings(sel => sel
        .Mode(SelectionMode.Multiple)
        .ShowSelectAll(true)  // Enable Select All checkbox
    )
    .Render()
```

**Result:**
```
☐ [Select All]  ← Checkbox to select/deselect all
─────────────
☐ Item 1
☐ Item 2
☐ Item 3
☐ Item 4
```

**Behavior:**
- Clicking "Select All" checkbox selects/deselects ALL items
- Clicking "Select All" checkbox when mixed state → selects all
- Unchecking individual item updates "Select All" checkbox state

### Programmatic Select All

```csharp
// In JavaScript (client-side)
var listBoxInstance = document.getElementById('listbox').ej2_instances[0];
listBoxInstance.selectAll();      // Select all items
listBoxInstance.deselectAll();    // Deselect all items
```

## Handling Selection Events

### Change Event

Fires whenever selection changes (item selected or deselected).

**View with Event Handler:**
```razor
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewBag.Data)
    .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
    .Change("onSelectionChanged")  // Event handler name
    .Render()
```

**JavaScript Event Handler:**
```javascript
<script>
    function onSelectionChanged(args) {
        console.log("Selection changed");
        console.log("Selected items:", args.value);     // Array of selected values
        console.log("Selected indices:", args.index);   // Array of selected indices
        console.log("Selected text:", args.text);       // Array of selected text
        
        // Update UI or send to server
        var selectedValues = args.value;
        console.log("User selected: " + selectedValues.join(", "));
    }
</script>
```

### Complete Example: Form Submission with Selected Values

**Controller:**
```csharp
public ActionResult Index()
{
    List<string> languages = new List<string> 
    { "English", "Spanish", "French", "German", "Chinese" };
    ViewBag.Languages = languages;
    return View();
}

[HttpPost]
public ActionResult Submit(List<string> selectedLanguages)
{
    // selectedLanguages contains user's selections
    string message = $"User selected: {string.Join(", ", selectedLanguages)}";
    ViewBag.Message = message;
    return View("Index");
}
```

**View with Form:**
```razor
@using (Html.BeginForm("Submit", "Home", FormMethod.Post))
{
    <h2>Select Languages</h2>
    
    @Html.EJS()
        .ListBox("selectedLanguages")
        .DataSource((IEnumerable<string>)ViewBag.Languages)
        .SelectionSettings(sel => sel
            .Mode(SelectionMode.Multiple)
            .ShowSelectAll(true)
        )
        .Change("onLanguageSelectionChanged")
        .Render()
    
    <br />
    
    <button type="submit" class="btn btn-primary">Submit</button>
    
    @if (ViewBag.Message != null)
    {
        <p class="alert alert-success">@ViewBag.Message</p>
    }
}

<script>
    function onLanguageSelectionChanged(args) {
        console.log("Selected languages:", args.value);
    }
</script>
```

## Programmatic Selection

### Select Items by Index

```javascript
var listBoxInstance = document.getElementById('listbox').ej2_instances[0];

// Select single item by index
listBoxInstance.selectItemsByIndices([0]);

// Select multiple items by indices
listBoxInstance.selectItemsByIndices([0, 2, 4]);

// Deselect by index
listBoxInstance.deselectItemsByIndices([1]);
```

### Select Items by Value

```javascript
var listBoxInstance = document.getElementById('listbox').ej2_instances[0];

// Select by value
listBoxInstance.selectItemsByValue(["value1", "value2"]);

// Deselect by value
listBoxInstance.deselectItemsByValue(["value3"]);
```

### Get Currently Selected Items

```javascript
var listBoxInstance = document.getElementById('listbox').ej2_instances[0];

// Get selected values
var selectedValues = listBoxInstance.value;  // ["value1", "value2"]

// Get selected text
var selectedText = listBoxInstance.getSelectedItems();  
// Returns: { text: ["Item 1", "Item 2"], value: ["val1", "val2"] }

// Get selected indices
var selectedIndices = listBoxInstance.selectedItemsIndex;  // [0, 2]
```

### Example: Dynamic Selection on Button Click

```razor
<button type="button" onclick="selectSpecificItems()">Select Top 3</button>

<script>
    function selectSpecificItems() {
        var listBoxInstance = document.getElementById('listbox').ej2_instances[0];
        listBoxInstance.selectItemsByIndices([0, 1, 2]);  // Select first 3 items
        console.log("Selected:", listBoxInstance.value);
    }
</script>

@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewBag.Data)
    .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
    .Render()
```

## Getting Selected Values

### Retrieve in JavaScript

```javascript
var listBoxInstance = document.getElementById('listbox').ej2_instances[0];

// Get selected values array
var values = listBoxInstance.value;
console.log(values);  // ["value1", "value2", "value3"]

// Get selected items with text and value
var selectedItems = listBoxInstance.getSelectedItems();
console.log(selectedItems);
// { text: ["Item 1", "Item 2"], value: ["val1", "val2"] }
```

### Submit Selected Values via Form

```razor
@using (Html.BeginForm("ProcessSelection", "Home", FormMethod.Post))
{
    @Html.EJS()
        .ListBox("selectedItems")
        .DataSource((IEnumerable<object>)ViewBag.Items)
        .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
        .Render()
    
    <button type="submit">Submit</button>
}
```

ASP.NET MVC automatically binds the ListBox value to the form parameter:
```csharp
[HttpPost]
public ActionResult ProcessSelection(List<string> selectedItems)
{
    foreach (var item in selectedItems)
    {
        // Process each selected item
    }
    return View();
}
```

### With Complex Objects

```csharp
// Controller with complex data
public ActionResult Index()
{
    var products = new List<object>
    {
        new { productId = 1, productName = "Laptop" },
        new { productId = 2, productName = "Mouse" },
        new { productId = 3, productName = "Keyboard" }
    };
    ViewBag.Products = products;
    return View();
}

[HttpPost]
public ActionResult ProcessSelection(List<int> selectedItems)
{
    // selectedItems contains productIds: [1, 3]
    var selectedProducts = _db.Products.Where(p => selectedItems.Contains(p.ProductId));
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("selectedItems")
    .DataSource((IEnumerable<object>)ViewBag.Products)
    .Fields(f => f.Text("productName").Value("productId"))
    .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
    .Render()
```

## Common Patterns

### Pattern 1: Single Selection with Change Event
```razor
@Html.EJS()
    .ListBox("country")
    .DataSource((IEnumerable<string>)ViewBag.Countries)
    .SelectionSettings(sel => sel.Mode(SelectionMode.Single))
    .Change("onCountryChange")
    .Render()
```

### Pattern 2: Multiple Selection with Select All
```razor
@Html.EJS()
    .ListBox("permissions")
    .DataSource((IEnumerable<string>)ViewBag.Permissions)
    .SelectionSettings(sel => sel
        .Mode(SelectionMode.Multiple)
        .ShowSelectAll(true)
    )
    .Render()
```

### Pattern 3: Get Selected and Post to Server
```javascript
document.getElementById('submitButton').addEventListener('click', function() {
    var listBox = document.getElementById('listbox').ej2_instances[0];
    var selected = listBox.value;
    
    // Send via AJAX
    fetch('/Home/SaveSelection', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ selections: selected })
    });
});
```

## Edge Cases & Troubleshooting

| Issue | Solution |
|-------|----------|
| Selection not persisting after postback | Restore via SelectItemsByValue() in page load |
| Select All checkbox not visible | Ensure ShowSelectAll(true) and SelectionMode.Multiple |
| Change event firing too often | Debounce or batch updates |
| Selected values empty in form submission | Verify ListBox ID matches form field name |
| Shift+Click not working for range | Ensure Multiple selection mode enabled |
