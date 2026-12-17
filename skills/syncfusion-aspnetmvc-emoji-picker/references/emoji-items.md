# Emoji Items and Categories

The Emoji Picker uses its built-in emoji set when no items are set. Use the `Items` method of the HTML helper to show your own items. Each item is added with `items.Value(...)`, and the builder ends each item with `Add()`.

## Built-in emoji set

The built-in items are grouped into these categories:

- Smiley's & People
- Animals & Nature
- Food & Drink
- Activities
- Travel & Places
- Objects
- Symbols

The category toolbar at the top of the popup has one button for each category. Selecting a button scrolls the palette to that category.

## Item fields

| Builder method | Type | Description |
|---|---|---|
| `Value(string)` | string | The emoji or character that is shown and returned when the item is selected. |
| `Name(string)` | string | The item name. It is used as the tooltip, the accessible name, and the search text. |
| `Keywords(string[])` | string array | More words used by the search. |
| `GroupBy(string)` | string | The category the item belongs to. |

Items with the same `GroupBy` value are shown together. Categories appear in the order in which they first appear in the list.

## Custom items grouped into categories

Create this controller and this view.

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

When `GroupBy` matches the name of a built-in category, such as `Food & Drink`, the category uses the built-in icon. Otherwise, the default emoji icon is used. Items without a `GroupBy` value are shown in a localized **Other** category when some items do have one.

## Flat grid without categories

When no item has a `GroupBy` value, the items are shown in one grid. The category toolbar is not shown. Use a flat grid for a short list of quick reactions.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult FlatItems()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Quick reactions</h4>
    @Html.EJS().EmojiPicker("element").Items(items =>
    {
        items.Value("👍").Name("Thumbs up").Add();
        items.Value("👎").Name("Thumbs down").Add();
        items.Value("❤️").Name("Red heart").Add();
        items.Value("😂").Name("Face with tears of joy").Add();
        items.Value("😮").Name("Face with open mouth").Add();
        items.Value("😢").Name("Crying face").Add();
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

## Special characters

An item is not limited to emojis. Any character, such as a currency symbol or an arrow, can be the `Value` of an item. The Emoji Picker can then work as a special character picker.

## See also

- [Search](search.md)
- [Recent emojis](recent-emojis.md)
- [Events](events.md)
