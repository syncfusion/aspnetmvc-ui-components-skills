# Recently Used Emojis

The Emoji Picker keeps the items that the user selects. It shows them in the first category, **Recently Used**.

## Show recent emojis

The recent category is shown by default. Use `ShowRecent` to control it. The category appears after the first item is selected. It holds up to 16 items, with the most recent first. Selecting an item that is already in the list moves it to the top.

Call `ShowRecent(false)` to hide the category.

## Keep recent emojis across page loads

Each Emoji Picker keeps its own recent items. By default, they are lost on page reload. Call `EnablePersistence(true)` to store them in the browser's local storage.

The recent items are stored with the `id` of the element. Set a unique and fixed `id` for each Emoji Picker that uses persistence.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult RecentEmojis()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Choose an emoji</h4>
    @Html.EJS().EmojiPicker("recent-emoji-picker").EnablePersistence(true).ShowRecent(true).Render()
    <button id="record-recent" class="e-btn">Add a grinning face to recent</button>
</div>

<script>
    document.getElementById('record-recent').addEventListener('click', function () {
        document.getElementById('recent-emoji-picker').ej2_instances[0].recordRecent({ value: '😀', name: 'Grinning face' });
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

## Add an item to the recent emojis

Call the `recordRecent` method with an object that has a `value` string. Use it when an emoji is inserted by another action, such as a shortcut typed in a text box. The sample above calls it from a button. See [methods.md](methods.md).

## See also

- [Methods](methods.md)
- [Emoji items and categories](emoji-items.md)
