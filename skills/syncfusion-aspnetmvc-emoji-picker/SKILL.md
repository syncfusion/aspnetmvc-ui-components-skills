---
name: syncfusion-aspnetmvc-emoji-picker
description: "Implements the Syncfusion ASP.NET MVC Emoji Picker (@Html.EJS().EmojiPicker() HTML helper) in MVC views. Use this skill for the emoji palette popup, custom items and categories, search, recent emojis with persistence, popup size and custom triggers, icon and CSS styling, disabled state, accessibility, and handling the select, search and popup events."
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Inputs"
---

# Implementing the Syncfusion ASP.NET MVC Emoji Picker

The Syncfusion ASP.NET MVC Emoji Picker renders a button with `@Html.EJS().EmojiPicker()`. Selecting the button opens a popup with a palette of emojis. The user selects an emoji, and the popup closes. The control can also show your own items, such as quick reactions or special characters.

## When to Use This Skill

- Adding an emoji palette to an ASP.NET MVC view
- Showing custom items or categories instead of the built-in emoji set
- Showing a flat grid of quick reactions
- Turning search on or off
- Keeping recent emojis across page loads
- Changing the popup size or opening the popup from your own button
- Changing the button icon, adding CSS classes, or disabling the control
- Handling the `Select`, `Search`, `Open` and `Close` events
- Calling `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent` or `destroy` from JavaScript
- Making the control accessible and right-to-left ready

## Documentation and Navigation Guide

### Getting Started
**Read:** [references/getting-started.md](references/getting-started.md)
- NuGet package for ASP.NET MVC
- Namespace in `Views/Web.config`
- Theme stylesheet, script and script manager in `_Layout.cshtml`
- Basic HTML helper render

### Appearance
**Read:** [references/appearance.md](references/appearance.md)
- Custom button icon with `IconCss`
- Extra CSS classes with `CssClass`
- Disabled state with `Disabled`
- Theme and CSS class names for styling

### Emoji Items and Categories
**Read:** [references/emoji-items.md](references/emoji-items.md)
- Built-in emoji set and its categories
- Custom items with `Value`, `Name`, `GroupBy` and `Keywords`
- Flat grid without categories

### Search
**Read:** [references/search.md](references/search.md)
- Search box with `EnableSearch`
- How items are matched
- Keyboard use in the search box
- Disabling search

### Popup
**Read:** [references/popup.md](references/popup.md)
- Popup size with `PopupWidth` and `PopupHeight`
- Custom trigger with `ShowButton` and `RelateTo`
- Focus on close with `FocusOnClose`
- When the popup opens and closes

### Recent Emojis
**Read:** [references/recent-emojis.md](references/recent-emojis.md)
- Recent category with `ShowRecent`
- Persistence with `EnablePersistence`
- Adding items with `recordRecent`

### Accessibility
**Read:** [references/accessibility.md](references/accessibility.md)
- WAI-ARIA roles and attributes
- Keyboard interaction for the button, popup and grid
- Announcing the selected emoji
- Right-to-left support with `EnableRtl`

### Events
**Read:** [references/events.md](references/events.md)
- Event list: `Created`, `BeforeOpen`, `Open`, `BeforeClose`, `Close`, `Select`, `Search`, `Destroyed`
- Event arguments and cancelling `BeforeOpen`, `BeforeClose` and `Select`

### Methods
**Read:** [references/methods.md](references/methods.md)
- Client-side methods: `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, `destroy`
- Getting the instance with `ej2_instances[0]`

### Editor Integration
**Read:** [references/insert-emoji.md](references/insert-emoji.md)
- Inserting the selected emoji at the caret of a text area
- Keeping focus in the text area with `FocusOnClose` and the `Close` event

### Globalization
**Read:** [references/localization.md](references/localization.md)
- Translated texts with `Locale` and `ej.base.L10n.load`
- Right-to-left layout with `EnableRtl`

### Item Template
**Read:** [references/item-template.md](references/item-template.md)
- Custom item rendering with `ItemTemplate`

### API Reference
**Read:** [references/api-reference.md](references/api-reference.md)
- Every property, item field, event argument interface and CSS class in one table

## Quick Start

1. Install the package. See [references/getting-started.md](references/getting-started.md).

```text
Install-Package Syncfusion.AspNetMvc.EmojiPicker
```

2. Add the namespace to `Views/Web.config`:

```xml
<namespaces>
    <add namespace="Syncfusion.EJ2"/>
