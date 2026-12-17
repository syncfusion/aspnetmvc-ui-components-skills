# Appearance

Change the look of the Emoji Picker with the settings and CSS classes in this guide. The samples assume the setup in [getting-started.md](getting-started.md).

## Custom icon

The `IconCss` method sets the CSS classes of the button icon. The default value is `e-icons e-emoji`. The sample replaces the icon with a smiling face. It sets the glyph in a CSS `::before` rule.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult CustomIcon()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").IconCss("e-icons custom-smile").Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }

    .e-icons.custom-smile::before {
        content: "\1F642";
        font-size: 22px;
    }
</style>
```

## CSS class

The `CssClass` method adds one or more CSS classes, separated by a space, to the button and the popup. Use it to style one Emoji Picker without changing the others.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult CssClass()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").CssClass("brand-emoji").Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }

    .brand-emoji.e-emoji-picker {
        border-radius: 20px;
    }

    .brand-emoji.e-emoji-picker-popup {
        border: 2px solid #6264a7;
    }
</style>
```

## Disabled state

Call `Disabled(true)` to disable the control. A disabled Emoji Picker cannot be opened. An open popup closes when the setting changes to `true`.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Disabled()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").Disabled(true).Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

## Themes

The Emoji Picker supports the Syncfusion built-in themes in light and dark modes. Set the theme stylesheet in `_Layout.cshtml`, as described in [getting-started.md](getting-started.md).

## CSS classes for customization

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
| `e-emoji-picker-footer` | The footer that shows the focused item and the Esc hint. |
