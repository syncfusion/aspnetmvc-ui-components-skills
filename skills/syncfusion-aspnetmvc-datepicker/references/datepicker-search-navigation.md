# DatePicker Search Navigation (ASP.NET MVC)

Search navigation lets users type a date into the input and have the calendar jump to that date. The popup opens while the user types. Once the typed text parses as a valid date, the calendar navigates to it and highlights the day. The `value` does not change until the user commits the date.

## Table of Contents

- [Enable Search Navigation](#enable-search-navigation)
- [Properties](#properties)
- [Events](#events)
- [How the Typed Text Is Parsed](#how-the-typed-text-is-parsed)
- [Out of Range Dates](#out-of-range-dates)
- [Keyboard Behaviour](#keyboard-behaviour)
- [Cancel or Track Navigation](#cancel-or-track-navigation)
- [When the Feature Has No Effect](#when-the-feature-has-no-effect)
- [Troubleshooting](#troubleshooting)

---

## Enable Search Navigation

Set `EnableSearchNavigation(true)` on the HTML helper. Use the `Format` you want the user to type in.

```csharp
@using Syncfusion.EJ2
@Html.EJS().DatePicker("datepicker")
    .Placeholder("Type a date")
    .Format("dd/MM/yyyy")
    .EnableSearchNavigation(true)
    .Render()
```

## Properties

| Helper method | Type | Default | Description |
|---|---|---|---|
| `EnableSearchNavigation(bool)` | `bool` | `false` | Opens the popup on typing and navigates to a valid typed date. |
| `SearchNavigationDelay(int)` | `int` | `200` | Milliseconds between the last keystroke and the navigation. Values outside 0 to 5000 are clamped to that range. Use `0` to navigate on every keystroke. |

```csharp
@Html.EJS().DatePicker("datepicker")
    .EnableSearchNavigation(true)
    .SearchNavigationDelay(300)
    .Render()
```

## Events

| Event | Handler args | When |
|---|---|---|
| `SearchNavigating` | `searchNavigatingEventArgs` | Before the calendar navigates. Set `args.cancel = true` to stop it. |
| `SearchNavigated` | `searchNavigatedEventArgs` | After the calendar has navigated. |

`searchNavigatingEventArgs`:

| Field | Type | Description |
|---|---|---|
| `inputText` | `string` | Text in the input that was parsed. |
| `parsedDate` | `Date` | Date parsed from the input text. |
| `previousViewDate` | `Date` | Date of the view shown before navigation. |
| `targetViewDate` | `Date` | Date the calendar navigates to. For an out of range date this is the `min` or `max` boundary. |
| `cancel` | `boolean` | Set to `true` to prevent the navigation. |

`searchNavigatedEventArgs`:

| Field | Type | Description |
|---|---|---|
| `inputText` | `string` | Text in the input that was parsed. |
| `navigatedDate` | `Date` | Date the calendar navigated to. |
| `view` | `string` | Calendar view after navigation. |

Order of events for a navigation: `SearchNavigating`, then `SearchNavigated`. The second event does not fire when the first one cancels the navigation.

Pass the names of JavaScript functions to the helper:

```csharp
@Html.EJS().DatePicker("datepicker")
    .EnableSearchNavigation(true)
    .SearchNavigating("onSearchNavigating")
    .SearchNavigated("onSearchNavigated")
    .Render()

<script>
    function onSearchNavigating(args) {
        if (args.parsedDate.getFullYear() < 2000) {
            args.cancel = true; // keep the calendar where it is
        }
    }

    function onSearchNavigated(args) {
        console.log('Navigated to', args.navigatedDate, 'in', args.view, 'view');
    }
</script>
```

## How the Typed Text Is Parsed

- The text is parsed with `Format` first, then with each entry of the input formats in order.
- A typed date is valid only when it parses fully. Partial or invalid text keeps the current view.
- A two-digit year is not accepted when the format uses `yyyy`. Type all four digits.
- Parsing uses the culture set by the `Locale` property.

## Out of Range Dates

- A date before `Min` navigates to the `Min` month. A date after `Max` navigates to the `Max` month.
- In both cases `targetViewDate` is the boundary, and `parsedDate` is the date the user typed.
- A disabled typed date is previewed with the disabled style.

## Keyboard Behaviour

- Typing opens the popup without moving focus out of the input.
- Down Arrow moves focus into the calendar grid on the previewed date.
- Enter commits the typed date and closes the popup.
- Escape reverts the typed text to the committed value and closes the popup.

## Cancel or Track Navigation

Block dates in the past, and log each navigation:

```csharp
@Html.EJS().DatePicker("datepicker")
    .EnableSearchNavigation(true)
    .SearchNavigating("blockPastDates")
    .SearchNavigated("logNavigation")
    .Render()

<script>
    function blockPastDates(args) {
        if (args.parsedDate < new Date()) {
            args.cancel = true;
        }
    }

    function logNavigation(args) {
        console.log('Search navigated:', args.inputText, args.navigatedDate);
    }
</script>
```

## When the Feature Has No Effect

The feature is inactive when:
- `Enabled` is `false` or `Readonly` is `true`.
- `AllowEdit` is `false`.
- The Islamic calendar mode is used.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| Typing does not move the calendar | `EnableSearchNavigation` not set | Set `.EnableSearchNavigation(true)` |
| Calendar does not move until typing stops | Debounce still running | Lower `SearchNavigationDelay` (use `0` for immediate) |
| Year 2020 typed as `20` does not navigate | Two-digit year with a `yyyy` format | Type the full four-digit year |
| Navigation blocked | `SearchNavigating` set `args.cancel` to `true` | Check the handler logic |
| Value not updated while typing | Expected behaviour | The value changes only on commit (Enter or blur) |
