# Methods

The Emoji Picker methods run in the browser. Get the component instance from the element with `ej2_instances[0]`, then call the method on it.

```javascript
var picker = document.getElementById('element').ej2_instances[0];
picker.show();
```

| Method | Description |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | Adds an item to the recent emojis. The `item` object must have a `value` string. |
| `destroy()` | Removes the Emoji Picker and its popup from the page. |

## Open, close and focus the popup

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Methods()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("element").Render()
    <div class="buttons">
        <button id="show" class="e-btn">Show</button>
        <button id="hide" class="e-btn">Hide</button>
        <button id="toggle" class="e-btn">Toggle</button>
        <button id="focus" class="e-btn">Focus</button>
    </div>
    <p>Popup open: <span id="status">false</span></p>
</div>

<script>
    function getPicker() {
        return document.getElementById('element').ej2_instances[0];
    }

    function updateStatus() {
        document.getElementById('status').textContent = getPicker().isOpen();
    }

    document.getElementById('show').addEventListener('click', function () {
        getPicker().show();
        updateStatus();
    });
    document.getElementById('hide').addEventListener('click', function () {
        getPicker().hide();
        updateStatus();
    });
    document.getElementById('toggle').addEventListener('click', function () {
        getPicker().toggle();
        updateStatus();
    });
    document.getElementById('focus').addEventListener('click', function () {
        getPicker().focusIn();
    });
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }

    .buttons {
        display: flex;
        gap: 8px;
        justify-content: center;
    }
</style>
```

The `recordRecent` method is shown in [recent-emojis.md](recent-emojis.md).