</namespaces>
```

3. Add the theme, the script and the script manager to `Views/Shared/_Layout.cshtml`. See [references/getting-started.md](references/getting-started.md).

4. Add the control to a view:

```cshtml
@Html.EJS().EmojiPicker("element").Render()
```

## Common Patterns

### Custom items grouped into categories

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult CustomItems()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an item</h4>
    @Html.EJS().EmojiPicker("element").Items(items =>
    {
        items.Value("🍕").Name("Pizza").Keywords(new string[] { "food", "slice" }).GroupBy("Food & Drink").Add();
        items.Value("🍣").Name("Sushi").Keywords(new string[] { "fish", "rice" }).GroupBy("Food & Drink").Add();
        items.Value("🚀").Name("Rocket").Keywords(new string[] { "launch", "space" }).GroupBy("Travel & Places").Add();
        items.Value("💼").Name("Briefcase").Keywords(new string[] { "work", "office" }).GroupBy("Work").Add();
        items.Value("☕").Name("Coffee").Keywords(new string[] { "drink", "cup" }).GroupBy("Work").Add();
    }).Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

### Search disabled and an event handler

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult SearchOff()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").EnableSearch(false).Select("onSelect").Render()
</div>

<script>
    function onSelect(args) {
        console.log('select', args.item.value, args.item.name);
    }
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

## Key Properties

| HTML helper method | Type | Purpose |
|---|---|---|
| `Items(...)` | item builder | Custom items. Each item has `Value`, `Name`, `Keywords` and `GroupBy`. |
| `EnableSearch(bool)` | bool | Shows or hides the search box. Default is `true`. |
| `ShowRecent(bool)` | bool | Shows or hides the recently used category. |
| `EnablePersistence(bool)` | bool | Keeps recent items in local storage. |
| `PopupWidth(string)` | string or number | Popup width, such as `320px`. |
| `PopupHeight(string)` | string or number | Popup height, such as `360px`. |
| `ShowButton(bool)` | bool | Shows or hides the built-in button. |
| `RelateTo(string)` | string | Element or CSS selector that the popup is positioned to. |
| `FocusOnClose(bool)` | bool | Moves the focus back to the control when the popup closes. |
| `IconCss(string)` | string | CSS classes of the button icon. Default is `e-icons e-emoji`. |
| `CssClass(string)` | string | Extra CSS classes added to the button and the popup. |
| `Disabled(bool)` | bool | Disables the control. |
| `ItemTemplate(string)` | string | Template string or CSS selector for each item. See [references/item-template.md](references/item-template.md). |
| `Locale(string)` | string | Culture of the localized texts, such as `de-DE`. See [references/localization.md](references/localization.md). |
| `EnableRtl(bool)` | bool | Right-to-left layout. |

## Key Events

| Event | Arguments | When it triggers |
|---|---|---|
| `Created` | `Event` | The control is rendered. |
| `BeforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Before the popup opens. Set `cancel` to `true` to stop it. |
| `Open` | `EmojiPickerOpenCloseEventArgs` | After the popup opens. |
| `BeforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Before the popup closes. Set `cancel` to `true` to stop it. |
| `Close` | `EmojiPickerOpenCloseEventArgs` | After the popup closes. |
| `Select` | `EmojiSelectEventArgs` | An item is selected. Set `cancel` to `true` to keep the popup open. |
| `Search` | `EmojiSearchEventArgs` | The search text changes. |
| `Destroyed` | `Event` | The control is destroyed. |

## Key Methods

| Method | Purpose |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when closed, and closes it when open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the control. |
| `recordRecent(item)` | Adds an item with a `value` string to the recent emojis. |
| `destroy()` | Removes the control and its popup. |

Get the instance from the element with `document.getElementById('element').ej2_instances[0]`.

## Common Use Cases

- **Reaction bar:** use a flat grid of quick reactions. See [references/emoji-items.md](references/emoji-items.md).
- **Message composer:** insert the selected emoji into a text box in the `Select` event, and call `recordRecent` when the emoji is inserted by another action. See [references/events.md](references/events.md) and [references/recent-emojis.md](references/recent-emojis.md).
- **Special character picker:** use any character as the `Value` of an item. See [references/emoji-items.md](references/emoji-items.md).
- **Own trigger button:** hide the built-in button and call `toggle()` from your button. See [references/popup.md](references/popup.md).
- **Accessible picker:** announce the selected emoji in a live region. See [references/accessibility.md](references/accessibility.md).
