# Events

The Emoji Picker triggers the events listed here. Assign the name of a JavaScript function to an event. In the HTML helper, call the builder method, such as `.Select("onSelect")`.

## Event list

| Name | Arguments | Description |
|---|---|---|
| `Created` | `Event` | Triggers when the Emoji Picker is rendered. |
| `BeforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup opens. Set `cancel` to `true` to prevent it from opening. |
| `Open` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup opens. |
| `BeforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup closes. Set `cancel` to `true` to prevent it from closing. |
| `Close` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup closes. |
| `Select` | `EmojiSelectEventArgs` | Triggers when an item is selected. Set `cancel` to `true` to keep the popup open and not add the item to the recent emojis. |
| `Search` | `EmojiSearchEventArgs` | Triggers when the search text changes. |
| `Destroyed` | `Event` | Triggers when the Emoji Picker is destroyed. |

## Event arguments

**EmojiSelectEventArgs**

| Name | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. Use `item.value` and `item.name`. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `'Category'`, `'Recent'` or `'Search'` | Where the item was selected. |
| `event` | `Event` | The event that selected the item. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. |

**EmojiPickerBeforeOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. |

**EmojiPickerOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Name | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

## Example

The page logs the events. The Destroy button removes the control, which triggers `Destroyed`.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Events()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @(Html.EJS().EmojiPicker("element")
        .Created("onCreated")
        .BeforeOpen("onBeforeOpen")
        .Open("onOpen")
        .BeforeClose("onBeforeClose")
        .Close("onClose")
        .Select("onSelect")
        .Search("onSearch")
        .Destroyed("onDestroyed")
        .Render())
    <button id="destroy" class="e-btn">Destroy</button>
</div>

<script>
    function onCreated() {
        console.log('created');
    }

    function onBeforeOpen(args) {
        console.log('beforeOpen', args);
    }

    function onOpen(args) {
        console.log('open', args);
    }

    function onBeforeClose(args) {
        console.log('beforeClose', args);
    }

    function onClose(args) {
        console.log('close', args);
    }

    function onSelect(args) {
        console.log('select', args);
    }

    function onSearch(args) {
        console.log('search', args);
    }

    function onDestroyed() {
        console.log('destroyed');
    }

    document.getElementById('destroy').addEventListener('click', function () {
        document.getElementById('element').ej2_instances[0].destroy();
    });
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 320px;
        text-align: center;
    }
</style>
```

## See also

- [Methods](methods.md)
- [Popup configuration](popup.md)
