# Toolbar and Quick Toolbar in ASP.NET MVC Modern Rich Text Editor

The main toolbar (`ToolbarSettings`) and the contextual quick toolbars (`QuickToolbarSettings`) of `@Html.EJS().RichTextEditorUI(...)`.
A toolbar item is shown only when the extension that owns it is loaded through `Extensions`; loading an extension
or preset never adds items to the toolbar by itself.

## Table of Contents
- [Toolbar settings](#toolbar-settings)
- [Built-in toolbar items and the extension each needs](#built-in-toolbar-items-and-the-extension-each-needs)
- [Configure toolbar items](#configure-toolbar-items)
- [Toolbar types](#toolbar-types)
- [Position, floating and hiding the toolbar](#position-floating-and-hiding-the-toolbar)
- [Dropdown item lists (Formats, FontName, FontSize, LineHeight)](#dropdown-item-lists-formats-fontname-fontsize-lineheight)
- [Custom toolbar items](#custom-toolbar-items)
- [Handle clicks with ItemClicked](#handle-clicks-with-itemclicked)
- [Update toolbar items at runtime: updateToolbarItems()](#update-toolbar-items-at-runtime-updatetoolbaritems)
- [Track formatting state: UpdatedToolbarStatus](#track-formatting-state-updatedtoolbarstatus)
- [Quick toolbars](#quick-toolbars)
- [Keyboard access](#keyboard-access)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

N> The samples assume the `Syncfusion.AspNetMvc.RichTextEditorUI` package, a theme and `@Html.EJS().ScriptManager()` are set up (see the getting started reference). Item arrays and objects are declared in the view in a `@{ }` block and passed with `ViewBag`.

## Toolbar settings

`ToolbarSettings` is a complex setting configured with a lambda: `.ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Enable` | `bool` | `true` | Renders the toolbar. `false` removes the toolbar (see pitfalls). |
| `Items` | `string[]` / `object[]` | `Undo, Redo, \|, Bold, Italic, Underline, Strikethrough, \|, Formats, Quote, \|, NumberFormatList, BulletFormatList, \|, Link, \|, HorizontalLine, InlineCode` | Items in order. `"\|"` is a separator. |
| `Type` | `ToolbarType` = `Auto`, `Expanded`, `MultiRow`, `Scrollable` | `Auto` | Overflow behavior. |
| `Position` | `ToolbarPosition` = `Top`, `Bottom` | `Top` | Toolbar above or below the content. |
| `EnableFloating` | `bool` | `true` | Keeps the toolbar visible (sticky) while its scroll parent scrolls. |
| `FloatingOffset` | `int` | `0` | Pixels from the top of the viewport while floating (for fixed page headers). |
| `ItemClicked` | event, JS function name | - | Raised for every main-toolbar and quick-toolbar item click. |
| `UpdatedToolbarStatus` | event, JS function name | - | Raised after the toolbar state is synced with the current selection. |

`ToolbarType` and `ToolbarPosition` live in the `Syncfusion.EJ2.RichTextEditorUI` namespace (`@using Syncfusion.EJ2.RichTextEditorUI`).

A toolbar item in `Items` is one of:

- Built-in by name: `"Bold"`.
- Built-in with overrides: `new { item = "Bold", tooltipText = "Strong" }` (any EJ2 Toolbar item field except `id`).
- Custom item: `new { actionId = "save", prefixIcon = "e-icons e-save", tooltipText = "Save" }`.
- Separator: `"|"`.

Mixed lists are declared as `new object[] { ... }` in the view.

The default `Items` equal the toolbar items of `EditorExtension.Basic`, which is what loads when `Extensions` is omitted or empty.

## Built-in toolbar items and the extension each needs

"Basic" = in `EditorExtension.Basic`; "Standard" = in `EditorExtension.Standard` (which also contains everything in Basic).

| Item | Control | `EditorExtension` value | In preset |
| --- | --- | --- | --- |
| `Undo`, `Redo` | button | none (always available) | always |
| `Bold`, `Italic`, `Underline`, `Strikethrough` | button | `Bold`, `Italic`, `Underline`, `StrikeThrough` | Basic |
| `Subscript`, `Superscript` | button | `Subscript`, `Superscript` | Standard |
| `UpperCase`, `LowerCase` | button | `ToUpperCase`, `ToLowerCase` | Standard |
| `InlineCode` | button | `InlineCode` | Basic |
| `HorizontalLine` | button | `HorizontalRule` | Basic |
| `Formats` | dropdown | `Formats` | Basic |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | button | `Formats` | Basic |
| `Quote` | button | `Quote` | Basic |
| `NumberedList`, `BulletList` | button | `List` | Basic |
| `NumberFormatList`, `BulletFormatList` | split button (list style options) | `List` | Basic |
| `Checklist` | button | `Checklist` | Standard |
| `Link` | button | `Link` | Basic |
| `FontName` | dropdown | `FontFamily` | Standard |
| `FontSize` | dropdown | `FontSize` | Standard |
| `LineHeight` | dropdown | `LineHeight` | Standard |
| `FontColor`, `BackgroundColor` | color picker | `FontColor`, `BackgroundColor` | Standard |
| `Alignment` | dropdown | `Alignment` | Standard |
| `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | button | `Alignment` | Standard |
| `Indent`, `Outdent` | button | `IndentOutdent` | Standard |
| `CodeBlock` | button | `CodeBlock` | Standard |
| `Callout` | split button | `Callout` | Standard |
| `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | button | `Callout` | Standard |
| `Collapsible` | dropdown | `Collapsible` | Standard |
| `ClearFormat` | button | `ClearFormat` | Standard |
| `FormatPainter` | button | `FormatPainter` | Standard |
| `Image` | button | `Image` | Standard |
| `Video` | button | `Video` | Standard |
| `Audio` | button | `Audio` | Standard |
| `Table` | button | `Table` | Standard |
| `EmojiPicker` | button | `Emoji` | Standard |
| `Import`, `Export` | dropdown | `ImportExport` | Standard |
| `ImportWord`, `ImportHTML`, `ImportMarkdown` | button | `ImportExport` | Standard |
| `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | button | `ImportExport` | Standard |
| `Print` | button | `Print` | Standard |
| `SourceCode` | button | `SourceCode` | Standard |
| `FullScreen` | button | `FullScreen` | Standard |
| `FindReplace` | button | `FindReplace` | Standard |
| `AIAssist` | button | `AiAssist` (configure `AiAssistSettings`) | Standard |
| `AIQuickActions` | dropdown | `AiAssist` | Standard |
| `AddComment`, `ViewComments` | button | `Comments` | opt-in only |
| `TrackChanges` | dropdown | `TrackChanges` | opt-in only |
| `VersionHistory` | split button | `VersionHistory` | opt-in only |

`VersionHistory` is rendered whether or not `EditorExtension.VersionHistory` is loaded. Always load `EditorExtension.VersionHistory` when you list it.

Comments, Track Changes, Version History and Collaboration are never in a preset: add `EditorExtension.Comments`, `EditorExtension.TrackChanges`, `EditorExtension.VersionHistory` and `EditorExtension.Collaboration` to `Extensions` yourself.

The full item list by group: History (`Undo`, `Redo`), text styles, fonts and colors, formatting tools (`ClearFormat`, `FormatPainter`), block formats, callouts, alignment and indent, lists, insert, import and export, collaboration, tools (`FindReplace`, `SourceCode`, `FullScreen`) and AI (`AIAssist`, `AIQuickActions`) — all covered by the table above.

## Configure toolbar items

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|",
        "Formats", "FontName", "FontSize", "|",
        "NumberFormatList", "BulletFormatList", "|", "Link", "Image", "Table"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Smaller bundle: load only what the items need.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "FontColor", "|", "Formats", "|", "Link", "Image", "Table", "|", "Undo", "Redo"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table, EditorExtension.Image, EditorExtension.FontColor })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Override a built-in item's look without changing its behavior:

```csharp
ViewBag.toolbarSettingsItems = new object[] {
    new { item = "Bold", tooltipText = "Strong text" },
    "Italic",
    "|",
    new { item = "Link", text = "Link", showTextOn = "Both" }
};
```

Every item id must be unique. A duplicate (for example `"Bold"` twice, or two custom items with the same `actionId`) rejects the whole items list.

## Toolbar types

`ToolbarSettings.Type` takes `ToolbarType` values.

| Type | Behavior |
| --- | --- |
| `ToolbarType.Auto` (default) | Resolves to `Expanded` on desktop and `Scrollable` on touch devices. |
| `ToolbarType.Expanded` | One row; overflow items move into a panel opened by the overflow button. |
| `ToolbarType.MultiRow` | Wraps items onto as many rows as needed; everything stays visible. |
| `ToolbarType.Scrollable` | One row that scrolls horizontally. |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "Strikethrough", "|", "FontName", "FontSize", "FontColor", "BackgroundColor", "|",
        "Formats", "Alignment", "NumberFormatList", "BulletFormatList", "Indent", "Outdent", "|",
        "Link", "Image", "Video", "Table", "|", "ClearFormat", "SourceCode", "FullScreen", "|", "Undo", "Redo"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => { e.Type(ToolbarType.MultiRow); e.Items(ViewBag.toolbarSettingsItems); })
    .Render()
```

`Type` can be changed at runtime; the toolbar re-renders with the new layout.

## Position, floating and hiding the toolbar

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@* Toolbar below the content (chat / comment box style) *@
@Html.EJS().RichTextEditorUI("bottomEditor")
    .ToolbarSettings(e => e.Position(ToolbarPosition.Bottom))
    .Render()

@* Sticky toolbar under a 64px fixed app header *@
@Html.EJS().RichTextEditorUI("stickyEditor")
    .ToolbarSettings(e => { e.EnableFloating(true); e.FloatingOffset(64); })
    .Height("400px")
    .Render()

@* No toolbar; keyboard shortcuts, slash commands and the text/image quick toolbars still work *@
@Html.EJS().RichTextEditorUI("noToolbarEditor")
    .ToolbarSettings(e => e.Enable(false))
    .Render()
```

Set `EnableFloating(false)` to stop the toolbar from sticking while the page scrolls.

## Dropdown item lists (Formats, FontName, FontSize, LineHeight)

These dropdowns are configured by top-level properties, not inside `ToolbarSettings`.

| Property | Sub-properties | Default items |
| --- | --- | --- |
| `Format` | `Width` (string), `Items` (`{ id, text, command }`) | Paragraph, Heading 1-4 |
| `FontFamily` | `Width` (string), `Items` (`{ text, value, id?, command? }`) | Default, Arial, Helvetica, Times New Roman, Courier New |
| `FontSize` | `Width` (string), `Items` (`{ text, value }`, value with unit such as `"14px"`) | Default, 8, 10, 12, 14, 16, 18, 24 |
| `LineHeight` | `SupportAllValues` (bool, `false`), `Items` | Default, 1, 1.15, 1.5, 2, 2.5, 3 |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Inter", value = "Inter, sans-serif" },
        new { text = "Georgia", value = "Georgia, serif" }
    };
    ViewBag.fontSizeItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "12", value = "12px" },
        new { text = "16", value = "16px" },
        new { text = "20", value = "20px" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "FontName", "FontSize" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontFamily, EditorExtension.FontSize })
    .FontFamily(e => { e.Width("160px"); e.Items(ViewBag.fontFamilyItems); })
    .FontSize(e => { e.Width("80px"); e.Items(ViewBag.fontSizeItems); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Custom toolbar items

A custom item is an EJ2 Toolbar item object plus a required `actionId`.

| Field | Type | Description |
| --- | --- | --- |
| `actionId` | `string` (required) | Identifies the item. Used as its `id` when `id` is not set. |
| `id` | `string` | Optional stable id; if set it is used instead of `actionId` for `itemId` lookups. |
| `text`, `prefixIcon`, `suffixIcon`, `tooltipText`, `cssClass`, `showTextOn`, `align`, `overflow`, `disabled`, `visible`, `width`, `htmlAttributes`, `template` | EJ2 Toolbar item fields | Passed to the underlying EJ2 Toolbar as-is. |
| `windowsShortcutText`, `macShortcutText` | `string` | Shortcut hint fields. Put the hint in `tooltipText` to show it. |

The editor attaches no behavior to a custom item. Handle the click in `ToolbarSettings.ItemClicked`.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new object[] {
        "Bold",
        "Italic",
        "|",
        new {
            actionId = "insertSignature",
            tooltipText = "Insert signature",
            prefixIcon = "e-icons e-signature"
        }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

`template` takes an EJ2 template (an HTML string or a CSS selector string):

```csharp
ViewBag.toolbarSettingsItems = new object[] {
    "Bold", "Italic", "|",
    new { actionId = "wordGoal", template = "<span class=\"word-goal\">Goal: 500 words</span>" }
};
```

## Handle clicks with ItemClicked

`ItemClicked` receives these arguments:

| Field | Type | Description |
| --- | --- | --- |
| `item` | normalized toolbar item | `item.id` is the rendered id: `<editor element id>_..._<actionId or built-in name>`. `item.source` holds the configured built-in name (for example `'Bold'`). |
| `event` | `Event` | The original click event. |
| `dataIndex` | `number` | Index used by header toolbars; not used by the editor toolbar. |

Because the rendered id carries a prefix, match with `indexOf` or `endsWith('_' + actionId)`, not `===`.

```cshtml
@{
    ViewBag.toolbarSettingsItems = new object[] {
        "Bold", "Italic", "|",
        new { actionId = "insertSignature", tooltipText = "Insert signature", prefixIcon = "e-icons e-signature" },
        new { actionId = "save", text = "Save", tooltipText = "Save (Ctrl+S)", prefixIcon = "e-icons e-save" }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("onToolbarSettingsItemClicked"); })
    .Render()

<script>
    function isItem(id, actionId) {
        return !!id && (id === actionId || id.slice(-(actionId.length + 1)) === '_' + actionId);
    }

    function onToolbarSettingsItemClicked(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        var id = args.item && args.item.id;
        if (isItem(id, 'insertSignature')) {
            editor.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
        } else if (isItem(id, 'save')) {
            console.log('Saving', editor.getHtml());
        }
    }
</script>
```

`ItemClicked` only reports clicks. To block a built-in action, cancel its command in the `BeforeCommandExecute` event.

## Update toolbar items at runtime: updateToolbarItems()

`editor.updateToolbarItems(updates)` takes a list of updates, each with an `action`.

| `action` | Fields | Description |
| --- | --- | --- |
| `'add'` | `index`, `item` | Inserts at `index` (counting separators). |
| `'remove'` | `index`, `itemId` | Removes the item that matches `itemId`. |

`itemId` is the built-in name (`'Bold'`) or the custom item's `id`/`actionId`. A batch whose `add` would create a duplicate id is rejected and nothing in the batch is applied; an id removed earlier in the same batch may be re-added. The call applies only when `ToolbarSettings.Enable` is `true`.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];

// Add a Table button at the start
editor.updateToolbarItems([{ action: 'add', index: 0, item: 'Table' }]);

// Remove the Italic button
editor.updateToolbarItems([{ action: 'remove', index: -1, itemId: 'Italic' }]);
```

Patterns built from add and remove:

- Hide or show an item: `remove` it, then `add` it back at the same index.
- Disable or enable a custom item: in one batch, `remove` it and `add` it again with `disabled: true` (or `false`).
- Block a built-in action without changing the UI: cancel it in `BeforeCommandExecute`.
- Replace the whole list: set `ToolbarSettings.Items` again; the editor compares old and new item ids and adds or removes items.

```javascript
function setSaveDisabled(disabled) {
    var editor = document.getElementById('editor').ej2_instances[0];
    editor.updateToolbarItems([
        { action: 'remove', index: -1, itemId: 'save' },
        { action: 'add', index: 3, item: { actionId: 'save', text: 'Save', prefixIcon: 'e-icons e-save', disabled: disabled } }
    ]);
}
```

Add only items whose extension is loaded; `updateToolbarItems` does not filter by loaded extensions the way the initial `Items` are filtered.

## Track formatting state: UpdatedToolbarStatus

`ToolbarSettings.UpdatedToolbarStatus` fires after the toolbar is synced with the selection. Arguments:

| Group | Fields |
| --- | --- |
| `name` | `'updatedToolbarStatus'` |
| `activeMarks` | `bold`, `italic`, `underline`, `strikethrough`, `superscript`, `subscript`, `inlineCode` (all boolean) |
| `blockFormats` | `paragraph`, `heading` (string or `null`), `codeBlock`, `blockQuote`, `orderedList`, `bulletList`, `alignLeft`, `alignCenter`, `alignRight`, `alignJustify`, `calloutInfo`, `calloutWarning`, `calloutError`, `calloutSuccess`, `calloutNote`, `checklist` |
| `styles` | `fontColor`, `backgroundColor`, `fontSize`, `fontFamily`, `lineHeight` (all string or `null`) |

Example: drive an external formatting bar.

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Undo", "Redo" };
}

<div class="my-format-bar">
    <button id="boldButton" aria-pressed="false">B</button>
    <button id="italicButton" aria-pressed="false">I</button>
    <span id="blockLabel">Block: paragraph</span>
</div>

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.UpdatedToolbarStatus("onToolbarSettingsUpdatedToolbarStatus"); })
    .Render()

<script>
    function onToolbarSettingsUpdatedToolbarStatus(args) {
        document.getElementById('boldButton').setAttribute('aria-pressed', String(!!args.activeMarks.bold));
        document.getElementById('italicButton').setAttribute('aria-pressed', String(!!args.activeMarks.italic));
        document.getElementById('blockLabel').textContent = 'Block: ' + (args.blockFormats.heading || 'paragraph');
    }

    document.getElementById('boldButton').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].commands().bold().apply();
    });
    document.getElementById('italicButton').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].commands().italic().apply();
    });
</script>
```

The event fires when `ToolbarSettings.Enable` is `true`. For a toolbar-less editor, use the `SelectionChanged` event instead.

## Quick toolbars

A quick toolbar is a popup next to the content being edited. Configure it with `QuickToolbarSettings`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Enable` | `bool` | `true` | Turns every quick toolbar on or off. |
| `Text` | `string[]` / `object[]` | `null` | Items shown on text selection. `null` or empty = no text quick toolbar. Accepts any main-toolbar item, including custom items. Items whose extension is not loaded are dropped. |
| `Link` | `string[]` / `object[]` | `Open, Copy, Edit, Remove` | Shown when the caret is in a link. Needs `EditorExtension.Link`. |
| `Image` | `string[]` / `object[]` | `AltText, Caption, \|, Align, Display, WrapText, \|, Dimension, Replace, Remove` | Shown when an image is selected. Needs `EditorExtension.Image`. |
| `Table` | `string[]` / `object[]` | `Row, Column, \|, CellBackgroundColor, Align, VerticalAlign, Styles, \|, Remove` | Shown when the caret is in a table. Needs `EditorExtension.Table`. |
| `Video` | `string[]` / `object[]` | `Caption, \|, Align, Display, WrapText, \|, Dimension, Replace, PlaybackSettings, \|, Remove` | Shown when a video is selected. Needs `EditorExtension.Video`. |
| `Audio` | `string[]` / `object[]` | `Caption, \|, Align, Display, WrapText, \|, Replace, PlaybackSettings, \|, Remove` | Shown when an audio element is selected. Needs `EditorExtension.Audio`. |
| `EnableAppendToBody` | `bool` | `false` | Mounts the popup on `document.body` so it is not clipped by `overflow` containers. |

Quick toolbar item strings (all lists also accept `"|"` and custom items with `actionId`):

| Surface | Items |
| --- | --- |
| Link | `Open`, `Copy`, `Edit`, `Remove` |
| Image | `AltText`, `Caption`, `Align`, `Display`, `WrapText`, `Dimension`, `Replace`, `Remove` |
| Table | `Row`, `Column`, `CellBackgroundColor`, `Align`, `VerticalAlign`, `Styles`, `MergeCells`, `CellProperties`, `TableProperties`, `Remove` |
| Video | `Caption`, `Align`, `Display`, `WrapText`, `Dimension`, `Replace`, `PlaybackSettings`, `Remove` |
| Audio | `Caption`, `Align`, `Display`, `WrapText`, `Replace`, `PlaybackSettings`, `Remove` |
| Text | any built-in toolbar item (see the main list) |

What the items do:

| Surface | Item | Action |
| --- | --- | --- |
| Link | `Open` / `Copy` / `Edit` / `Remove` | Opens the link / copies its address / opens the link dialog / removes the link and keeps its text |
| Image | `AltText` | Sets the alternative text |
| Image | `Caption` | Adds or removes a caption |
| Image | `Align` / `Display` / `WrapText` | Left, center, right / inline or block / wraps text left or right |
| Image | `Dimension` / `Replace` / `Remove` | Sets width and height / replaces the image / deletes it |
| Table | `Row` / `Column` | Insert or delete rows or columns; also hosts the header row and header column switches |
| Table | `CellBackgroundColor` / `Align` / `VerticalAlign` | Cell color, horizontal and vertical alignment |
| Table | `Styles` | Dashed borders or alternate row colors |
| Table | `MergeCells` / `CellProperties` / `TableProperties` | Merge or split cells / cell dialog / table dialog |
| Table | `Remove` | Deletes the table |

`MergeCells`, `CellProperties` and `TableProperties` are opt-in: add them to `QuickToolbarSettings.Table` to show them.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Link", "Image", "Table" };
    ViewBag.quickToolbarText = new string[] { "Bold", "Italic", "Underline", "|", "FontColor", "Formats", "|", "Link" };
    ViewBag.quickToolbarImage = new string[] { "AltText", "Caption", "|", "Align", "Dimension", "|", "Replace", "Remove" };
    ViewBag.quickToolbarTable = new string[] {
        "Row", "Column", "|", "MergeCells", "CellProperties", "TableProperties", "|", "Remove"
    };
    ViewBag.quickToolbarLink = new object[] {
        "Open", "Edit", "Remove", "|",
        new { actionId = "shareLink", tooltipText = "Share link", prefixIcon = "e-icons e-share" }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => { e.Items(ViewBag.toolbarSettingsItems); e.ItemClicked("onToolbarSettingsItemClicked"); })
    .QuickToolbarSettings(e => {
        e.Text(ViewBag.quickToolbarText);
        e.Image(ViewBag.quickToolbarImage);
        e.Table(ViewBag.quickToolbarTable);
        e.Link(ViewBag.quickToolbarLink);
        e.EnableAppendToBody(true);
    })
    .Render()

<script>
    // Clicks on quick toolbar items are also reported to ItemClicked
    function onToolbarSettingsItemClicked(args) {
        if (args.item && args.item.id && args.item.id.indexOf('_shareLink') > -1) {
            var anchor = window.getSelection().anchorNode;
            var link = anchor && anchor.parentElement ? anchor.parentElement.closest('a') : null;
            if (link) { navigator.clipboard.writeText(link.href); }
        }
    }
</script>
```

Turn every quick toolbar off:

```cshtml
@Html.EJS().RichTextEditorUI("editor").QuickToolbarSettings(e => e.Enable(false)).Render()
```

Inline-only editor (no main toolbar, formatting only from a text-selection popup):

```cshtml
@{
    ViewBag.quickToolbarText = new string[] {
        "Bold", "Italic", "Underline", "Strikethrough", "|", "Formats", "Quote", "|", "InlineCode"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Enable(false))
    .QuickToolbarSettings(e => e.Text(ViewBag.quickToolbarText))
    .Render()
```

Notes:

- With `ToolbarSettings.Enable` set to `false`, the text, image, video and audio quick toolbars open; the link and table quick toolbars open when the toolbar is enabled.
- The text quick toolbar does not open inside tables (the table quick toolbar owns that context), and any document change closes open quick toolbars.

## Keyboard access

| Keys | Action |
| --- | --- |
| Alt+F10 | Focus the toolbar (or an open quick toolbar). Rebind with the `toolbar-focus` key binding. |
| Arrow keys | Move between items |
| Enter / Space | Run the focused item |
| Esc | Return focus to the content |

Built-in item tooltips include their shortcut (for example Bold `Ctrl+B`, Link `Ctrl+K`, Table `Ctrl+Shift+E`). The bindings are configured through the `KeyBindings` property (see the keyboard shortcuts reference).

## Common use cases

1. Minimal comment box: default extensions, `Position(ToolbarPosition.Bottom)`, `EnableFloating(false)`, `Items` of `Bold`, `Italic`, `Link`, `BulletList`.
2. Document editor with everything visible: `EditorExtension.Standard`, `Type(ToolbarType.MultiRow)`, sticky with `FloatingOffset` equal to your app header height.
3. Mobile-friendly: keep `Type` at `Auto` (scrollable on touch), keep the list short, and add a text quick toolbar.
4. Save button in the toolbar: custom item `new { actionId = "save", ... }` plus `ItemClicked` calling `editor.getHtml()`.
5. Role-based toolbar: build `Items` in the view from the user role; for later changes call `updateToolbarItems` with `add` / `remove`.
6. Read-only toggle: set the `ReadOnly` property; the whole toolbar is disabled and quick toolbars close.
7. Custom formatting UI outside the editor: `ToolbarSettings.Enable(false)` plus `commands()` calls and the `SelectionChanged` event, or use `UpdatedToolbarStatus`.

## Pitfalls and troubleshooting

- Item missing from the toolbar: its extension is not loaded. The browser console shows
  `RichTextEditorUI: toolbar item "X" was ignored because the "y" extension is not loaded.` Add the `EditorExtension` value from the table above.
- Loading `EditorExtension.Standard` does not add items to the toolbar; the default `Items` stay at the basic set. List the items you want.
- Item names are exact, case-sensitive strings from the built-in list (for example `Strikethrough`, `Link`, `NumberedList`, `Alignment`, `CodeBlock`, `Table`).
- Custom item clicks do nothing unless `ItemClicked` handles them; compare ids with `indexOf` or a suffix check on `'_' + actionId` because rendered ids are prefixed.
- Pass mixed arrays (strings and objects) as `object[]`; pass string-only lists as `string[]`.
- `ToolbarSettings.Enable(false)` also turns off `updateToolbarItems`, `UpdatedToolbarStatus`, and the link and table quick toolbars.
- Quick toolbar clipped in a scroll container or dialog: set `QuickToolbarSettings.EnableAppendToBody(true)`.
- `ToolbarType` and `ToolbarPosition` need `@using Syncfusion.EJ2.RichTextEditorUI` in the view.
