# Sorting and Grouping in ASP.NET MVC ListBox

## Table of Contents
- [Overview](#overview)
- [Sorting Items](#sorting-items)
- [Grouping Items](#grouping-items)
- [Combining Sort and Group](#combining-sort-and-group)
- [Advanced Patterns](#advanced-patterns)

## Overview

ListBox provides two ways to organize items:
- **Sorting** - Order items alphabetically or by custom values (Ascending/Descending)
- **Grouping** - Categorize items under collapsible headers

**Key Properties:**
- `SortOrder` - Asc/Desc sort direction
- `Fields.GroupBy` - Property name to group by

## Sorting Items

### Sort Order Options

| Value | Behavior |
|-------|----------|
| `SortOrder.Ascending` | A-Z, 0-9 (default when enabled) |
| `SortOrder.Descending` | Z-A, 9-0 |
| `SortOrder.None` | Original order (no sorting) |

### Ascending Sort

Items displayed alphabetically A-Z.

**Controller:**
```csharp
public ActionResult Index()
{
    List<string> fruits = new List<string> 
    { 
        "Mango", "Apple", "Banana", "Orange", "Cherry", "Date"
    };
    ViewBag.Fruits = fruits;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("fruits")
    .DataSource((IEnumerable<string>)ViewBag.Fruits)
    .SortOrder(SortOrder.Ascending)
    .Render()
```

**Result (Sorted A-Z):**
```
☐ Apple
☐ Banana
☐ Cherry
☐ Date
☐ Mango
☐ Orange
```

### Descending Sort

Items displayed Z-A.

**View:**
```razor
@Html.EJS()
    .ListBox("fruits")
    .DataSource((IEnumerable<string>)ViewBag.Fruits)
    .SortOrder(SortOrder.Descending)
    .Render()
```

**Result (Sorted Z-A):**
```
☐ Orange
☐ Mango
☐ Date
☐ Cherry
☐ Banana
☐ Apple
```

### Sorting Complex Objects

Sort by specific field using `SortOrder`.

**Controller:**
```csharp
public ActionResult Index()
{
    List<object> employees = new List<object>
    {
        new { empId = 3, empName = "Charlie" },
        new { empId = 1, empName = "Alice" },
        new { empId = 2, empName = "Bob" }
    };
    ViewBag.Employees = employees;
    return View();
}
```

**View (Sort by Name):**
```razor
@Html.EJS()
    .ListBox("employees")
    .DataSource((IEnumerable<object>)ViewBag.Employees)
    .Fields(f => f
        .Text("empName")
        .Value("empId")
    )
    .SortOrder(SortOrder.Ascending)  // Sorts by Text field (empName)
    .Render()
```

**Result:**
```
☐ Alice
☐ Bob
☐ Charlie
```

**Important:** SortOrder sorts by the Text field. To sort by a different field, manually sort in controller:

```csharp
public ActionResult Index()
{
    var employees = new List<object>
    {
        new { empId = 3, empName = "Charlie", salary = 50000 },
        new { empId = 1, empName = "Alice", salary = 60000 },
        new { empId = 2, empName = "Bob", salary = 45000 }
    };
    
    // Sort by salary descending before passing to view
    var sorted = employees.OrderByDescending(e => e.salary).ToList();
    ViewBag.Employees = sorted;
    return View();
}
```

## Grouping Items

### Basic Grouping

Group items by a category field.

**Controller:**
```csharp
public ActionResult Index()
{
    List<object> items = new List<object>
    {
        new { id = 1, text = "Chrome", browser = "Modern" },
        new { id = 2, text = "Firefox", browser = "Modern" },
        new { id = 3, text = "Safari", browser = "Modern" },
        new { id = 4, text = "Internet Explorer", browser = "Legacy" },
        new { id = 5, text = "Opera", browser = "Modern" }
    };
    ViewBag.Browsers = items;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("browsers")
    .DataSource((IEnumerable<object>)ViewBag.Browsers)
    .Fields(f => f
        .Text("text")
        .Value("id")
        .GroupBy("browser")  // Group by browser category
    )
    .Render()
```

**Result (Grouped by Category):**
```
Modern
  ☐ Chrome
  ☐ Firefox
  ☐ Safari
  ☐ Opera
Legacy
  ☐ Internet Explorer
```

### Department Grouping Example

**Controller:**
```csharp
public ActionResult Index()
{
    var employees = new List<object>
    {
        new { id = 1, name = "Alice", dept = "Engineering" },
        new { id = 2, name = "Bob", dept = "Sales" },
        new { id = 3, name = "Charlie", dept = "Engineering" },
        new { id = 4, name = "Diana", dept = "HR" },
        new { id = 5, name = "Eve", dept = "Sales" }
    };
    ViewBag.Employees = employees;
    return View();
}
```

**View:**
```razor
@Html.EJS()
    .ListBox("employees")
    .DataSource((IEnumerable<object>)ViewBag.Employees)
    .Fields(f => f
        .Text("name")
        .Value("id")
        .GroupBy("dept")
    )
    .Render()
```

**Result:**
```
Engineering
  ☐ Alice
  ☐ Charlie
HR
  ☐ Diana
Sales
  ☐ Bob
  ☐ Eve
```

### Grouping with Icons

Enhance grouped display with icons per item.

**Controller:**
```csharp
public ActionResult Index()
{
    var items = new List<object>
    {
        new { id = 1, name = "File", category = "Office", icon = "e-icons e-file" },
        new { id = 2, name = "Excel", category = "Office", icon = "e-icons e-table" },
        new { id = 3, name = "Image", category = "Media", icon = "e-icons e-image" },
        new { id = 4, name = "Audio", category = "Media", icon = "e-icons e-music" }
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
        .Text("name")
        .Value("id")
        .GroupBy("category")
        .IconCss("icon")
    )
    .Render()
```

**Result:**
```
Office
  📄 File
  📊 Excel
Media
  🖼️ Image
  🎵 Audio
```

## Combining Sort and Group

### Grouped + Sorted

Both sorting and grouping active simultaneously.

**Controller:**
```csharp
public ActionResult Index()
{
    var products = new List<object>
    {
        new { id = 1, name = "Laptop", category = "Electronics", price = 999 },
        new { id = 2, name = "Phone", category = "Electronics", price = 699 },
        new { id = 3, name = "Chair", category = "Furniture", price = 199 },
        new { id = 4, name = "Desk", category = "Furniture", price = 299 },
        new { id = 5, name = "Monitor", category = "Electronics", price = 399 }
    };
    ViewBag.Products = products;
    return View();
}
```

**View (Group + Sort):**
```razor
@Html.EJS()
    .ListBox("products")
    .DataSource((IEnumerable<object>)ViewBag.Products)
    .Fields(f => f
        .Text("name")
        .Value("id")
        .GroupBy("category")
    )
    .SortOrder(SortOrder.Ascending)  // Items within each group sorted A-Z
    .Render()
```

**Result (Groups A-Z, items within groups A-Z):**
```
Electronics
  ☐ Laptop
  ☐ Monitor
  ☐ Phone
Furniture
  ☐ Chair
  ☐ Desk
```

### Sort Group Headers

Group headers follow source order unless manually sorted in controller.

**Controller (Pre-sorted):**
```csharp
public ActionResult Index()
{
    var items = new List<object>
    {
        // Explicitly order groups: Furniture first, then Electronics
        new { id = 1, name = "Chair", category = "Furniture" },
        new { id = 2, name = "Desk", category = "Furniture" },
        new { id = 3, name = "Laptop", category = "Electronics" },
        new { id = 4, name = "Monitor", category = "Electronics" }
    };
    ViewBag.Items = items;
    return View();
}
```

**Result (Groups in controller order):**
```
Furniture
  ☐ Chair
  ☐ Desk
Electronics
  ☐ Laptop
  ☐ Monitor
```

## Advanced Patterns

### Pattern 1: Category-based Navigation

**Controller:**
```csharp
public ActionResult Index()
{
    var courses = new List<object>
    {
        new { courseId = 1, courseName = "C# Basics", level = "Beginner" },
        new { courseId = 2, courseName = "Python Basics", level = "Beginner" },
        new { courseId = 3, courseName = "Advanced C#", level = "Advanced" },
        new { courseId = 4, courseName = "Web Dev", level = "Intermediate" }
    };
    ViewBag.Courses = courses;
    return View();
}
```

**View:**
```razor
<h3>Browse Courses by Level</h3>

@Html.EJS()
    .ListBox("courses")
    .DataSource((IEnumerable<object>)ViewBag.Courses)
    .Fields(f => f
        .Text("courseName")
        .Value("courseId")
        .GroupBy("level")
    )
    .SortOrder(SortOrder.Ascending)
    .Height("400px")
    .Render()
```

### Pattern 2: Dynamic Grouping

**Controller:**
```csharp
public ActionResult Index(string groupBy = "department")
{
    var employees = GetAllEmployees();
    
    // Group by selected field
    if (groupBy == "department")
    {
        // Already structured with dept field
    }
    else if (groupBy == "location")
    {
        // Could restructure or add location field
    }
    
    ViewBag.Employees = employees;
    ViewBag.GroupBy = groupBy;
    return View();
}
```

**View:**
```razor
<div>
    @Html.DropDownList("groupBy", new[] 
    {
        new SelectListItem { Text = "Department", Value = "dept" },
        new SelectListItem { Text = "Location", Value = "location" }
    }, new { onchange = "document.forms[0].submit();" })
</div>

@Html.EJS()
    .ListBox("employees")
    .DataSource((IEnumerable<object>)ViewBag.Employees)
    .Fields(f => f
        .Text("name")
        .Value("id")
        .GroupBy(ViewBag.GroupBy)
    )
    .Render()
```

### Pattern 3: Multiple Levels of Hierarchy

**Challenge:** ListBox grouping is single-level only

**Solution:** Show parent-child relationships with naming:

```csharp
var items = new List<object>
{
    new { id = 1, name = "├─ React", category = "JavaScript Frameworks" },
    new { id = 2, name = "├─ Vue", category = "JavaScript Frameworks" },
    new { id = 3, name = "├─ Spring Boot", category = "Java Frameworks" },
    new { id = 4, name = "└─ Hibernate", category = "Java Frameworks" }
};
```

**Result:**
```
Java Frameworks
  ├─ Spring Boot
  └─ Hibernate
JavaScript Frameworks
  ├─ React
  ├─ Vue
```

### Pattern 4: Sort Groups Alphabetically

**Controller (Sort group keys):**
```csharp
public ActionResult Index()
{
    var items = new List<object>
    {
        new { id = 1, name = "Item1", type = "Z-Type" },
        new { id = 2, name = "Item2", type = "A-Type" },
        new { id = 3, name = "Item3", type = "M-Type" }
    };
    
    // Sort by group key (type)
    var sorted = items.OrderBy(i => i.type).ToList();
    ViewBag.Items = sorted;
    return View();
}
```

**Result (Groups A-Z):**
```
A-Type
  ☐ Item2
M-Type
  ☐ Item3
Z-Type
  ☐ Item1
```

## Common Grouping Scenarios

| Scenario | GroupBy Field | Example |
|----------|---------------|---------|
| Products by Category | `category` | Electronics, Furniture |
| Employees by Department | `department` | Engineering, Sales |
| Courses by Level | `level` | Beginner, Intermediate, Advanced |
| Tasks by Status | `status` | Todo, In Progress, Done |
| Cities by State | `state` | California, Texas, New York |
| Users by Role | `role` | Admin, Editor, Viewer |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| GroupBy field not found | Verify field exists in all items |
| Groups appearing multiple times | Ensure consistent values in GroupBy field |
| Items not sorted within groups | Apply SortOrder after setting GroupBy |
| Empty groups showing | Filter data in controller before binding |
| Group headers too many | Consolidate GroupBy field values |
