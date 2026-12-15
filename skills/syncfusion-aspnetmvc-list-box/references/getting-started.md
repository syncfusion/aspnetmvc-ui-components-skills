# Getting Started with ASP.NET MVC ListBox

## Table of Contents
- [Prerequisites](#prerequisites)
- [Install NuGet Package](#install-nuget-package)
- [Add Namespace](#add-namespace)
- [Add Stylesheet and Scripts](#add-stylesheet-and-scripts)
- [Register Script Manager](#register-script-manager)
- [Create First ListBox](#create-first-listbox)
- [Run the Application](#run-the-application)

## Prerequisites

Before getting started, ensure you have:
- **Visual Studio** 2015 or later
- **ASP.NET MVC** 5.0 or later
- **.NET Framework** 4.5.1 or later
- [System Requirements Reference](https://ej2.syncfusion.com/aspnetmvc/documentation/system-requirements)

## Install NuGet Package

### Step 1: Open NuGet Package Manager
1. In Visual Studio, go to **Tools → NuGet Package Manager → Manage NuGet Packages for Solution**
2. Search for `Syncfusion.EJ2.MVC5`

### Step 2: Install Package
```powershell
Install-Package Syncfusion.EJ2.MVC5 -Version 25.1.33
```

**Note:** Replace `25.1.33` with the latest version available on [NuGet.org](https://www.nuget.org/packages/Syncfusion.EJ2.MVC5)

**Dependencies:** The package automatically installs:
- `Newtonsoft.Json` (JSON serialization)
- `Syncfusion.Licensing` (License validation)

### Alternative: Syncfusion Project Templates
Use the **Syncfusion ASP.NET MVC Extension** for Visual Studio to create a pre-configured project:
- Automatically adds all required packages
- Pre-configures stylesheets and scripts
- Includes sample components

## Add Namespace

### Step 1: Locate Web.config in Views Folder
Open `~/Views/Web.config` (NOT the root Web.config)

### Step 2: Add Syncfusion.EJ2 Namespace
Find the `<namespaces>` section and add:

```xml
<configuration>
  <appSettings>
    <!-- existing settings -->
  </appSettings>
  <system.web.webPages.razor>
    <host factoryType="System.Web.Mvc.MvcWebRazorHostFactory, System.Web.Mvc, Version=5.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />
    <pages>
      <namespaces>
        <add namespace="System.Web.Mvc" />
        <add namespace="System.Web.Mvc.Ajax" />
        <add namespace="System.Web.Mvc.Html" />
        <add namespace="System.Web.Routing" />
        <!-- ADD THIS LINE -->
        <add namespace="Syncfusion.EJ2" />
      </namespaces>
    </pages>
  </system.web.webPages.razor>
</configuration>
```

**Why:** Allows you to use `@Html.EJS()` helper directly in views without fully qualifying the namespace.

## Add Stylesheet and Scripts

### Step 1: Open Layout File
Open `~/Views/Shared/_Layout.cshtml`

### Step 2: Add CSS and JS References in `<head>`
Insert inside the `<head>` tag:

```html
<head>
    <!-- Existing meta tags and styles -->
    
    <!-- Syncfusion CSS (choose one theme) -->
    <link rel="stylesheet" href="https://cdn.syncfusion.com/ej2/25.1.33/fluent.css" />
    
    <!-- Syncfusion JavaScript -->
    <script src="https://cdn.syncfusion.com/ej2/25.1.33/dist/ej2.min.js"></script>
</head>
```

### Available Themes
| Theme | URL |
|-------|-----|
| Fluent | `https://cdn.syncfusion.com/ej2/{version}/fluent.css` |
| Bootstrap 5 | `https://cdn.syncfusion.com/ej2/{version}/bootstrap5.css` |
| Material | `https://cdn.syncfusion.com/ej2/{version}/material.css` |
| Fabric | `https://cdn.syncfusion.com/ej2/{version}/fabric.css` |
| Tailwind CSS | `https://cdn.syncfusion.com/ej2/{version}/tailwind.css` |

**Alternative: Local Files or NPM Packages**
- Download theme files locally and reference them
- Install via npm: `npm install @syncfusion/ej2`
- Use bundler like Webpack for optimization

## Register Script Manager

### Step 1: Add ScriptManager at End of Body
In `~/Views/Shared/_Layout.cshtml`, add before closing `</body>`:

```html
<body>
    <!-- Your page content -->
    
    <!-- Syncfusion Script Manager (REQUIRED) -->
    @Html.EJS().ScriptManager()
</body>
```

**Why:** The `ScriptManager` initializes Syncfusion controls globally and manages dependencies.

## Create First ListBox

### Step 1: Create Data in Controller
```csharp
// Controllers/HomeController.cs
using System.Collections.Generic;
using System.Web.Mvc;

public class HomeController : Controller
{
    public ActionResult Index()
    {
        List<string> carList = new List<string>() 
        { 
            "Audi A4",
            "BMW i8", 
            "Bugatti Chiron", 
            "Ferrari FF", 
            "Koenigsegg CCR"
        };
        return View(carList);
    }
}
```

### Step 2: Create View with ListBox
```razor
<!-- Views/Home/Index.cshtml -->
@{
    ViewBag.Title = "ListBox Getting Started";
}

<h2>My First ListBox</h2>

@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewData[0])
    .Render()
```

### Step 3: Pass Data to View
Update controller to pass data via ViewBag:

```csharp
public ActionResult Index()
{
    List<string> carList = new List<string>() 
    { 
        "Audi A4",
        "BMW i8", 
        "Bugatti Chiron", 
        "Ferrari FF", 
        "Koenigsegg CCR"
    };
    ViewBag.CarData = carList;  // Pass via ViewBag
    return View();
}
```

Update view:
```razor
@Html.EJS()
    .ListBox("listbox")
    .DataSource((IEnumerable<string>)ViewBag.CarData)
    .Render()
```

## Run the Application

### Step 1: Build Solution
Press **Ctrl + Shift + B** to build the solution. Fix any compilation errors.

### Step 2: Start Debugging
Press **F5** (or Ctrl + F5 for without debugging) to run the application.

### Step 3: Verify Output
- The browser opens to your application
- Navigate to the page with the ListBox
- You should see a clickable list of cars
- Click items to select (multiple items selected by default with Shift/Ctrl)

**Expected Visual Result:**
```
┌─────────────────────┐
│ ☐ Audi A4          │
│ ☐ BMW i8           │
│ ☑ Bugatti Chiron   │ (selected with blue highlight)
│ ☐ Ferrari FF       │
│ ☐ Koenigsegg CCR   │
└─────────────────────┘
```

## Complete Example: Getting Started

**Full Controller + View Code:**

```csharp
// Controllers/HomeController.cs
public class HomeController : Controller
{
    public ActionResult Index()
    {
        List<string> vehicles = new List<string>() 
        { 
            "Audi A4",
            "BMW i8", 
            "Bugatti Chiron", 
            "Ferrari FF", 
            "Koenigsegg CCR",
            "McLaren F1",
            "Porsche 911",
            "Tesla Model S"
        };
        ViewBag.VehicleList = vehicles;
        return View();
    }
}
```

```razor
<!-- Views/Home/Index.cshtml -->
@{
    ViewBag.Title = "ListBox Demo";
}

<div class="demo-section">
    <h2>Vehicle Selection ListBox</h2>
    <p>Select one or more vehicles from the list below.</p>
    
    @Html.EJS()
        .ListBox("listbox")
        .DataSource((IEnumerable<string>)ViewBag.VehicleList)
        .Height("200px")
        .Render()
    
    <p><small>Select items using mouse click or keyboard (Shift+Click for range, Ctrl+Click for multiple)</small></p>
</div>

<style>
    .demo-section {
        padding: 20px;
        font-family: Arial, sans-serif;
    }
    
    #listbox {
        border: 1px solid #ccc;
        border-radius: 4px;
    }
</style>
```

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| ListBox not rendering | Verify ScriptManager is in _Layout.cshtml |
| Missing styles | Check CDN link version matches package version |
| Items not appearing | Ensure DataSource is passed and not empty |
| Razor syntax error | Verify Syncfusion.EJ2 namespace is in Views/Web.config |
| CDN not loading | Check internet connection or use local theme files |

## Next Steps

- **Data Binding:** Learn to bind complex data objects
- **Selection:** Configure single vs. multiple selection modes
- **Sorting & Grouping:** Organize items by categories
- **Advanced Features:** Add filtering, drag-drop, and customization
