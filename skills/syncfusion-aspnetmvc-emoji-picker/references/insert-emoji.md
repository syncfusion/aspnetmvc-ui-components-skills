# Insert an Emoji into a Text Area

The Emoji Picker does not insert the selected item by itself. Your page decides where the item goes, in the `Select` event. This guide shows how to insert the selected emoji at the caret position of a text area.

1. Store the caret position when the text area loses focus. The focus moves to the popup when it opens.
2. In the `Select` event, insert `args.item.value` at the stored position with the `setRangeText` method of the text area.
3. Call `FocusOnClose(false)`, and move the focus back to the text area in the `Close` event, so the user can keep typing.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult InsertEmoji()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <textarea id="message" rows="5" placeholder="Type a message"></textarea>
    @Html.EJS().EmojiPicker("element").FocusOnClose(false).Select("onEmojiSelect").Close("onEmojiClose").Render()
</div>

<script>
    var caret = { start: 0, end: 0 };
    var message = document.getElementById('message');

    message.addEventListener('blur', function () {
        caret.start = message.selectionStart;
        caret.end = message.selectionEnd;
    });

    function onEmojiSelect(args) {
        message.setRangeText(args.item.value, caret.start, caret.end, 'end');
        caret.start = message.selectionEnd;
        caret.end = message.selectionEnd;
    }

    function onEmojiClose() {
        message.focus();
    }
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 400px;
        display: flex;
        flex-direction: column;
        gap: 8px;
        align-items: flex-end;
    }

    #message {
        width: 100%;
        box-sizing: border-box;
        padding: 8px;
    }
</style>
```

For a `contenteditable` element, store the selection `Range` instead of the caret position. Then insert a text node that contains the emoji into the range.

## See also

- [Events](events.md)
- [Popup configuration](popup.md)
