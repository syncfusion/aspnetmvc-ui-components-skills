# Item Template

The `ItemTemplate` method customizes how each item is rendered in the palette. By default, the `Value` of the item is shown.

The template can be a template string or the CSS selector of a template element. The template receives the item, so you can use its `value`, `name`, `keywords` and `groupBy` fields. The sample uses a `script` element with the `text/x-template` type and refers to it with `#item-template`.

The following example shows each item in a custom element that grows when it is hovered.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult ItemTemplate()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").ItemTemplate("#item-template").Render()
</div>

<script type="text/x-template" id="item-template">
    <span class="emoji-item">${value}</span>
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }

    .emoji-item {
        display: inline-block;
        transition: transform 0.15s ease-in-out;
    }

    .emoji-item:hover {
        transform: scale(1.4);
    }
</style>
```

The template only changes the content of an item. Keyboard navigation, selection and the accessible name of the item work in the same way as for the default items.

## See also

- [Emoji items and categories](emoji-items.md)
- [Accessibility](accessibility.md)
