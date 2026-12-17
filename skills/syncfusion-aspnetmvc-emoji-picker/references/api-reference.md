# API Reference for the ASP.NET MVC Emoji Picker

All properties, item fields, event argument interfaces and CSS classes of the Emoji Picker HTML helper in one place. Events and methods are described in [events.md](events.md) and [methods.md](methods.md).

## Table of Contents

- [HTML helper properties](#html-helper-properties)
- [Items and emoji item fields](#items-and-emoji-item-fields)
- [Event argument interfaces](#event-argument-interfaces)
- [Types](#types)
- [CSS classes](#css-classes)

## HTML helper properties

Each property is a builder method on `@Html.EJS().EmojiPicker("element")`.

| Method | Parameter type | Default | Description |
|---|---|---|---|
| `Items(...)` | Item builder | Empty. The built-in emoji set is used. | Custom items. See [Items and emoji item fields](#items-and-emoji-item-fields). |
| `EnableSearch(bool)` | `bool` | `true` | Shows the search box in the popup. |
| `ShowRecent(bool)` | `bool` | `true` | Shows the Recently Used category. |
| `EnablePersistence(bool)` | `bool` | `false` | Keeps recent items in local storage, keyed by the `id` of the element. The docs say the recent items are lost on reload by default. |
| `PopupWidth(string)` | `string` | `auto` | Width of the popup, such as `"320px"`. The docs also allow a number of pixels. The C# overload for a number is not confirmed. |
| `PopupHeight(string)` | `string` | `auto` | Height of the popup, such as `"360px"`. The docs also allow a number of pixels. The C# overload for a number is not confirmed. |
| `ShowButton(bool)` | `bool` | `true` | Renders the built-in button. |
| `RelateTo(string)` | `string` | Not set | CSS selector of the element that the popup is positioned against, such as `"#trigger"`. |
| `FocusOnClose(bool)` | `bool` | `true` | Moves the focus back to the Emoji Picker when the popup closes. |
| `IconCss(string)` | `string` | `e-icons e-emoji` | CSS classes of the button icon. |
| `CssClass(string)` | `string` | Empty | CSS classes added to the button and the popup. |
| `Disabled(bool)` | `bool` | `false` | Disables the Emoji Picker. |
| `ItemTemplate(string)` | `string` | Not set | Template string, or the CSS selector of a template element, for each item. See [item-template.md](item-template.md). |
| `Locale(string)` | `string` | Inherited from the base component. The docs do not state a value. | Culture of the localized texts, such as `"de-DE"`. See [localization.md](localization.md). |
| `EnableRtl(bool)` | `bool` | `false` | Right-to-left layout. |

## Items and emoji item fields

Add items with the `Items` builder. Each item is added with `items.Value(...)`, and the item ends with `Add()`.

| Builder method | Type | Description |
|---|---|---|
| `Value(string)` | `string` | The emoji or character that is shown and inserted. |
| `Name(string)` | `string` | The name used as the tooltip, accessible name and search text. |
| `Keywords(string[])` | `string[]` | More search words. |
| `GroupBy(string)` | `string` | The category name. Items without it are shown in a flat grid, or under **Other** when some items have a category. |

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult ItemsExample()
        {
            return View();
        }
    }
}
```

```cshtml
@Html.EJS().EmojiPicker("element").Items(items =>
{
    items.Value("🍕").Name("Pizza").Keywords(new string[] { "food", "slice" }).GroupBy("Food & Drink").Add();
    items.Value("☕").Name("Coffee").Keywords(new string[] { "drink", "cup" }).GroupBy("Work").Add();
}).Render()
```

## Event argument interfaces

These interfaces describe the JavaScript objects that the events receive. They are the same in every platform.

| Interface | Fields |
|---|---|
| `EmojiSelectEventArgs` | `item: EmojiPickerItemModel`, `element: HTMLElement`, `source: EmojiSelectSource`, `event?: Event`, `cancel?: boolean` |
| `EmojiPickerBeforeOpenCloseEventArgs` | `element: HTMLElement`, `event: Event`, `cancel?: boolean` |
| `EmojiPickerOpenCloseEventArgs` | `element: HTMLElement` |
| `EmojiSearchEventArgs` | `query: string`, `items: EmojiPickerItemModel[]` |

## Types

| Type | Values |
|---|---|
| `EmojiSelectSource` | `'Category'`, `'Recent'`, `'Search'` |

## CSS classes

| CSS class | Element |
|---|---|
| `e-emoji-picker` | The Emoji Picker button. |
| `e-emoji-picker-popup` | The popup. |
| `e-emoji-picker-header` | The header that contains the search box. |
| `e-emoji-picker-search` | The search box. |
| `e-emoji-picker-toolbar` | The category toolbar. |
| `e-emoji-picker-category` | A category button in the toolbar. |
| `e-emoji-picker-content` | The scrollable area of the palette. |
| `e-emoji-picker-grid` | The grid of items. |
| `e-emoji-picker-item` | An item in the grid. |
| `e-emoji-picker-selected` | The last selected item. |
| `e-emoji-picker-no-result` | The message shown when the search finds no items. |
| `e-emoji-picker-footer` | The footer that shows the focused item and the Esc to close hint. |
