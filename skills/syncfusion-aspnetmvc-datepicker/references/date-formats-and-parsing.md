# Date Formats & Parsing — DatePicker (ASP.NET MVC)

## Format Property
Use the `.Format(string)` fluent method to set display format.

Examples:

```csharp
@Html.EJS().DatePicker("Date").Format("yyyy-MM-dd").Render()
@Html.EJS().DatePicker("Date").Format("MM/dd/yyyy").Render()
```

## Parsing Typed Input
Server-side model binding expects dates consistent with current culture; use `CultureInfo` settings or custom model binders to accept alternate formats.

## Accepting Multiple Input Patterns
If you need to accept multiple input patterns, handle parsing in controller action or use client-side parse function.

```csharp
// Controller parse example
DateTime parsed;
if (DateTime.TryParseExact(input, new[]{"yyyy-MM-dd","MM/dd/yyyy"}, CultureInfo.InvariantCulture, DateTimeStyles.None, out parsed)) {
    model.Date = parsed;
}
```

## Edge Cases
- Leap years: validate Feb 29 based on year.
- Timezone shifts: when storing in UTC, convert appropriately.

## Troubleshooting
- ModelState errors on postback usually indicate a culture mismatch between client and server.
