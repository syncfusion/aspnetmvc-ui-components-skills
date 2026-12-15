# DateTimePicker Search Navigation (ASP.NET MVC)

Search navigation lets users type a date, or a date and time, into the DateTimePicker input and have the calendar jump to that date. The popup opens while the user types. Once the typed text parses as a valid date, the calendar navigates to it and highlights the day. The `value` and the time list do not change until the user commits.

The DateTimePicker uses the same properties, events and event args as the DatePicker. For the full property and event tables, see [datepicker-search-navigation.md](datepicker-search-navigation.md).

## Table of Contents

- [Enable Search Navigation](#enable-search-navigation)
- [Pass Event Handlers](#pass-event-handlers)
- [Typed Date and Time Rules](#typed-date-and-time-rules)
- [Keyboard Behaviour](#keyboard-behaviour)
- [When the Feature Has No Effect](#when-the-feature-has-no-effect)
- [Troubleshooting](#troubleshooting)

---

## Enable Search Navigation

```csharp
@using Syncfusion.EJ2
@Html.EJS().DateTimePicker("datetimepicker")
    .Placeholder("Type a date and time")
    .Format("dd/MM/yyyy hh:mm a")
    .EnableSearchNavigation(true)
    .SearchNavigationDelay(300)  // default 200 ms, clamped to 0-5000
    .Render()
```

## Pass Event Handlers

`SearchNavigating` and `SearchNavigated` take the names of JavaScript functions:

```csharp
@Html.EJS().DateTimePicker("datetimepicker")
    .EnableSearchNavigation(true)
    .SearchNavigating("onSearchNavigating")
    .SearchNavigated("onSearchNavigated")
    .Render()

<script>
    function onSearchNavigating(args) {
        console.log('Typed:', args.inputText, 'parsed as', args.parsedDate);
        if (args.parsedDate > new Date(2030, 0, 1)) {
            args.cancel = true; // block dates after the cut-off
        }
    }

    function onSearchNavigated(args) {
        console.log('Calendar now at', args.navigatedDate);
    }
</script>
```

## Typed Date and Time Rules

- A date typed **with** a time navigates to that date. The time is kept as the committed time.
- A date typed **without** a time navigates to that date. The committed time is kept, and the value is merged with it on commit.
- A date followed by a time that is still being typed navigates using the date in front of the time.
- A time typed without a date does not navigate.
- A two-digit year with a `yyyy` format does not navigate. A time typed without separators needs a four-digit year.
- Parsing uses the culture set by the `Locale` property.
- Out of range dates navigate to the `Min` or `Max` month, as for the DatePicker.

## Keyboard Behaviour

- Typing opens the popup without moving focus out of the input.
- Down Arrow moves focus into the calendar grid on the previewed date.
- Enter commits the typed date and time and closes the popup. A date typed without a time commits with the committed time.
- Escape reverts the typed text to the committed value, keeps the value, and closes the popup.

## When the Feature Has No Effect

The feature is inactive when:
- `Enabled` is `false` or `Readonly` is `true`.
- `AllowEdit` is `false`.
- The Islamic calendar mode is used.

When it is off, the DateTimePicker behaves as before.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| Typing a time does not navigate | Time typed without a date | Type the date first |
| Two-digit year does not navigate | `yyyy` format needs four digits | Type the full year |
| Time changes when typing a date | Expected: the committed time is kept | Commit with Enter to apply the time you want |
| Calendar does not move on typing | `EnableSearchNavigation` not set | Set `.EnableSearchNavigation(true)` |
