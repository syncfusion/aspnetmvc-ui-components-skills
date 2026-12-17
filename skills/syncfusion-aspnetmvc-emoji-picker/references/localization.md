# Globalization: Localization and Right-to-Left

## Localization

The texts of the Emoji Picker can be translated to any culture. Load the translated texts with the `ej.base.L10n.load` function. Set the `Locale` method to the culture. The sample uses the `de-DE` culture.

The following table lists the texts of the Emoji Picker and their default English values.

| Locale key | Default text |
|---|---|
| `emojiPicker` | Emoji Picker |
| `searchEmoji` | Search emoji |
| `noResultsFound` | No results found |
| `recentlyUsed` | Recently Used |
| `searchResults` | Search results |
| `resultsFound` | {0} results found |
| `emojiCategories` | Emoji categories |
| `escToClose` | Esc to close |
| `other` | Other |

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Localization()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>Emoji auswählen</h4>
    @Html.EJS().EmojiPicker("element").Locale("de-DE").Render()
</div>

<script>
    ej.base.L10n.load({
        'de-DE': {
            'emojipicker': {
                'emojiPicker': 'Emoji-Auswahl',
                'searchEmoji': 'Emoji suchen',
                'noResultsFound': 'Keine Ergebnisse gefunden',
                'recentlyUsed': 'Zuletzt verwendet',
                'searchResults': 'Suchergebnisse',
                'resultsFound': '{0} Ergebnisse gefunden',
                'emojiCategories': 'Emoji-Kategorien',
                'escToClose': 'Esc zum Schließen',
                'other': 'Andere'
            }
        }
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

The names of the built-in categories and emojis are not localized. To show them in another language, provide your own items with translated `Name`, `Keywords` and `GroupBy` values. See [emoji-items.md](emoji-items.md).

## Right-to-left

Call `EnableRtl(true)` to render the Emoji Picker from right to left. The Left Arrow and Right Arrow keys are also reversed in the palette.

```csharp
using System.Web.Mvc;

namespace MvcApplication.Controllers
{
    public class EmojiPickerController : Controller
    {
        public ActionResult Rtl()
        {
            return View();
        }
    }
}
```

```cshtml
<div class='wrap'>
    <h4>اختر رمزًا تعبيريًا</h4>
    @Html.EJS().EmojiPicker("element").EnableRtl(true).Render()
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

## See also

- [Accessibility](accessibility.md)
- [Appearance](appearance.md)
