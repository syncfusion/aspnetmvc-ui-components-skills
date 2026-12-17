# Search

The Emoji Picker shows a search box at the top of the popup. As the user types, the palette is replaced by the matching items. The search box is shown by default. Use the `EnableSearch` method to control it.

## How items are matched

The search ignores letter case and accents. It matches items in this order of priority:

1. The `Name` of the item is the same as the text.
2. The `Name` starts with the text.
3. A word in the `Name` starts with the text.
4. A keyword starts with the text.
5. A word in a keyword starts with the text.
6. The text is the Unicode code point of the item, such as `1F600` or `U+1F600`. At least four hexadecimal digits are required.

Items with a higher priority are shown first. When no item matches, the popup shows a localized **No results found** message. The number of results is also announced to screen readers.

## Keyboard use in the search box

| Key | Action |
|---|---|
| Down Arrow | Moves the focus to the first result. |
| Enter | Selects the first result. |
| Esc | Clears the search text. When the search box is empty, closes the popup. |

## Disable search

Call `EnableSearch(false)` to hide the search box.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult DisableSearch()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").EnableSearch(false).Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

## Search event

The `Search` event runs when the search text changes. The arguments contain the search text (`query`) and the matched items (`items`). See [events.md](events.md).

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Search()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Search emojis</h4>
    @Html.EJS().EmojiPicker("element").Search("onSearch").Render()
</div>

<script>
    function onSearch(args) {
        console.log('search', args.query, args.items.length);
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

## See also

- [Emoji items and categories](emoji-items.md)
- [Accessibility](accessibility.md)
