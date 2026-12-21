---
name: syncfusion-aspnetmvc-datepicker
title: Implementing Syncfusion DatePicker (ASP.NET MVC)
platform: aspnetmvc
description: Guide to implement and customize the Syncfusion DatePicker component using the Syncfusion.EJ2.MVC5 HTML Helper API.
version: "36.1.28"
---

# Implementing DatePicker — ASP.NET MVC

This skill documents how to implement, configure, and customize the Syncfusion DatePicker in ASP.NET MVC applications using the `@Html.EJS()` fluent HTML Helper API. It covers setup, formatting, validation, events, globalization, and styling.

## Quick Links
- [Getting Started](references/getting-started.md)
- [Date Formats & Parsing](references/date-formats-and-parsing.md)
- [Date Ranges & Validation](references/date-ranges-and-validation.md)
- [Events & Interactions](references/events-and-interactions.md)
- [DatePicker Search Navigation](references/datepicker-search-navigation.md) — type a date to navigate the calendar (`EnableSearchNavigation`, `SearchNavigating`, `SearchNavigated`)
- [DateTimePicker Search Navigation](references/datetimepicker-search-navigation.md) — type a date and time to navigate the calendar, with the same properties and events
- [Globalization & Localization](references/globalization-localization.md)
- [Styling & Appearance](references/styling-and-appearance.md)

## When To Use
- You need a lightweight date input with calendar picker for MVC views.
- You prefer fluent HTML Helper API for server-side configuration.
- You need robust formatting, range validation, or localization.

## Quick Start (HTML Helper)

In your view:

```csharp
@using Syncfusion.EJ2
@Html.EJS().DatePicker("AppointmentDate")
    .Value(Model.AppointmentDate)
    .Min(DateTime.Today)
    .Max(DateTime.Today.AddDays(30))
    .Format("yyyy-MM-dd")
    .Render()
```

Ensure you include the script manager and styles in your layout:

```csharp
@Html.EJS().ScriptManager()
<link href="~/lib/syncfusion/styles/material.css" rel="stylesheet" />
```

## Common Patterns
- Start/End dependent pickers (StartDate/EndDate)
- Birthdate with age validation
- Multi-format input acceptance with server parsing

## Next Steps
Read `getting-started.md` for full installation steps and configuration.
