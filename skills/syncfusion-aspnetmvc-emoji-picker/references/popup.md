# Popup Configuration

The Emoji Picker shows its palette in a popup that opens below the button. This guide explains how to size the popup, open it from your own element, and control focus.

## Popup size

`PopupWidth` and `PopupHeight` set the popup size. The value can be a number of pixels or a string with a CSS unit, such as `320px`. The default value `auto` uses the size from the theme.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult PopupSize()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").PopupWidth("320px").PopupHeight("360px").Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

When the popup is too narrow for all the category buttons, the category toolbar scrolls.

## Open the popup from a custom trigger

By default, the control renders a button that opens and closes the popup. To use your own element:

- Call `ShowButton(false)`, so the built-in button is not rendered.
- Call `RelateTo` with the element, or with a CSS selector for it. The popup is positioned relative to it.
- Call `toggle()`, `show()` or `hide()` from your element.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult CustomTrigger()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Add an emoji</h4>
    <button id="trigger" class="e-btn">Open emoji list</button>
    @Html.EJS().EmojiPicker("element").ShowButton(false).RelateTo("#trigger").Render()
</div>

<script>
    document.getElementById('trigger').addEventListener('click', function () {
        document.getElementById('element').ej2_instances[0].toggle();
    });
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

A click on the `RelateTo` element does not count as an outside click. The custom trigger can therefore toggle the popup.

## Focus when the popup closes

By default, the focus moves back to the Emoji Picker when the popup closes. Call `FocusOnClose(false)` to keep the focus where it is.

## When the popup closes

The popup closes in these cases:

- An item is selected, unless the `Select` event is canceled.
- The Esc key is pressed.
- The user clicks outside the popup and the Emoji Picker.
- The button is clicked again, or `hide()` or `toggle()` is called.

The `BeforeOpen` and `BeforeClose` events can be canceled. See [events.md](events.md).

## See also

- [Methods](methods.md)
- [Events](events.md)
