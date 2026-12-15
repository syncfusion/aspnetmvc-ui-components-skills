# Advanced Features in ASP.NET MVC ListBox

## Table of Contents
- [Adding Items Dynamically](#adding-items-dynamically)
- [Filtering Items](#filtering-items)
- [Icons & Templates](#icons--templates)
- [Accessibility](#accessibility)
- [Styling & Theming](#styling--theming)
- [Enable/Disable Items](#enabledisable-items)
- [Virtual Scrolling](#virtual-scrolling)
- [Form Integration](#form-integration)
- [Edge Cases & Troubleshooting](#edge-cases--troubleshooting)

## Adding Items Dynamically

### Add Single Item

Add items programmatically to the ListBox at runtime.

**View with Button:**
```razor
<button type="button" onclick="addNewItem()">Add New Item</button>

@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<string>)ViewBag.Items)
    .Render()

<script>
    function addNewItem() {
        var listBox = document.getElementById('items').ej2_instances[0];
        
        // Add single item
        listBox.addItems(['New Item']);
        
        console.log("Item added. Total items: " + listBox.getItems().length);
    }
</script>
```

**Result:**
- "New Item" appears at the end of the list
- Item can be selected and used like other items

### Add Multiple Items

Add several items in one operation.

**Example: Add Skills**
```javascript
var listBox = document.getElementById('skills').ej2_instances[0];

var newSkills = [
    'TypeScript',
    'GraphQL',
    'Docker',
    'Kubernetes'
];

listBox.addItems(newSkills);
```

### Add with Object Data

Add complex data objects.

**View:**
```razor
<button onclick="addNewEmployee()">Add Employee</button>

@Html.EJS()
    .ListBox("employees")
    .DataSource((IEnumerable<object>)ViewBag.Employees)
    .Fields(f => f.Text("name").Value("id"))
    .Render()

<script>
    function addNewEmployee() {
        var listBox = document.getElementById('employees').ej2_instances[0];
        
        var newEmployee = {
            id: 999,
            name: "New Developer"
        };
        
        listBox.addItems([newEmployee]);
    }
</script>
```

### Add Items from External Source

Fetch and add items from server.

**Controller Endpoint:**
```csharp
[HttpGet]
public JsonResult GetNewItems()
{
    var items = new List<object>
    {
        new { id = 10, name = "Item 10" },
        new { id = 11, name = "Item 11" }
    };
    return Json(items, JsonRequestBehavior.AllowGet);
}
```

**JavaScript:**
```javascript
function addItemsFromServer() {
    var listBox = document.getElementById('items').ej2_instances[0];
    
    fetch('/Home/GetNewItems')
        .then(response => response.json())
        .then(data => {
            listBox.addItems(data);
            console.log('Items added from server');
        });
}
```

### Remove Items

Remove items from the ListBox.

**Remove by Index:**
```javascript
var listBox = document.getElementById('items').ej2_instances[0];

// Remove first item
listBox.removeItems([0]);

// Remove multiple by indices
listBox.removeItems([0, 2, 4]);
```

**Remove by Value:**
```javascript
var listBox = document.getElementById('items').ej2_instances[0];

// Remove specific values
listBox.removeItems(['value1', 'value2']);
```

**Remove All:**
```javascript
var listBox = document.getElementById('items').ej2_instances[0];

// Clear entire list
listBox.value = [];
listBox.refresh();
```

## Filtering Items

### Client-Side Filtering

Filter ListBox items dynamically as user types.

**View with Search Input:**
```razor
<div class="form-group">
    <label>Search Items</label>
    <input type="text" id="searchInput" class="form-control" placeholder="Type to filter...">
</div>

@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f
        .Text("name")
        .Value("id")
    )
    .Render()
```

**JavaScript Filtering Function:**
```javascript
document.getElementById('searchInput').addEventListener('keyup', function(e) {
    var searchText = e.target.value.toLowerCase();
    var listBox = document.getElementById('items').ej2_instances[0];
    var allItems = @Html.Raw(Json.Encode(ViewBag.Items));
    
    // Filter items
    var filtered = allItems.filter(item => 
        item.name.toLowerCase().includes(searchText)
    );
    
    // Update ListBox data
    listBox.dataSource = filtered;
    listBox.refresh();
});
```

**Result:** List dynamically updates as user types

### Server-Side Filtering with Remote Data

Fetch filtered results from server.

**Controller Endpoint:**
```csharp
[HttpGet]
public JsonResult SearchItems(string query)
{
    var items = _db.Items.Where(i => 
        i.Name.Contains(query) || i.Description.Contains(query)
    ).ToList();
    
    return Json(new { items = items }, JsonRequestBehavior.AllowGet);
}
```

**View with DataManager:**
```razor
<input type="text" id="filterInput" placeholder="Search..." />

@Html.EJS()
    .ListBox("items")
    .DataSource(ds => ds
        .Url(Url.Action("SearchItems", "Home"))
        .Adaptor(AdaptorType.JsonAdaptor)
        .Params(new string[] { "query", "" })
    )
    .Fields(f => f.Text("name").Value("id"))
    .Render()

<script>
    document.getElementById('filterInput').addEventListener('keyup', function(e) {
        var listBox = document.getElementById('items').ej2_instances[0];
        var dataSource = listBox.dataSource;
        
        // Update query parameter
        dataSource.baseUrl += '?query=' + e.target.value;
        dataSource.executeQuery(new ej.data.Query());
    });
</script>
```

### Filter with Custom Predicate

Apply custom business logic filtering.

```csharp
public ActionResult Index()
{
    var allItems = _db.Products.ToList();
    
    // Filter: only show items with price > 100 and in stock
    var filtered = allItems
        .Where(p => p.Price > 100 && p.InStock)
        .Select(p => new { p.ProductId, p.ProductName })
        .ToList();
    
    ViewBag.Items = filtered;
    return View();
}
```

## Icons & Templates

### Icon Support

Add icons to list items.

**Controller:**
```csharp
public ActionResult Index()
{
    var items = new List<object>
    {
        new { id = 1, name = "Home", icon = "e-icons e-home" },
        new { id = 2, name = "Settings", icon = "e-icons e-settings" },
        new { id = 3, name = "User", icon = "e-icons e-user" },
        new { id = 4, name = "Delete", icon = "e-icons e-delete" }
    };
    ViewBag.Items = items;
    return View();
}
```

**View with IconCss Field:**
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f
        .Text("name")
        .Value("id")
        .IconCss("icon")
    )
    .Render()
```

**Result:**
```
🏠 Home
⚙️ Settings
👤 User
🗑️ Delete
```

### Custom Templates

Render complex HTML for each item.

**View with ItemTemplate:**
```razor
@Html.EJS()
    .ListBox("employees")
    .DataSource((IEnumerable<object>)ViewBag.Employees)
    .Fields(f => f.Text("name").Value("id"))
    .ItemTemplate(@"<div class='emp-item'>
        <img src='${image}' alt='${name}' class='emp-avatar'>
        <div class='emp-details'>
            <div class='emp-name'>${name}</div>
            <div class='emp-role'>${role}</div>
        </div>
    </div>")
    .Render()
```

**CSS for Template:**
```css
.emp-item {
    display: flex;
    align-items: center;
    padding: 8px;
    gap: 10px;
}

.emp-avatar {
    width: 32px;
    height: 32px;
    border-radius: 50%;
}

.emp-details {
    flex: 1;
}

.emp-name {
    font-weight: bold;
    font-size: 14px;
}

.emp-role {
    font-size: 12px;
    color: #666;
}
```

**Controller Data:**
```csharp
var employees = new List<object>
{
    new { 
        id = 1, 
        name = "Alice", 
        role = "Senior Dev",
        image = "/images/alice.jpg"
    },
    new { 
        id = 2, 
        name = "Bob", 
        role = "UI Designer",
        image = "/images/bob.jpg"
    }
};
ViewBag.Employees = employees;
```

## Accessibility

### WCAG Compliance

The ListBox includes built-in accessibility features:
- Keyboard navigation (arrow keys, space, enter)
- ARIA attributes (role, aria-selected, aria-label)
- Screen reader support
- Focus indicators

**View (Standard approach):**
```razor
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewBag.Items)
    .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
    .Render()
```

The control automatically includes:
- `role="listbox"` on container
- `role="option"` on items
- `aria-selected` for selection state
- `aria-label` for item names

### Keyboard Navigation

| Key | Action |
|-----|--------|
| **Arrow Up/Down** | Navigate between items |
| **Space** | Select/deselect focused item |
| **Shift + Arrow** | Range selection |
| **Ctrl + A** | Select all |
| **Home** | Jump to first item |
| **End** | Jump to last item |

**Test Accessibility:**
```html
<!-- Use NVDA or JAWS screen reader -->
<!-- Tab to ListBox, use arrow keys to navigate -->
<!-- Verify items are announced with selection state -->
```

### Semantic HTML & Labels

Pair ListBox with label for clarity.

```razor
<div class="form-group">
    <label for="listbox">Select Options</label>
    @Html.EJS()
        .ListBox("listbox")
        .DataSource((IEnumerable<string>)ViewBag.Options)
        .Render()
</div>

<style>
    label {
        font-weight: bold;
        margin-bottom: 8px;
        display: block;
    }
</style>
```

### High Contrast Mode Support

Use theme that supports high contrast.

```razor
<!-- Add high contrast CSS -->
<link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/highcontrast.css">

<!-- Or detect system preference -->
@if (Request.Browser.Platform.Contains("Windows"))
{
    <!-- Reference high contrast if needed -->
}
```

## Styling & Theming

### Built-in Themes

Choose from predefined themes:

```razor
<!-- Fluent (Default) -->
<link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/fluent.css" />

<!-- Bootstrap 5 -->
<link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/bootstrap5.css" />

<!-- Material -->
<link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/material.css" />

<!-- Tailwind CSS -->
<link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/tailwind.css" />
```

### Custom CSS Styling

Override default styles for ListBox.

```css
/* Custom ListBox styling */
.e-listbox {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.e-listbox .e-list-item {
    padding: 12px 16px;
    border-bottom: 1px solid #eee;
}

.e-listbox .e-list-item:hover {
    background-color: #f5f5f5;
}

.e-listbox .e-list-item.e-active {
    background-color: #0078d4;
    color: white;
}

.e-listbox .e-list-item.e-disabled {
    opacity: 0.5;
    cursor: not-allowed;
}
```

### CSS Variables (Theme Customization)

```css
:root {
    --listbox-background: white;
    --listbox-text-color: #333;
    --listbox-hover-background: #f5f5f5;
    --listbox-selection-background: #0078d4;
    --listbox-selection-color: white;
    --listbox-border: 1px solid #ddd;
}

.e-listbox {
    background-color: var(--listbox-background);
    color: var(--listbox-text-color);
    border: var(--listbox-border);
}

.e-listbox .e-list-item.e-active {
    background-color: var(--listbox-selection-background);
    color: var(--listbox-selection-color);
}
```

## Enable/Disable Items

### Disable Individual Items

Prevent selection of specific items.

**Controller:**
```csharp
public ActionResult Index()
{
    var items = new List<object>
    {
        new { id = 1, text = "Available", enabled = true },
        new { id = 2, text = "Coming Soon", enabled = false },
        new { id = 3, text = "Available", enabled = true },
        new { id = 4, text = "Archived", enabled = false }
    };
    ViewBag.Items = items;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f
        .Text("text")
        .Value("id")
        .Disabled("enabled")  // Bind to enabled field
    )
    .Render()
```

**Result:**
```
☐ Available
☒ Coming Soon (grayed out, non-clickable)
☐ Available
☒ Archived (grayed out, non-clickable)
```

### Disable Entire ListBox

```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<string>)ViewBag.Items)
    .Enabled(false)  // Entire control disabled
    .Render()
```

## Virtual Scrolling

### Large Datasets (1000+ items)

Use virtual scrolling for performance.

Virtualization needs `EnableVirtualization(true)` and a fixed `Height`. Without a height, the ListBox renders every item. No module injection is needed.

**View:**
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f.Text("name").Value("id"))
    .EnableVirtualization(true)  // Render only the visible items
    .Height("400px")             // Required for virtualization
    .Render()
```

**Benefits:**
- Only visible items rendered in DOM
- Smooth scrolling for large lists
- Reduced memory usage

**Troubleshooting:**

| Issue | Cause | Fix |
|---|---|---|
| All items render, no virtualization | `Height` not set | Set a fixed height, for example `.Height("400px")` |
| Virtualization has no effect on a short list | List fits the viewport | Expected. Virtualization matters for large lists |

**Controller (Generate large dataset):**
```csharp
public ActionResult Index()
{
    var items = Enumerable.Range(1, 10000)
        .Select(i => new { id = i, name = $"Item {i}" })
        .ToList();
    
    ViewBag.Items = items;
    return View();
}
```

## Form Integration

### Submit Selected Items

Pass selected items to server via form.

**Form with Hidden Input:**
```razor
@using (Html.BeginForm("ProcessSelection", "Home", FormMethod.Post))
{
    <h3>Select Permissions</h3>
    
    @Html.EJS()
        .ListBox("permissions")
        .DataSource((IEnumerable<string>)ViewBag.Permissions)
        .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
        .Change("updateHiddenInput")
        .Render()
    
    <!-- Hidden input to store selections -->
    <input type="hidden" name="selectedPermissions" id="selectedPermissions">
    
    <button type="submit" class="btn btn-primary">Save</button>
}

<script>
    function updateHiddenInput() {
        var listBox = document.getElementById('permissions').ej2_instances[0];
        var selected = listBox.value.join(',');
        document.getElementById('selectedPermissions').value = selected;
    }
    
    // Update on page load
    updateHiddenInput();
</script>
```

**Controller:**
```csharp
[HttpPost]
public ActionResult ProcessSelection(string selectedPermissions)
{
    var permissions = selectedPermissions.Split(',');
    // Process permissions
    return View();
}
```

### Auto-Save to Server

Save selections without form submission.

```javascript
var autoSaveTimeout;

document.getElementById('listbox').addEventListener('change', function(args) {
    clearTimeout(autoSaveTimeout);
    
    autoSaveTimeout = setTimeout(function() {
        var listBox = document.getElementById('listbox').ej2_instances[0];
        var selected = listBox.value;
        
        fetch('/Home/AutoSave', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ selections: selected })
        }).then(r => r.json())
          .then(data => console.log('Auto-saved'));
    }, 1000); // Save 1 second after last change
});
```

**Controller:**
```csharp
[HttpPost]
public JsonResult AutoSave(List<string> selections)
{
    // Save to database immediately
    _userPreferences.SetSelections(User.Identity.Name, selections);
    return Json(new { success = true });
}
```

## Edge Cases & Troubleshooting

### Issue: Selection Lost After Page Refresh

**Solution:** Restore selection from server state

```csharp
public ActionResult Index()
{
    var userSelections = _db.UserSelections
        .Where(u => u.UserId == User.Identity.Name)
        .Select(u => u.SelectedId)
        .ToList();
    
    ViewBag.Items = allItems;
    ViewBag.PreviousSelections = userSelections;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("items")
    .DataSource((IEnumerable<object>)ViewBag.Items)
    .Fields(f => f.Text("name").Value("id"))
    .SelectionSettings(sel => sel.Mode(SelectionMode.Multiple))
    .Render()

<script>
    window.addEventListener('load', function() {
        var listBox = document.getElementById('items').ej2_instances[0];
        var previousSelections = @Html.Raw(Json.Encode(ViewBag.PreviousSelections));
        listBox.selectItemsByValue(previousSelections);
    });
</script>
```

### Issue: Performance Degradation with 10000+ Items

**Solution:** Use virtual scrolling + server-side data

```razor
@Html.EJS()
    .ListBox("items")
    .DataSource(ds => ds
        .Url(Url.Action("GetPagedItems", "Home"))
        .Adaptor(AdaptorType.JsonAdaptor)
    )
    .EnableVirtualization(true)
    .Height("400px")
    .Render()
```

### Issue: Accessibility Warnings in Browser

**Solution:** Ensure proper label association

```razor
<div class="form-group">
    <label for="mylistbox">Select Items</label>
    @Html.EJS()
        .ListBox("mylistbox")
        .DataSource((IEnumerable<string>)ViewBag.Items)
        .Render()
</div>
```

### Issue: Styled ListBox Items Not Rendering

**Solution:** Ensure CSS classes are applied correctly

```csharp
var items = new List<object>
{
    new { id = 1, name = "Important", cssClass = "priority-high" },
    new { id = 2, name = "Normal", cssClass = "priority-normal" }
};
```

**CSS:**
```css
.e-listbox .priority-high {
    background-color: #ffe6e6;
    font-weight: bold;
}

.e-listbox .priority-normal {
    background-color: #f0f0f0;
}
```

## Common Advanced Patterns

| Pattern | Use Case | Implementation |
|---------|----------|-----------------|
| Search + Filter | Quick item lookup | Client/server-side filtering |
| Custom templates | Rich item display | ItemTemplate with HTML |
| Icon support | Visual categorization | IconCss field mapping |
| Virtual scrolling | Large datasets | EnableVirtualization(true) |
| Auto-save | Real-time sync | Debounced AJAX on change |
| Keyboard nav | Accessibility | Built-in (arrow keys, space) |
| Conditional disable | Business rules | Bind disabled field |
| Form integration | Data submission | Hidden input or model binding |

## Performance Tips

1. **Use virtual scrolling** for 1000+ items
2. **Filter on server** for large datasets
3. **Lazy load** remote data on scroll
4. **Debounce** search/filter input
5. **Cache** frequently-used lists
6. **Limit** items displayed initially (show 100, lazy load more)
