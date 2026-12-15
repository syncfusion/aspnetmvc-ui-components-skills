# Getting Started — DatePicker (ASP.NET MVC)

## Prerequisites
- ASP.NET MVC 5 application
- Syncfusion.EJ2.MVC5 NuGet package installed (v24.x+ recommended)

## Install

1. Package Manager Console:

```powershell
Install-Package Syncfusion.EJ2.MVC5
```

2. Or via NuGet UI in Visual Studio.

## Configuration

Add namespace in `Web.config` (Views section) or include `@using Syncfusion.EJ2` at top of views.

Register scripts and styles in `_Layout.cshtml`:

```html
@Html.EJS().ScriptManager()
<link href="~/Content/syncfusion/material.css" rel="stylesheet" />
<script src="~/Scripts/syncfusion/ej2.min.js"></script>
```

## Basic Example

Controller:

```csharp
public ActionResult Create() {
    var model = new AppointmentViewModel { AppointmentDate = DateTime.Today };
    return View(model);
}
```

View (Razor):

```csharp
@model AppointmentViewModel
@Html.EJS().DatePicker("AppointmentDate").Value(Model.AppointmentDate).Render()
```

## Common Issues
- Missing script manager leads to no popup — ensure `@Html.EJS().ScriptManager()` is present.
- Incorrect namespace errors — add `using` or Web.config entries.

## Where to go next
- `date-formats-and-parsing.md` for formatting and parsing options.
