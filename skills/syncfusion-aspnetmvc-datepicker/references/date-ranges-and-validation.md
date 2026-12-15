# Date Ranges & Validation — DatePicker (ASP.NET MVC)

## Min/Max
Use `.Min(DateTime value)` and `.Max(DateTime value)` fluent methods.

```csharp
@Html.EJS().DatePicker("AppointmentDate").Min(DateTime.Today).Max(DateTime.Today.AddDays(30)).Render()
```

## Server-side validation
Use data annotations or manual ModelState checks:

```csharp
[Required]
public DateTime? AppointmentDate { get; set; }

// Controller validation
if (model.AppointmentDate < DateTime.Today || model.AppointmentDate > DateTime.Today.AddDays(30)) {
    ModelState.AddModelError("AppointmentDate", "Date out of range");
}
```

## Strict Mode
When enforcing strict parsing, validate typed input and clear or mark invalid entries.

## Real-world patterns
- Birthdate validation: ensure age >= 18
- Appointment booking: enforce business day ranges
- Contract periods: start/end duration checks
