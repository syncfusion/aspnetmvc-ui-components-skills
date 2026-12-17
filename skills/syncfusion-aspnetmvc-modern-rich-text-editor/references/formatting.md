# Inline Formatting in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Available Inline Formats](#available-inline-formats)
- [Toggle Text Styles](#toggle-text-styles)
- [Font and Styling](#font-and-styling)
- [Clear All Inline Formatting](#clear-all-inline-formatting)
- [Commands](#commands)
- [Fluent Builder](#fluent-builder)
- [Color Commands](#color-commands)
- [Typography Commands](#typography-commands)
- [Programmatic End-to-End Example](#programmatic-end-to-end-example)
- [Font Family Configuration](#font-family-configuration)
- [Built-in Font Family](#built-in-font-family)
- [Custom Font Family](#custom-font-family)
- [Google Font Support](#google-font-support)
- [Font Size Configuration](#font-size-configuration)
- [Built-in Font Size](#built-in-font-size)
- [Custom Font Size](#custom-font-size)
- [Font and Background Color Configuration](#font-and-background-color-configuration)
- [Custom Font and Background Colors](#custom-font-and-background-colors)
- [Keyboard Shortcuts for Text Formatting and Styles](#keyboard-shortcuts-for-text-formatting-and-styles)
- [API Reference](#api-reference)

The Modern Rich Text Editor ships a curated set of inline formats that apply character-level marks to the selected text without changing the surrounding block. The toolbar exposes these formats through built-in items, and the same formats are reachable from code through the fluent `commands()` builder.

Every inline format is available through two equivalent surfaces: a toolbar click and the fluent `editor.commands().<builder>().<setter>().apply()` chain. Both routes go through the same `BeforeCommandExecute` / `CommandExecuted` pipeline and share the same cancellation and history behavior.

N> The samples assume the `Syncfusion.AspNetMvc.RichTextEditorUI` package, a theme and the `ScriptManager` are set up. See `getting-started.md`. Add `@using Syncfusion.EJ2.RichTextEditorUI` to use the `EditorExtension` and `ColorModeType` enums.

## Available Inline Formats

| Name | Summary | Initialization |
|----------------|---------|------------------------------------------|
| Bold | Makes the selected text thicker and darker. | `ViewBag.toolbarSettingsItems = new string[] { "Bold" };` |
| Italic | Slants the selected text to the right. | `new string[] { "Italic" }` |
| Underline | Adds a line beneath the selected text. | `new string[] { "Underline" }` |
| Strikethrough | Applies a line through the selected text. | `new string[] { "Strikethrough" }` |
| Subscript | Positions the selected text slightly below the normal line. | `new string[] { "Subscript" }` |
| Superscript | Positions the selected text slightly above the normal line. | `new string[] { "Superscript" }` |
| LowerCase | Converts the selected text to lowercase. | `new string[] { "LowerCase" }` |
| UpperCase | Converts the selected text to uppercase. | `new string[] { "UpperCase" }` |
| InlineCode | Formats the selected text as inline code. | `new string[] { "InlineCode" }` |
| FontName | Defines the font family applied to the selected text. | `new string[] { "FontName" }` |
| FontSize | Defines the font size applied to the selected text. | `new string[] { "FontSize" }` |
| FontColor | Applies a foreground color to the selected text. | `new string[] { "FontColor" }` |
| BackgroundColor | Applies a highlight (background) color to the selected text. | `new string[] { "BackgroundColor" }` |
| ClearFormat | Removes all inline formatting from the selected text. | `new string[] { "ClearFormat" }` |

Subscript, Superscript, UpperCase, LowerCase, FontName, FontSize, FontColor, BackgroundColor and ClearFormat belong to `EditorExtension.Standard`. Load `EditorExtension.Standard`, or add the individual extensions next to `EditorExtension.Basic`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "FontColor", "BackgroundColor" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontColor, EditorExtension.BackgroundColor })
    .Placeholder("Type something ...")
    .FontColor(e => { e.Default("#DC2626"); e.Mode(ColorModeType.Palette); e.Columns(5); e.ModeSwitcher(true); })
    .BackgroundColor(e => { e.Default("#FFF7C7"); e.Mode(ColorModeType.Picker); e.Columns(5); e.ModeSwitcher(false); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Toggle Text Styles

The toggle styles are `Bold`, `Italic`, `Underline`, `Strikethrough`, `Subscript`, `Superscript`, `LowerCase`, `UpperCase` and `InlineCode`. They carry no value payload. Clicking the toolbar item, or invoking the command without arguments, flips the mark for the selection or sets the active typing mark for a collapsed caret.

## Font and Styling

The `FontName`, `FontSize`, `FontColor` and `BackgroundColor` toolbar items are bound to a font family dropdown, a font size dropdown, and the foreground and background color pickers. Each accepts a typed payload, and an empty string removes the corresponding mark from the selection. For property-by-property configuration, see [Font Family Configuration](#font-family-configuration), [Font Size Configuration](#font-size-configuration) and [Font and Background Color Configuration](#font-and-background-color-configuration).

## Clear All Inline Formatting

The `ClearFormat` toolbar item strips every inline mark (bold, italic, underline, strikethrough, subscript, superscript, code, color, highlight, font size and font family) from the current selection without altering the block structure. For the programmatic equivalent, use `clearFormat()` from [Commands](#commands).

---

## Commands

Get the editor instance first. All snippets below run in a `<script>` block of the view:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
```

## Fluent Builder

```javascript
editor.commands().bold().apply();
editor.commands().italic().apply();
editor.commands().underline().apply();
editor.commands().strikethrough().apply();
editor.commands().subscript().apply();
editor.commands().superscript().apply();
editor.commands().inlineCode().apply();
editor.commands().clearFormat().apply();
editor.commands().uppercase().apply();
editor.commands().lowercase().apply();
```

Toggle commands carry no payload. They flip the mark for the selection or set the active typing mark for a collapsed caret.

## Color Commands

Both color commands share the `{ color: string }` payload. An empty string removes the corresponding mark from the selection.

### Apply a Color

```javascript
editor.commands().fontColor().color('#DC2626').apply();
editor.commands().backgroundColor().color('rgba(255, 247, 199, 1)').apply();
```

### Remove a Color

```javascript
editor.commands().fontColor().color('').apply();
editor.commands().backgroundColor().color('').apply();
```

The empty string is the convention for removing a color mark. Any other string is treated as a literal color.

## Typography Commands

### Font Size

```javascript
editor.commands().fontSize().size('16px').apply();
editor.commands().fontSize().size('').apply(); // remove the font size
```

`size` accepts any CSS size string, such as `'12px'`, `'1.5em'`, `'small'` or `'120%'`. The default dropdown item sends `{ size: 'Default' }`, which removes the font size.

### Font Family

```javascript
editor.commands().fontName().family('Georgia, serif').apply();
editor.commands().fontName().family('').apply(); // remove the font family
```

The toolbar item label is `FontName`, and the fluent builder is exposed as `.fontName()` to match it.

## Programmatic End-to-End Example

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "Strikethrough", "|",
        "FontSize", "FontName", "FontColor", "BackgroundColor", "|",
        "InlineCode", "ClearFormat"
    };
}

<div>
    <button id="boldBtn" type="button" onmousedown="return false;">Bold</button>
    <button id="underlineBtn" type="button" onmousedown="return false;">Underline</button>
    <button id="fontSizeBtn" type="button" onmousedown="return false;">18px</button>
    <button id="fontColorBtn" type="button" onmousedown="return false;">Blue text</button>
    <button id="highlightBtn" type="button" onmousedown="return false;">Highlight</button>
    <button id="clearFormatBtn" type="button" onmousedown="return false;">Clear format</button>
</div>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .Placeholder("Type something ...")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    function run(build) {
        var editor = document.getElementById('editor').ej2_instances[0];
        build(editor).apply();
    }
    document.getElementById('boldBtn').addEventListener('click', function () { run(function (e) { return e.commands().bold(); }); });
    document.getElementById('underlineBtn').addEventListener('click', function () { run(function (e) { return e.commands().underline(); }); });
    document.getElementById('fontSizeBtn').addEventListener('click', function () { run(function (e) { return e.commands().fontSize().size('18px'); }); });
    document.getElementById('fontColorBtn').addEventListener('click', function () { run(function (e) { return e.commands().fontColor().color('#00A3FF'); }); });
    document.getElementById('highlightBtn').addEventListener('click', function () { run(function (e) { return e.commands().backgroundColor().color('#FFF7C7'); }); });
    document.getElementById('clearFormatBtn').addEventListener('click', function () { run(function (e) { return e.commands().clearFormat(); }); });
</script>
```

The `onmousedown="return false;"` on each external button keeps the editor selection, so the command applies to the selected text.

---

## Font Family Configuration

The `FontSize`, `FontFamily`, `FontColor` and `BackgroundColor` properties control which values appear in the toolbar dropdowns and color pickers, and how those controls are rendered.

### Built-in Font Family

The editor starts with a default font family that inherits the font of the parent element. Users change the font of selected text with the font family dropdown. With the default font selected, the toolbar shows `Font Name`; for other fonts it shows the selected font name.

Add the `FontName` item to `ToolbarSettings.Items`, and load `EditorExtension.FontFamily`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "FontName" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily })
    .Placeholder("Type something ...")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

The default list contains Default, Arial, Helvetica, Times New Roman and Courier New.

### Custom Font Family

To replace the list, set `FontFamily.Items`. Each item has a `text` shown in the dropdown and a `value` applied to the text. `FontFamily.Width` sets the dropdown width.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Segoe UI", value = "Segoe UI, sans-serif" },
        new { text = "Roboto", value = "Roboto, sans-serif" },
        new { text = "Georgia", value = "Georgia, serif" },
        new { text = "Courier New", value = "Courier New, monospace" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontName" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily })
    .Value("<p>Customize the font family using the FontName dropdown in the toolbar.</p>")
    .Placeholder("Type something...")
    .FontFamily(e => e.Items(ViewBag.fontFamilyItems))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

An item with `value = "Default"` removes the font family so the text uses the editor's font.

### Google Font Support

Web fonts do not need to be installed on the machine. Load the web font on the page (for example with a Google Fonts `<link>` in `_Layout.cshtml`), then add its name to `FontFamily.Items`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Roboto", value = "Roboto, sans-serif" },
        new { text = "Great Vibes", value = "\"Great Vibes\", cursive" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontName" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily })
    .FontFamily(e => e.Items(ViewBag.fontFamilyItems))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Font Size Configuration

The editor starts with a default font size that inherits the size of the parent element. With the default size selected, the toolbar shows `Font Size`; for other sizes it shows the selected size.

### Built-in Font Size

Load `EditorExtension.FontSize` and add the `FontSize` item to `ToolbarSettings.Items`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "FontSize" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontSize })
    .Placeholder("Type something ...")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

The default list contains Default, 8, 10, 12, 14, 16, 18 and 24 pixels.

### Custom Font Size

Set `FontSize.Items` to replace the sizes in the dropdown. Each `value` includes a CSS unit, such as `"14px"`. `value = "Default"` removes the size.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontSizeItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "10", value = "10px" },
        new { text = "12", value = "12px" },
        new { text = "14", value = "14px" },
        new { text = "16", value = "16px" },
        new { text = "18", value = "18px" },
        new { text = "24", value = "24px" },
        new { text = "32", value = "32px" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontSize" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontSize })
    .Placeholder("Type something ...")
    .FontSize(e => { e.Width("80px"); e.Items(ViewBag.fontSizeItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Font and Background Color Configuration

Load `EditorExtension.FontColor` and `EditorExtension.BackgroundColor`, and add the `FontColor` and `BackgroundColor` items to `ToolbarSettings.Items`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "FontColor", "BackgroundColor" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontColor, EditorExtension.BackgroundColor })
    .Placeholder("Type something ...")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Custom Font and Background Colors

`FontColor` and `BackgroundColor` offer two modes, `ColorModeType.Palette` and `ColorModeType.Picker`. `Palette` shows a predefined set of colors; `Picker` shows a color scheme for choosing custom colors. `ModeSwitcher` adds a button to switch between them.

`Columns` sets the number of columns in the palette. `Default` is the color applied when the user clicks the main part of the button. `Preset` takes named color lists, and `ShowRecentColors` shows or hides the recently used colors.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontColorPreset = new {
        Brand = new string[] {
            "#1D4ED8", "#0F766E", "#B45309", "#BE123C",
            "#111827", "#6B7280", "#FFFFFF", "#000000"
        }
    };
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "Strikethrough", "Subscript", "Superscript", "LowerCase", "UpperCase", "|",
        "InlineCode", "|",
        "FontName", "FontSize", "FontColor", "BackgroundColor", "|",
        "ClearFormat"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontColor, EditorExtension.BackgroundColor })
    .FontColor(e => { e.Default("#1D4ED8"); e.Columns(4); e.ModeSwitcher(true); e.Preset(ViewBag.fontColorPreset); })
    .BackgroundColor(e => { e.Mode(ColorModeType.Picker); e.ShowRecentColors(false); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

---

## Keyboard Shortcuts for Text Formatting and Styles

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Bold** | <kbd>Ctrl</kbd> + <kbd>B</kbd> | <kbd>⌘</kbd> + <kbd>B</kbd> | Toggles bold styling on the selected text. |
| **Italic** | <kbd>Ctrl</kbd> + <kbd>I</kbd> | <kbd>⌘</kbd> + <kbd>I</kbd> | Toggles italic styling on the selected text. |
| **Underline** | <kbd>Ctrl</kbd> + <kbd>U</kbd> | <kbd>⌘</kbd> + <kbd>U</kbd> | Applies or removes underline formatting. |
| **Strikethrough** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Strikes through the selected text. |
| **Subscript** | <kbd>Ctrl</kbd> + <kbd>=</kbd> | <kbd>⌘</kbd> + <kbd>=</kbd> | Converts the selected text to subscript. |
| **Superscript** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>=</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>=</kbd> | Converts the selected text to superscript. |
| **Inline Code** | <kbd>Ctrl</kbd> + <kbd>E</kbd> | <kbd>⌘</kbd> + <kbd>E</kbd> | Formats the selected text as inline code. |
| **Clear Format** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Clears inline formatting from the selection. |
| **Uppercase** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> | Transforms the selection to uppercase. |
| **Lowercase** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd> | Transforms the selection to lowercase. |

For the remaining built-in shortcuts see [toolbar.md](toolbar.md#keyboard-access), [lists.md](lists.md#keyboard-shortcuts) and [codeblock.md](codeblock.md#keyboard-shortcut).

## API Reference

### Command builders

| Builder | Method | Description |
| --- | --- | --- |
| Toggle builders (`bold()`, `italic()`, `underline()`, `strikethrough()`, `subscript()`, `superscript()`, `inlineCode()`, `uppercase()`, `lowercase()`, `clearFormat()`) | `apply()` | Runs the toggle command. Returns a promise. |
| `fontColor()` / `backgroundColor()` | `color(colorValue: string)`, `apply()` | Sets the color value (empty string removes it) and runs the command. |
| `fontName()` | `family(fontName: string)`, `apply()` | Sets the font family name and runs the command. |
| `fontSize()` | `size(sizeValue: string)`, `apply()` | Sets the font size (with a CSS unit) and runs the command. |
| `setTextAlign()` | `align(alignment: string)`, `apply()` | Sets the text alignment and runs the command. |

### FontFamily

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Items` | item array | Default, Arial, Helvetica, Times New Roman, Courier New | Dropdown entries. Each item has `text` and `value` (optional `id`, `command`). |
| `Width` | string | `'72px'` | Width of the dropdown. |

### FontSize

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Items` | item array | Default, 8, 10, 12, 14, 16, 18, 24 (px) | Dropdown entries. Each item has `text` and `value` with a CSS unit. |
| `Width` | string | `'60px'` | Width of the dropdown. |

### FontColor and BackgroundColor

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Columns` | number | `5` | Number of columns in the color palette. |
| `Default` | string | `'#DC2626'` (font), `'#FFF7C7'` (background) | Color applied by the main button. |
| `Mode` | `ColorModeType` | `Palette` | `ColorModeType.Palette` shows a swatch grid; `ColorModeType.Picker` shows a color picker. |
| `ModeSwitcher` | bool | `false` | Shows a button to switch between palette and picker. |
| `Preset` | object of string arrays | 25-color palette | Custom color codes keyed by group label. |
| `ShowRecentColors` | bool | `true` | Shows the recently used colors section. |

### Format

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Items` | item array | Paragraph, Heading 1 to Heading 4 | Items in the Formats dropdown. |
| `Width` | string | `'75px'` | Width of the Formats dropdown. |
