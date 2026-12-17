# Accessibility

The Emoji Picker follows the WAI-ARIA patterns for a button that opens a dialog with a grid. It works with the keyboard alone and with screen readers.

## WAI-ARIA attributes

| Element | Attributes |
|---|---|
| Button | `aria-haspopup="dialog"`, `aria-expanded`, `aria-owns` (while the popup is open), and `aria-label` with the localized **Emoji Picker** text. |
| Popup | `role="dialog"` and `aria-label`. |
| Search box | `aria-label` with the localized **Search emoji** text, and `aria-controls` that refers to the grid. |
| Category toolbar | `aria-label` with the localized **Emoji categories** text. Each category button has `aria-label` and `aria-pressed`. |
| Grid | `role="grid"` and `aria-label`. Each category is a `role="rowgroup"` with the category name as `aria-label`. |
| Item | `role="gridcell"`, `aria-label` with the item name, and `aria-selected`. |
| Live region | `role="status"` and `aria-live="polite"`. It announces the number of search results and the focused item. |

## Keyboard interaction

**Button**

| Key | Action |
|---|---|
| Enter, Space or Down Arrow | Opens the popup. |
| Esc | Closes the popup. |

**Popup**

| Key | Action |
|---|---|
| Tab or Shift + Tab | Moves the focus between the search box, the category toolbar and the grid. The focus stays in the popup. |
| Esc | Clears the search text, or closes the popup when the search box is empty. |
| Down Arrow (in the search box or the toolbar) | Moves the focus to the grid. |
| Enter (in the search box) | Selects the first result. |

**Grid**

| Key | Action |
|---|---|
| Left Arrow or Right Arrow | Moves the focus to the previous or next item. |
| Up Arrow or Down Arrow | Moves the focus to the item in the previous or next row. |
| Home or End | Moves the focus to the first or last item in the row. |
| Ctrl + Home or Ctrl + End | Moves the focus to the first or last item. |
| Enter or Space | Selects the focused item. |

## Announce the selected item

The sample sets a live region that announces the selected item. The `Select` event sets the text of the region, so screen reader users hear the name of the emoji.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Accessibility()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4 id="picker-title">Add a reaction</h4>
    @Html.EJS().EmojiPicker("element").Select("onEmojiSelect").Render()
    <p id="status" role="status" aria-live="polite">No emoji selected.</p>
</div>

<script>
    function onEmojiSelect(args) {
        document.getElementById('status').textContent = 'Selected ' + args.item.name + '.';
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

## Right-to-left support

Call `EnableRtl(true)`. The layout is mirrored, and the Left Arrow and Right Arrow keys are reversed in the grid.

## Localized texts

The texts announced to screen readers, such as the button label, the search label and the result count, can be localized. Set the locale as described in the Syncfusion globalization documentation.
