# Text Formatting in ASP.NET MVC Modern Rich Text Editor

Inline (character-level) formatting for `@Html.EJS().RichTextEditorUI(...)`: bold/italic/underline/strikethrough, subscript/superscript, inline code, text case, font family, font size, font color, background (highlight) color, line height, clear formatting and the format painter. Every feature is an extension; a toolbar item is dropped (with a console warning) when its extension is not loaded.

## Table of Contents
- [Setup Rules That Apply to Every Feature](#setup-rules-that-apply-to-every-feature)
- [Feature Map](#feature-map)
- [Inline Formats (Bold, Italic, Underline, Strikethrough, Inline Code)](#inline-formats-bold-italic-underline-strikethrough-inline-code)
- [Subscript and Superscript](#subscript-and-superscript)
- [Uppercase and Lowercase](#uppercase-and-lowercase)
- [Font Family](#font-family)
- [Font Size](#font-size)
- [Font Color and Background Color](#font-color-and-background-color)
- [Line Height](#line-height)
- [Clear Formatting](#clear-formatting)
- [Format Painter](#format-painter)
- [Applying Formats from Code](#applying-formats-from-code)
- [Intercepting Formatting Commands](#intercepting-formatting-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup Rules That Apply to Every Feature

- Install `Syncfusion.AspNetMvc.RichTextEditorUI`, add the theme `<link>` and `ej2.min.js` to the `_Layout.cshtml` head, and call `@Html.EJS().ScriptManager()` before `</body>` (see `getting-started.md`).
- Add `@using Syncfusion.EJ2.RichTextEditorUI` to views that use `EditorExtension` or `ColorModeType`.
- Without a `.Extensions(...)` call (or an empty array) the editor loads `EditorExtension.Basic`. As soon as you pass a non-empty array it **replaces** the default, so always include `EditorExtension.Basic` (or `EditorExtension.Standard`) next to individual extensions: `.Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontColor })`.
- Loading an extension does **not** add its toolbar item. Add the item string to `ToolbarSettings.Items` (or `QuickToolbarSettings.Text`).
- Arrays and objects for settings are declared in the view in a `@{ }` block and passed with `ViewBag`; the view reads them in the lambda, for example `.ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))`.
- Events are bound by the name of a JavaScript function declared in a `<script>` block of the view.

## Feature Map

| Feature | Toolbar item | `EditorExtension` value | In preset | Command builder |
| --- | --- | --- | --- | --- |
| Bold | `Bold` | `Bold` | basic | `bold()` |
| Italic | `Italic` | `Italic` | basic | `italic()` |
| Underline | `Underline` | `Underline` | basic | `underline()` |
| Strikethrough | `Strikethrough` | `StrikeThrough` | basic | `strikethrough()` |
| Inline code | `InlineCode` | `InlineCode` | basic | `inlineCode()` |
| Subscript | `Subscript` | `Subscript` | standard | `subscript()` |
| Superscript | `Superscript` | `Superscript` | standard | `superscript()` |
| Uppercase | `UpperCase` | `ToUpperCase` | standard | `uppercase()` |
| Lowercase | `LowerCase` | `ToLowerCase` | standard | `lowercase()` |
| Font family | `FontName` | `FontFamily` | standard | `fontName().family(...)` |
| Font size | `FontSize` | `FontSize` | standard | `fontSize().size(...)` |
| Font color | `FontColor` | `FontColor` | standard | `fontColor().color(...)` |
| Background color | `BackgroundColor` | `BackgroundColor` | standard | `backgroundColor().color(...)` |
| Line height | `LineHeight` | `LineHeight` | standard | `lineHeight().lineHeight(...)` |
| Clear format | `ClearFormat` | `ClearFormat` | standard | `clearFormat()` |
| Format painter | `FormatPainter` | `FormatPainter` | standard | `copyFormat()`, `pasteFormat()`, `stopFormatPainter()`, `clearCopiedFormat()` |

Naming to keep in mind: the toolbar item is `Strikethrough` and the enum value is `StrikeThrough`; the toolbar items are `UpperCase` / `LowerCase`, the enum values are `ToUpperCase` / `ToLowerCase`, and the commands are `uppercase()` / `lowercase()`; the font family toolbar item is `FontName` and its command is `fontName()`.

The default toolbar (basic preset) is: `Undo, Redo, |, Bold, Italic, Underline, Strikethrough, |, Formats, Quote, |, NumberFormatList, BulletFormatList, |, Link, |, HorizontalLine, InlineCode`.

## Inline Formats (Bold, Italic, Underline, Strikethrough, Inline Code)

These are in `EditorExtension.Basic`, so the default editor already has them. `InlineCode` renders the selection in a monospace font for short code fragments; use a code block for multi-line code (see `block-formatting.md`).

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "Underline", "Strikethrough", "|", "InlineCode" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Value("<p>Select some text and press <strong>Ctrl+B</strong>.</p>")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Inline formats in the quick toolbar

The text quick toolbar appears next to a text selection. `QuickToolbarSettings.Text` defaults to `null`, which means no text quick toolbar is rendered until you set items.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.quickToolbarSettingsText = new string[] { "Bold", "Italic", "Underline", "|", "Formats", "Link" };
}

@Html.EJS().RichTextEditorUI("editor")
    .QuickToolbarSettings(e => e.Text(ViewBag.quickToolbarSettingsText))
    .Render()
```

### Markdown-style auto-format

With `InteractionSettings.EnableAutoFormat` (default `true`), typing Markdown syntax such as `**text**` applies the format. Use `.InteractionSettings(e => e.EnableAutoFormat(false))` to keep the characters as plain text.

## Subscript and Superscript

Load `EditorExtension.Subscript` and `EditorExtension.Superscript` (both in `EditorExtension.Standard`) and add `Subscript` / `Superscript`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Subscript", "Superscript" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Subscript, EditorExtension.Superscript })
    .Value("<p>H2O and x2</p>")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Uppercase and Lowercase

`UpperCase` and `LowerCase` change the characters of the selected text itself (not a CSS `text-transform` style), so the change is permanent and survives export.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "UpperCase", "LowerCase" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.ToUpperCase, EditorExtension.ToLowerCase })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Font Family

Extension: `EditorExtension.FontFamily`. Toolbar item: `FontName`. Property: `FontFamily`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Width` | string | `'72px'` | Width of the dropdown in the toolbar |
| `Items` | item array | Default, Arial, Helvetica, Times New Roman, Courier New | Dropdown entries |

Each item is `{ text, value }` (optional `id`, `command`). `text` is shown in the dropdown, `value` is the CSS font family applied. An item with `value = "Default"` removes the font family so the text inherits the editor font.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Segoe UI", value = "Segoe UI" },
        new { text = "Roboto", value = "Roboto" },
        new { text = "Georgia", value = "Georgia" },
        new { text = "Monospace", value = "Consolas, \"Courier New\", monospace" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontName", "|", "Bold", "Italic" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily })
    .FontFamily(e => { e.Width("160px"); e.Items(ViewBag.fontFamilyItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

To use a web font, load it on the page first (for example a `<link>` to the font stylesheet in `_Layout.cshtml`), then add it to `Items`.

## Font Size

Extension: `EditorExtension.FontSize`. Toolbar item: `FontSize`. Property: `FontSize`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Width` | string | `'60px'` | Width of the dropdown in the toolbar |
| `Items` | item array | Default, 8, 10, 12, 14, 16, 18, 24 (values in `px`) | Dropdown entries |

Each item is `{ text, value }`. `value` includes a CSS unit (for example `"14px"`). `value = "Default"` removes the size.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontSizeItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "12", value = "12px" },
        new { text = "16", value = "16px" },
        new { text = "20", value = "20px" },
        new { text = "32", value = "32px" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontName", "FontSize" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily, EditorExtension.FontSize })
    .FontSize(e => { e.Width("80px"); e.Items(ViewBag.fontSizeItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Font Color and Background Color

Extensions: `EditorExtension.FontColor`, `EditorExtension.BackgroundColor`. Toolbar items: `FontColor`, `BackgroundColor`. Properties: `FontColor` and `BackgroundColor`. Both open a split-button color picker; clicking the main part of the button applies the current color.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Default` | string | `'#DC2626'` (font) / `'#FFF7C7'` (background) | Color applied by the main button |
| `Mode` | `ColorModeType` | `Palette` | `ColorModeType.Palette` shows preset swatches; `ColorModeType.Picker` shows a full color picker |
| `Columns` | number | `5` | Swatches per row in the palette |
| `Preset` | object of string arrays | `{ Custom: [25 colors] }` | Named palettes (property name = group label) |
| `ModeSwitcher` | bool | `false` | Shows a button to switch palette/picker |
| `ShowRecentColors` | bool | `true` | Shows recently used colors |

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontColorPreset = new {
        Brand = new string[] { "#1D4ED8", "#0F766E", "#B45309", "#BE123C", "#111827", "#6B7280", "#FFFFFF", "#000000" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "|", "FontColor", "BackgroundColor" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontColor, EditorExtension.BackgroundColor })
    .FontColor(e => { e.Default("#1D4ED8"); e.Columns(4); e.ModeSwitcher(true); e.Preset(ViewBag.fontColorPreset); })
    .BackgroundColor(e => { e.Mode(ColorModeType.Picker); e.ShowRecentColors(false); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Line Height

Extension: `EditorExtension.LineHeight`. Toolbar item: `LineHeight`. Property: `LineHeight`. Applies to whole paragraphs (all blocks in the selection), not to characters.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `SupportAllValues` | bool | `false` | Shows a line height from loaded or pasted content that is not in `Items` as a `Custom: {value}` entry |
| `Items` | item array | Default, 1, 1.15, 1.5, 2, 2.5, 3 | Dropdown entries |

Each item is `{ text, value }`. `value` is a unitless multiplier string, as in CSS; `"Default"` clears the line height. The editor applies the values `1`, `1.15`, `1.5`, `2`, `2.5`, `3` and `Default`. Use `text` to rename these entries and choose a subset.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.lineHeightItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Single", value = "1" },
        new { text = "Relaxed", value = "1.5" },
        new { text = "Double", value = "2" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "|", "LineHeight" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.LineHeight })
    .LineHeight(e => { e.SupportAllValues(true); e.Items(ViewBag.lineHeightItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Clear Formatting

Extension: `EditorExtension.ClearFormat`. Toolbar item: `ClearFormat`. Command: `clearFormat()`. Shortcut: Ctrl + Shift + R.

`ClearFormatSettings` decides what is removed. The editor reads it every time the command runs, so runtime changes apply immediately.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `ClearInlineFormat` | bool | `true` | Removes inline marks: bold, italic, underline, strikethrough, font family/size, font/background color |
| `ClearBlockFormat` | bool | `false` | Turns headings, blockquotes, alignment, indentation and lists back into plain paragraphs |
| `ClearProtectedFormat` | bool | `false` | Also removes marks that are normally kept, such as hyperlinks. Takes effect when `ClearInlineFormat` is also `true` |

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Formats", "Bold", "Italic", "|", "ClearFormat" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.ClearFormat })
    .ClearFormatSettings(e => { e.ClearInlineFormat(true); e.ClearBlockFormat(true); e.ClearProtectedFormat(false); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Hyperlinks are kept by default; set `ClearProtectedFormat` to `true` to remove them as well.

## Format Painter

Extension: `EditorExtension.FormatPainter` (in `EditorExtension.Standard`). Toolbar item: `FormatPainter`.

How users use it:
1. Put the cursor in text that has the wanted formatting and click **Format Painter**.
2. Select the target text. The formatting is applied on pointer-up and the painter turns off (once mode).
3. Double-click **Format Painter** for sticky mode (apply to many selections); click it again to stop. While active, the toolbar item is pressed (`aria-pressed="true"`) and the editor shows a brush cursor.

### FormatPainterSettings

`FormatPainterSettings` is **read once when the editor is created**; changing it later has no effect.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Include` | filter object | `{}` | Narrows what is copied/applied. A missing part allows everything eligible |
| `Exclude` | filter object | `{}` | Removes marks/blocks/attributes from copying |

Filter object fields:

| Field | Type | Description |
| --- | --- | --- |
| `marks` | string array | Mark names, such as `bold`, `italic`, `textStyle` |
| `blocks` | string array | Block node names, such as `heading`, `blockquote`; `'*'` matches every block |
| `attributes` | object of string arrays | Attribute keys per mark/block, such as `{ textStyle: ['color'] }` |

The `link`, `commentThread` and `trackedDeletion` marks are always excluded, whatever you configure.

### Events

| Event | Args | Fields |
| --- | --- | --- |
| `FormatPainterStateChange` | state change args | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat` |
| `FormatPainted` | painted args | `name`, `ranges` (`{ from, to }[]`), `marks` (`string[]`), `blockApplied`, `mode` |

`FormatPainted` reports the attempt, not a committed change: a rejected or empty paste can still raise it.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    // Copy inline styles only (no block formats), and never copy font size.
    ViewBag.formatPainterSettingsExclude = new {
        blocks = new string[] { "*" },
        attributes = new { textStyle = new string[] { "fontSize" } }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "FontColor", "BackgroundColor", "|", "FormatPainter", "ClearFormat" };
}

<div id="painterMode">Format painter: idle</div>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .FormatPainterSettings(e => e.Exclude(ViewBag.formatPainterSettingsExclude))
    .FormatPainterStateChange("onFormatPainterStateChange")
    .FormatPainted("onFormatPainted")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    function onFormatPainterStateChange(args) {
        document.getElementById('painterMode').textContent = 'Format painter: ' + args.mode;
    }

    function onFormatPainted(args) {
        console.log('Painted marks:', args.marks, 'block applied:', args.blockApplied);
    }
</script>
```

### Format painter commands

| Builder | Description |
| --- | --- |
| `copyFormat(mode?)` | Copies the formatting at the cursor. `mode`: `'once'` (default) or `'sticky'` |
| `pasteFormat()` | Applies the copied formatting to the selection |
| `stopFormatPainter()` | Turns the painter off |
| `clearCopiedFormat()` | Discards the copied formatting |

`copyFormat` takes the mode as a method argument (`copyFormat('sticky')`), not as a chained setter.

Keyboard: Alt + Shift + C copies the formatting at the cursor without turning on paint mode; Alt + Shift + V applies it to the selection. These two shortcuts are fixed in the extension and are not part of `KeyBindings`.

## Applying Formats from Code

Get the instance with `document.getElementById('editor').ej2_instances[0]` and call `commands()`. Each builder's `apply()` returns a promise that resolves with the command result (check `status`: `'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`). Commands act on the current selection; the matching extension must be loaded.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button id="highlightBtn" type="button" onmousedown="return false;">Highlight selection</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .Render()

<script>
    document.getElementById('highlightBtn').addEventListener('click', async function () {
        var editor = document.getElementById('editor').ej2_instances[0];
        await editor.commands().bold().apply();
        await editor.commands().fontColor().color('#1D4ED8').apply();
        await editor.commands().backgroundColor().color('#FFF7C7').apply();
        var result = await editor.commands().fontSize().size('20px').apply();
        console.log(result.command, result.status);
    });
</script>
```

Full list of builder calls for this area:

```javascript
editor.commands().bold().apply();
editor.commands().italic().apply();
editor.commands().underline().apply();
editor.commands().strikethrough().apply();
editor.commands().subscript().apply();
editor.commands().superscript().apply();
editor.commands().inlineCode().apply();
editor.commands().uppercase().apply();
editor.commands().lowercase().apply();
editor.commands().fontName().family('Georgia').apply();      // 'Default' clears
editor.commands().fontSize().size('20px').apply();           // 'Default' clears
editor.commands().fontColor().color('#1D4ED8').apply();
editor.commands().backgroundColor().color('#FFF7C7').apply();
editor.commands().lineHeight().lineHeight('1.5').apply();    // 'Default' clears
editor.commands().clearFormat().apply();
editor.commands().copyFormat('sticky').apply();
editor.commands().pasteFormat().apply();
editor.commands().stopFormatPainter().apply();
editor.commands().clearCopiedFormat().apply();
```

Tip: a toolbar button outside the editor steals focus. Add `onmousedown="return false;"` to the external button so the editor selection stays, and check `status === 'noop'` in the returned promise when a command seems to do nothing.

## Intercepting Formatting Commands

`BeforeCommandExecute` fires before every command (toolbar, keyboard, quick toolbar, slash, API) and can cancel it or change `value`; `CommandExecuted` fires after. Command names in these events are the internal names: `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase`, `setFontFamily`, `setFontSize`, `fontColor`, `backgroundColor`, `setLineHeight`, `clearFormat`, `copyFormat`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat`.

The builder `fontName()` raises `setFontFamily`, `fontSize()` raises `setFontSize`, and `lineHeight()` raises `setLineHeight`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .CommandExecuted("onCommandExecuted")
    .Render()

<script>
    var allowedColors = ['#000000', '#1D4ED8', '#DC2626'];

    function onBeforeCommandExecute(args) {
        // Block underline everywhere.
        if (args.command === 'underline') {
            args.cancel = true;
        }
        // Only allow brand colors.
        if (args.command === 'fontColor' && allowedColors.indexOf(args.value.color.toUpperCase()) === -1) {
            args.cancel = true;
        }
        // Cap font size at 32px.
        if (args.command === 'setFontSize' && parseInt(args.value.size, 10) > 32) {
            args.value = { size: '32px' };
        }
    }

    function onCommandExecuted(args) {
        console.log(args.command + ': ' + args.status);
    }
</script>
```

## Keyboard Shortcuts

| `KeyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `bold` | Ctrl + B | Bold | `EditorExtension.Bold` |
| `italic` | Ctrl + I | Italic | `EditorExtension.Italic` |
| `underline` | Ctrl + U | Underline | `EditorExtension.Underline` |
| `strikethrough` | Ctrl + Shift + S | Strikethrough | `EditorExtension.StrikeThrough` |
| `inlinecode` | Ctrl + E | Inline code | `EditorExtension.InlineCode` |
| `subscript` | Ctrl + = | Subscript | `EditorExtension.Subscript` |
| `superscript` | Ctrl + Shift + = | Superscript | `EditorExtension.Superscript` |
| `uppercase` | Ctrl + Shift + U | Uppercase | `EditorExtension.ToUpperCase` |
| `lowercase` | Ctrl + Shift + L | Lowercase | `EditorExtension.ToLowerCase` |
| `clear-format` | Ctrl + Shift + R | Clear format | `EditorExtension.ClearFormat` |
| (fixed) | Alt + Shift + C / Alt + Shift + V | Copy / apply format | `EditorExtension.FormatPainter` |

On macOS `ctrl` maps to Cmd. Font family, font size, colors and line height have no default shortcuts.

Rebind or remove with `KeyBindings`; unspecified actions keep their defaults, and an empty string removes a shortcut:

```cshtml
@{
    ViewBag.keyBindings = new { strikethrough = "ctrl+alt+s", inlinecode = "" };
}

@Html.EJS().RichTextEditorUI("editor").KeyBindings(ViewBag.keyBindings).Render()
```

With `EditorExtension.Alignment` loaded, the editor routes Ctrl + E to inline code while `inlinecode` is bound to Ctrl + E.

## Common Use Cases

**Minimal "comment box" editor (bold, italic, link only)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Link" };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))   // the basic preset is enough
    .Render()
```

**Brand-restricted typography**: offer only brand fonts and sizes, a brand color palette, and hide recent colors.

```cshtml
@{
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Inter", value = "Inter, sans-serif" }
    };
    ViewBag.fontSizeItems = new object[] {
        new { text = "Body", value = "16px" },
        new { text = "Large", value = "20px" },
        new { text = "Small", value = "13px" }
    };
    ViewBag.fontColorPreset = new {
        Brand = new string[] { "#0F172A", "#2563EB", "#DC2626", "#16A34A", "#F59E0B", "#FFFFFF" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontName", "FontSize", "FontColor" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily, EditorExtension.FontSize, EditorExtension.FontColor })
    .FontFamily(e => e.Items(ViewBag.fontFamilyItems))
    .FontSize(e => e.Items(ViewBag.fontSizeItems))
    .FontColor(e => { e.Default("#0F172A"); e.Columns(3); e.ShowRecentColors(false); e.Preset(ViewBag.fontColorPreset); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

**"Mark as important" button** that applies bold + red + yellow highlight from outside the editor: chain `bold()`, `fontColor().color('#DC2626')`, `backgroundColor().color('#FEF08A')` as in [Applying Formats from Code](#applying-formats-from-code).

**Reset pasted content to plain paragraphs**: set `.ClearFormatSettings(e => { e.ClearInlineFormat(true); e.ClearBlockFormat(true); e.ClearProtectedFormat(true); })`, select all and run `editor.commands().clearFormat().apply()`.

**Format painter that copies only colors**: pass `ViewBag.formatPainterSettingsInclude = new { marks = new string[] { "textStyle" }, attributes = new { textStyle = new string[] { "color", "backgroundColor" } } }` to `.FormatPainterSettings(e => { e.Include(ViewBag.formatPainterSettingsInclude); e.Exclude(ViewBag.formatPainterSettingsExclude); })`, with `Exclude` set to `new { blocks = new string[] { "*" } }`. Attribute names inside `textStyle` follow the headless schema; `fontSize` is confirmed by the format painter sample.

**Show the active format painter state in your own UI**: handle `FormatPainterStateChange` and write `args.mode` into a page element (example above).

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item missing, console says `toolbar item "X" was ignored because the "..." extension is not loaded` | Add the extension to `.Extensions(...)` |
| Bold/italic stopped working after adding `.Extensions(...)` | A non-empty array replaces the default; include `EditorExtension.Basic` or `EditorExtension.Standard` |
| Custom line height value does nothing | The editor applies `1, 1.15, 1.5, 2, 2.5, 3` and `Default` |
| `FormatPainterSettings` change at runtime ignored | Read only at creation; destroy and re-create the editor to apply |
| Links survive Clear Format | Hyperlinks are kept by default; set `ClearProtectedFormat(true)` together with `ClearInlineFormat(true)` to remove them |
| Headings/lists survive Clear Format | `ClearBlockFormat` defaults to `false` |
| Command from an external button does nothing | The editor lost its selection; add `onmousedown="return false;"` to the button, or check `status === 'noop'` in the returned promise |
| Strikethrough, superscript or alignment item not recognized | Item names are `Strikethrough`, `Superscript`, `Subscript` and `Alignment` |
| Event handler not called | Pass the function name as a string (`.BeforeCommandExecute("onBeforeCommandExecute")`) and declare the function globally in a `<script>` block |
