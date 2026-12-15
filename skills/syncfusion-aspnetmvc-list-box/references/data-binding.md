# Data Binding in ASP.NET MVC ListBox

## Table of Contents
- [Overview](#overview)
- [Local Data Binding](#local-data-binding)
  - [Array of Strings](#array-of-strings)
  - [Array of Objects](#array-of-objects)
  - [Complex Objects](#complex-objects)
- [Field Mapping](#field-mapping)
- [Remote Data Binding](#remote-data-binding)
- [DataManager Integration](#datamanager-integration)
- [Best Practices](#best-practices)

## Overview

The ListBox `DataSource` property accepts data in multiple formats:
- **Array of strings** - Simple list items
- **Array of objects** - Items with value/text mapping
- **Complex objects** - Nested hierarchical data
- **Remote data** - Via DataManager with REST endpoints

**Key Properties:**
- `DataSource` - Array of data items
- `Fields` - Maps data object properties to ListBox fields

| Field Property | Purpose | Example |
|----------------|---------|---------|
| `Text` | Display text in list | `text`, `name`, `title` |
| `Value` | Hidden value sent to server | `id`, `productId`, `code` |
| `GroupBy` | Property to group items by | `category`, `department` |
| `IconCss` | CSS class for item icon | `iconCss`, `icon` |
| `HtmlAttributes` | Additional HTML attributes | `customClass`, `data-*` |

**Important:** When binding complex data, fields MUST be mapped correctly, or selected items will be undefined.

## Local Data Binding

### Array of Strings

Simple string arrays work directly - both value and text use the same string.

**Controller:**
```csharp
public ActionResult Index()
{
    List<string> colors = new List<string>() 
    { 
        "Red", "Green", "Blue", "Yellow", "Orange"
    };
    ViewBag.ColorData = colors;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("colors")
    .DataSource((IEnumerable<string>)ViewBag.ColorData)
    .Render()
```

**Output:** Selectable list of color names
```
☐ Red
☐ Green
☐ Blue
☐ Yellow
☐ Orange
```

**Use Case:** Simple lists without additional metadata (colors, priorities, status values)

### Array of Objects

Objects with explicit text/value mapping for more control.

**Model:**
```csharp
public class Vehicle
{
    public int VehicleId { get; set; }      // Value
    public string VehicleName { get; set; } // Text
}
```

**Controller:**
```csharp
public ActionResult Index()
{
    List<object> vehicles = new List<object>
    {
        new { vehicleId = 1, vehicleName = "Audi A4" },
        new { vehicleId = 2, vehicleName = "BMW i8" },
        new { vehicleId = 3, vehicleName = "Ferrari FF" }
    };
    ViewBag.VehicleData = vehicles;
    return View();
}
```

**View with Field Mapping:**
```razor
@Html.EJS()
    .ListBox("vehicles")
    .DataSource((IEnumerable<object>)ViewBag.VehicleData)
    .Fields(f => f
        .Text("vehicleName")
        .Value("vehicleId")
    )
    .Render()
```

**Result on Selection:**
- Display: "Audi A4"
- Hidden Value: 1

**Why Map Fields:** Separates display text from actual values sent to server. User sees "Audi A4" but form submits value `1`.

### Complex Objects

Nested data structures with dot-notation field mapping.

**Model:**
```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    
    public Department Department { get; set; }
}

public class Department
{
    public string DepartmentName { get; set; }
}
```

**Controller:**
```csharp
public ActionResult Index()
{
    List<object> employees = new List<object>
    {
        new { 
            id = 1, 
            name = "John Doe",
            department = new { departmentName = "Engineering" }
        },
        new { 
            id = 2, 
            name = "Jane Smith",
            department = new { departmentName = "Marketing" }
        }
    };
    ViewBag.EmployeeData = employees;
    return View();
}
```

**View with Nested Field Mapping:**
```razor
@Html.EJS()
    .ListBox("employees")
    .DataSource((IEnumerable<object>)ViewBag.EmployeeData)
    .Fields(f => f
        .Text("department.departmentName")  // Nested access with dot notation
        .Value("id")
    )
    .Render()
```

**Result:** List shows department names grouped from nested objects

**Edge Case:** If nested property is null, the item displays as blank. Always validate data structure.

## Field Mapping

### Complete Field Configuration

Map multiple properties for rich item rendering:

```csharp
public ActionResult Index()
{
    List<object> items = new List<object>
    {
        new { 
            id = 1, 
            text = "Frontend",
            category = "Engineering",
            iconClass = "e-icons e-code"
        },
        new { 
            id = 2, 
            text = "Backend",
            category = "Engineering",
            iconClass = "e-icons e-database"
        }
    };
    ViewBag.ItemData = items;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<object>)ViewBag.ItemData)
    .Fields(f => f
        .Text("text")
        .Value("id")
        .GroupBy("category")
        .IconCss("iconClass")
    )
    .SortOrder(SortOrder.Ascending)
    .Render()
```

**Result:** Items grouped by category with icons:
```
Engineering
  🔗 Frontend
  💾 Backend
```

## Remote Data Binding

### DataManager with REST Endpoint

Fetch data from a server API:

**Controller Endpoint:**
```csharp
[HttpGet]
public JsonResult GetProducts()
{
    var products = new List<object>
    {
        new { productId = 101, productName = "Laptop", price = 1200 },
        new { productId = 102, productName = "Mouse", price = 25 },
        new { productId = 103, productName = "Keyboard", price = 75 }
    };
    return Json(products, JsonRequestBehavior.AllowGet);
}
```

**View with DataManager:**
```razor
@Html.EJS()
    .ListBox("products")
    .DataSource(ds => ds
        .Url(Url.Action("GetProducts", "Home"))
        .Adaptor(AdaptorType.JsonAdaptor)
    )
    .Fields(f => f
        .Text("productName")
        .Value("productId")
    )
    .Render()
```

**Key Points:**
- `Url()` - Server endpoint returning JSON array
- `Adaptor()` - Data format type (JsonAdaptor for standard JSON)
- ListBox automatically fetches and renders data

### OData Service Binding

For OData endpoints:

```razor
@Html.EJS()
    .ListBox("listbox")
    .DataSource(ds => ds
        .Url("https://api.example.com/odata/products")
        .Adaptor(AdaptorType.ODataAdaptor)
    )
    .Fields(f => f.Text("Name").Value("ID"))
    .Render()
```

## DataManager Integration

### Custom DataManager Configuration

```csharp
@Html.EJS()
    .ListBox("listbox")
    .DataSource(ds => ds
        .Url(Url.Action("GetData", "Home"))
        .Adaptor(AdaptorType.UrlAdaptor)
        .InsertUrl(Url.Action("Insert", "Home"))
        .UpdateUrl(Url.Action("Update", "Home"))
        .RemoveUrl(Url.Action("Delete", "Home"))
    )
    .Fields(f => f.Text("text").Value("id"))
    .Render()
```

**Use Cases:**
- Insert: Add new items
- Update: Modify selected items
- Remove: Delete items
- Real-time synchronization with server

## Best Practices

### 1. Validate Data Before Binding
```csharp
public ActionResult Index()
{
    var data = GetDataFromDatabase();
    
    if (data == null || data.Count == 0)
    {
        ViewBag.Message = "No items available";
        ViewBag.Data = new List<string>();
    }
    else
    {
        ViewBag.Data = data;
    }
    
    return View();
}
```

### 2. Handle Null/Empty Values
```razor
@if (ViewBag.Data != null && ((IEnumerable<object>)ViewBag.Data).Count() > 0)
{
    @Html.EJS()
        .ListBox("listbox")
        .DataSource((IEnumerable<object>)ViewBag.Data)
        .Fields(f => f.Text("name").Value("id"))
        .Render()
}
else
{
    <p>No data available to display.</p>
}
```

### 3. Use Consistent Data Types
❌ **Bad:** Mixing int and string values
```csharp
new { id = 1, text = "Item" },      // int id
new { id = "2", text = "Item" }     // string id - inconsistent
```

✅ **Good:** Consistent types
```csharp
new { id = 1, text = "Item" },
new { id = 2, text = "Item" }
```

### 4. Optimize Large Datasets
For 1000+ items, use remote binding with pagination:
```razor
@Html.EJS()
    .ListBox("listbox")
    .DataSource(ds => ds
        .Url(Url.Action("GetPagedData", "Home"))
        .Adaptor(AdaptorType.JsonAdaptor)
    )
    .AllowVirtualization(true)  // Enable virtual scrolling
    .Render()
```

### 5. Field Mapping Edge Cases

| Scenario | Solution |
|----------|----------|
| Null nested property | Validate before binding or use default values |
| Missing field in object | Will display blank - validate data schema |
| Circular references | Flatten data structure before binding |
| Very long text values | Use CSS to truncate with ellipsis |

## Common Binding Patterns

### Pattern 1: Static String Array
```csharp
// Simple options: status, priority, category
List<string> statuses = new List<string> { "Active", "Inactive", "Pending" };
ViewBag.Statuses = statuses;
```

### Pattern 2: Database Records
```csharp
// Fetch from DB and display
var customers = _context.Customers.ToList();
ViewBag.Customers = customers.Select(c => new { c.CustomerId, c.CustomerName });
```

### Pattern 3: Grouped by Category
```csharp
// Items grouped with GroupBy field
var products = products.GroupBy(p => p.Category)
    .SelectMany(g => g.Select(p => new { p.Id, p.Name, p.Category }));
```

### Pattern 4: Dynamic Remote Fetch
```razor
<!-- Fetch on page load or user action -->
@Html.EJS()
    .ListBox("listbox")
    .DataSource(ds => ds
        .Url(Url.Action("GetDynamicData", "Home"))
        .Adaptor(AdaptorType.JsonAdaptor)
    )
    .Render()
```

## Troubleshooting

**Items appear empty:** Check field mapping - ensure Text property exists in data

**Values are undefined:** Verify Value field is mapped to actual data property

**Remote data not loading:** Check URL endpoint returns valid JSON array format

**Grouped items not showing:** GroupBy property must exist in all data objects
