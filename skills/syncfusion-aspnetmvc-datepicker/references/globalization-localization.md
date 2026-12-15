# Globalization & Localization — DatePicker (ASP.NET MVC)

## Culture Setup
Set thread or request culture in `Global.asax` or via middleware/plugin:

```csharp
Thread.CurrentThread.CurrentCulture = new CultureInfo("fr-FR");
Thread.CurrentThread.CurrentUICulture = new CultureInfo("fr-FR");
```

## Calendar Labels
DatePicker reads month/day names from culture. Ensure Syncfusion locale scripts are loaded for full localization.

## RTL Support
Wrap container in `dir="rtl"` and verify layout. Use Arabic or Hebrew locales for testing.

## Timezones
If the app stores UTC dates, convert on display and before saving to server.
