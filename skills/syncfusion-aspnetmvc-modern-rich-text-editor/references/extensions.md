# Extensions in ASP.NET MVC Modern Rich Text Editor

Every feature of `@Html.EJS().RichTextEditorUI(...)` (tables, images, emoji, find and replace, ...) ships as an extension that you
list in the `Extensions` property. This file covers the presets, every built-in extension and the toolbar / slash items it
owns, the always-on core, custom extensions (`editorDefineExtension`, `editorDefineUIExtension`), raw Headless Editor
definitions, and troubleshooting.

## Table of Contents

- [How the Extensions property works](#how-the-extensions-property-works)
- [EditorExtension.Basic preset](#editorextensionbasic-preset)
- [EditorExtension.Standard preset](#editorextensionstandard-preset)
- [Combine a preset with individual extensions](#combine-a-preset-with-individual-extensions)
- [Optional extensions (not in any preset)](#optional-extensions-not-in-any-preset)
- [Always-on core](#always-on-core)
- [Built-in extensions reference](#built-in-extensions-reference)
- [Toolbar item to extension map](#toolbar-item-to-extension-map)
- [Slash menu item to extension map](#slash-menu-item-to-extension-map)
- [Quick toolbars](#quick-toolbars)
- [Extension dependencies](#extension-dependencies)
- [Extension handles and identity](#extension-handles-and-identity)
- [Custom editor extensions: editorDefineExtension](#custom-editor-extensions-editordefineextension)
- [Custom UI extensions: editorDefineUIExtension](#custom-ui-extensions-editordefineuiextension)
- [Wiring a custom extension to the toolbar or slash menu](#wiring-a-custom-extension-to-the-toolbar-or-slash-menu)
- [Raw Headless Editor extension definitions](#raw-headless-editor-extension-definitions)
- [Headless Editor architecture](#headless-editor-architecture)
- [Common use cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

N> The samples assume the `Syncfusion.AspNetMvc.RichTextEditorUI` package, a theme and `@Html.EJS().ScriptManager()` are set up. Add `@using Syncfusion.EJ2.RichTextEditorUI` to views that use `EditorExtension` or other enums.

## How the Extensions property works

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Extensions` | `EditorExtension[]` | empty (loads `EditorExtension.Basic`) | The `EditorExtension` values to load: individual extensions and presets |

Rules:

- Omitted or empty loads `EditorExtension.Basic`.
- If you list anything, **only** what you list is loaded (plus the always-on core). `new EditorExtension[] { EditorExtension.Bold }` gives a bold-only editor.
- Duplicates are loaded once. The first occurrence of a name wins.
- `Extensions` is read once, when the editor is created. Changing it afterwards has no effect; to switch feature sets, render the editor again.
- Loading a feature does **not** add its toolbar item. Add items in `ToolbarSettings.Items` yourself.
- A toolbar, text quick toolbar or slash item whose extension is not loaded is dropped with a console warning:
  `RichTextEditorUI: toolbar item "<item>" was ignored because the "<name>" extension is not loaded.`
- Settings such as `TableSettings` are used only when the owning extension is loaded.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "Formats", "|", "Link", "Image", "Table"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table, EditorExtension.Image })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## EditorExtension.Basic preset

Loaded by default. Contains: `Bold`, `Italic`, `Underline`, `StrikeThrough`, `Formats`, `Quote`, `Link`, `List`, `InlineCode`, `HorizontalRule`.

Default toolbar (`ToolbarSettings.Items` default):

```csharp
new string[] { "Undo", "Redo", "|", "Bold", "Italic", "Underline", "Strikethrough", "|", "Formats", "Quote", "|",
    "NumberFormatList", "BulletFormatList", "|", "Link", "|", "HorizontalLine", "InlineCode" }
```

These two editors are identical:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editorA").Render()
<br />
@Html.EJS().RichTextEditorUI("editorB")
    .Extensions(new EditorExtension[] { EditorExtension.Basic })
    .Render()
```

If `Extensions` is empty and `EditorExtension.Basic` is not available, the console warns ``RichTextEditorUI: `extensions` is empty and `basicExtension` is not loaded. Only the core editor is created.`` Set `Extensions` to `EditorExtension.Basic`, a preset or the extensions you need.

## EditorExtension.Standard preset

Everything in `EditorExtension.Basic`, plus: `Emoji`, `AiAssist`, `Subscript`, `Superscript`, `FontColor`, `BackgroundColor`, `Alignment`, `Image`, `Video`, `Audio`, `Table`, `ClearFormat`, `ToLowerCase`, `ToUpperCase`, `FontFamily`, `FontSize`, `LineHeight`, `CodeBlock`, `Callout`, `Checklist`, `Collapsible`, `IndentOutdent`, `Markdown`, `SlashCommand`, `ImportExport`, `PasteCleanup`, `Counter`, `Resize`, `SourceCode`, `FullScreen`, `Print`, `FindReplace`, `FormatPainter`, `Mention`.

Not included: `Comments`, `TrackChanges`, `VersionHistory`, `Collaboration`.

Visible side effects that need no toolbar item: `SlashCommand` opens the `/` menu, `Counter` shows a word/character footer (both units `enable: true` by default), `Resize` adds a resize handle, `PasteCleanup` processes paste, and `Markdown` enables `getMarkdown()` and `ValueFormat.Markdown`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "FontName", "FontSize", "FontColor", "BackgroundColor", "|",
        "Formats", "Alignment", "NumberFormatList", "BulletFormatList", "|",
        "Link", "Image", "Video", "Table", "CodeBlock", "|", "FindReplace", "SourceCode", "FullScreen"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Combine a preset with individual extensions

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "FontColor", "BackgroundColor", "|", "EmojiPicker" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.FontColor, EditorExtension.BackgroundColor, EditorExtension.Emoji })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Listing extensions without a preset loads only those extensions.

## Optional extensions (not in any preset)

| `EditorExtension` | Feature | Settings property | Toolbar items |
| --- | --- | --- | --- |
| `Comments` | Comments and threads | `CommentSettings` | `AddComment`, `ViewComments` |
| `TrackChanges` | Track changes, accept/reject | `TrackChangesSettings` | `TrackChanges` |
| `VersionHistory` | Saved versions, view/restore | `VersionHistorySettings` (set `Storage` at initial render via `JRaw`) | `VersionHistory` |
| `Collaboration` | Real-time collaboration with Yjs | `CollaborationSettings` (`yjs`, `fragment` required) | none |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.commentUser = new { id = "u1", name = "Alex" };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "AddComment", "ViewComments" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => e.User(ViewBag.commentUser))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Add `VersionHistory` to the toolbar only when `EditorExtension.VersionHistory` is loaded: the `VersionHistory` item is rendered even when the extension is missing, and then has nothing to drive it.

## Always-on core

Loaded in every editor, whatever `Extensions` contains (even `EditorExtension.Bold` alone):

- Paragraphs and hard line breaks (Shift+Enter).
- Undo/redo history, configured by `UndoRedoSteps` (default 30) and `UndoRedoTimer` (default 300 ms); keys Mod+Z / Mod+Y. The `Undo` / `Redo` toolbar items and `commands().undo()` / `.redo()` need no extension.
- Placeholder (`Placeholder` property).
- Block containers: structural wrappers such as `<div>` and `<section>` keep their level.
- Inline styles kept from loaded or pasted content, limited to `AllowedCssProperties`.

Toolbar items with no extension (always shown): `Undo`, `Redo`, `"|"` separators, and custom items (`actionId`).

## Built-in extensions reference

"Name" is the internal extension name used in console warnings. "Kind": E = editor extension (schema/commands, passed to the Headless Editor), UI = UI extension (never reaches the Headless Editor).

| `EditorExtension` | Name | Kind | Preset | Feature | Settings |
| --- | --- | --- | --- | --- | --- |
| `Bold` | `bold` | E | Basic | Bold | `KeyBindings` |
| `Italic` | `italic` | E | Basic | Italic | |
| `Underline` | `underline` | E | Basic | Underline | |
| `StrikeThrough` | `strikethrough` | E | Basic | Strikethrough | |
| `Formats` | `heading` | E | Basic | Paragraph, Heading 1-4 | `Format` |
| `Quote` | `blockquote` | E | Basic | Blockquote | |
| `Link` | `link` | E | Basic | Hyperlinks, link quick toolbar | `LinkSettings` |
| `List` | `list` | E | Basic | Numbered/bulleted lists, list styles | `ListSettings` |
| `InlineCode` | `inlineCode` | E | Basic | Inline code | |
| `HorizontalRule` | `horizontalRule` | E | Basic | Horizontal line | |
| `Subscript` / `Superscript` | `subscript` / `superscript` | E | Standard | Sub/superscript | |
| `ToUpperCase` / `ToLowerCase` | `toUpperCase` / `toLowerCase` | E | Standard | Change case | |
| `FontFamily` | `fontFamily` | E | Standard | Font family | `FontFamily` |
| `FontSize` | `fontSize` | E | Standard | Font size | `FontSize` |
| `FontColor` | `fontColor` | E | Standard | Font color | `FontColor` |
| `BackgroundColor` | `backgroundColor` | E | Standard | Highlight color | `BackgroundColor` |
| `LineHeight` | `lineHeight` | E | Standard | Line height | `LineHeight` |
| `Alignment` | `textAlign` | E | Standard | Text alignment | |
| `IndentOutdent` | `indentOutdent` | E | Standard | Indent/outdent | `InteractionSettings.EnableTabKeyIndent` |
| `Checklist` | `task-list` | E | Standard | Checklists (needs `List`) | |
| `Callout` | `callout` | E | Standard | Callout blocks | |
| `CodeBlock` | `codeBlock` | E | Standard | Code blocks | `CodeBlockSettings` |
| `Collapsible` | `collapsible` | E | Standard | Collapsible headings/paragraphs | |
| `ClearFormat` | `clearFormatting` | E | Standard | Clear formatting | `ClearFormatSettings` |
| `FormatPainter` | `formatPainter` | E | Standard | Format painter | `FormatPainterSettings` |
| `Image` | `image` | E | Standard | Images, image quick toolbar | `ImageSettings` |
| `Video` | `video` | E | Standard | Video | `VideoSettings` |
| `Audio` | `audio` | E | Standard | Audio | `AudioSettings` |
| `Table` | `table` | E | Standard | Tables, table quick toolbar | `TableSettings` |
| `Markdown` | (headless) | E | Standard | Markdown value format, `getMarkdown()` | `ValueFormat` |
| `Counter` | (headless) | E | Standard | Word/character count footer, limits | `CounterSettings` |
| `Mention` | (headless) | E | Standard | Mentions | `MentionSettings` |
| `SlashCommand` | `slashCommand` | UI | Standard | Slash `/` menu | `SlashCommandSettings` |
| `Emoji` | `emoji` | UI | Standard | Emoji picker, special characters | `EmojiSettings` |
| `PasteCleanup` | `pasteCleanup` | UI | Standard | Paste cleanup | `PasteCleanupSettings` |
| `ImportExport` | `importExport` | UI | Standard | Import/export Word, PDF, HTML, Markdown | `ImportExportSettings` |
| `Resize` | `resize` | UI | Standard | Resizable editor | `ResizeSettings` |
| `SourceCode` | `sourceCode` | UI | Standard | Source code view | |
| `FullScreen` | `fullScreen` | UI | Standard | Full-screen mode | `FullScreenMode` |
| `Print` | `print` | UI | Standard | Print | |
| `AiAssist` | `aiAssist` | UI | Standard | AI Assist | `AiAssistSettings` |
| `FindReplace` | `findReplace` | E | Standard | Find and replace | `KeyBindings` |
| `Comments` | `comments` | E | Optional | Comments | `CommentSettings` |
| `TrackChanges` | `trackChanges` | E | Optional | Track changes | `TrackChangesSettings` |
| `VersionHistory` | (headless) | E | Optional | Version history | `VersionHistorySettings` |
| `Collaboration` | `collaboration` | E + UI | Optional | Yjs collaboration (+ collaborator avatars UI) | `CollaborationSettings` |

Names shown as "(headless)" come from the Headless Editor package and are not in the item maps; they never appear in toolbar warnings. Undo/redo and the core are always on and need no `EditorExtension` value.

## Toolbar item to extension map

Load the `EditorExtension` value in the right column.

| Toolbar item(s) | Extension name | Load |
| --- | --- | --- |
| `Bold` | `bold` | `Bold` |
| `Italic` | `italic` | `Italic` |
| `Underline` | `underline` | `Underline` |
| `Strikethrough` | `strikethrough` | `StrikeThrough` |
| `Subscript` | `subscript` | `Subscript` |
| `Superscript` | `superscript` | `Superscript` |
| `UpperCase` | `toUpperCase` | `ToUpperCase` |
| `LowerCase` | `toLowerCase` | `ToLowerCase` |
| `HorizontalLine` | `horizontalRule` | `HorizontalRule` |
| `InlineCode` | `inlineCode` | `InlineCode` |
| `Formats`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4`, `Paragraph` | `heading` | `Formats` |
| `Quote` | `blockquote` | `Quote` |
| `Collapsible` | `collapsible` | `Collapsible` |
| `FontName` | `fontFamily` | `FontFamily` |
| `FontSize` | `fontSize` | `FontSize` |
| `LineHeight` | `lineHeight` | `LineHeight` |
| `FontColor` | `fontColor` | `FontColor` |
| `BackgroundColor` | `backgroundColor` | `BackgroundColor` |
| `BulletList`, `NumberedList`, `NumberFormatList`, `BulletFormatList` | `list` | `List` |
| `Checklist` | `task-list` | `Checklist` (+ `List`) |
| `Alignment`, `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | `textAlign` | `Alignment` |
| `Indent`, `Outdent` | `indentOutdent` | `IndentOutdent` |
| `CodeBlock` | `codeBlock` | `CodeBlock` |
| `Callout`, `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | `callout` | `Callout` |
| `Link` | `link` | `Link` |
| `Image` | `image` | `Image` |
| `Video` | `video` | `Video` |
| `Audio` | `audio` | `Audio` |
| `Table` | `table` | `Table` |
| `ClearFormat` | `clearFormatting` | `ClearFormat` |
| `FormatPainter` | `formatPainter` | `FormatPainter` |
| `EmojiPicker` | `emoji` | `Emoji` |
| `Import`, `Export`, `ImportWord`, `ImportHTML`, `ImportMarkdown`, `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | `importExport` | `ImportExport` |
| `Print` | `print` | `Print` |
| `SourceCode` | `sourceCode` | `SourceCode` |
| `FindReplace` | `findReplace` | `FindReplace` |
| `FullScreen` | `fullScreen` | `FullScreen` |
| `AIAssist`, `AIQuickActions` | `aiAssist` | `AiAssist` |
| `AddComment`, `ViewComments` | `comments` | `Comments` |
| `TrackChanges` | `trackChanges` | `TrackChanges` |
| `VersionHistory` | (not mapped; never auto-hidden) | `VersionHistory` |
| `Undo`, `Redo`, `"\|"`, custom `{ actionId, ... }` items | none | always shown |

## Slash menu item to extension map

The slash menu itself needs `EditorExtension.SlashCommand` (in `EditorExtension.Standard`).

| Slash item(s) (`SlashCommandSettings.Items`) | Extension name | Load |
| --- | --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | `heading` | `Formats` |
| `Blockquote` | `blockquote` | `Quote` |
| `NumberedList`, `BulletList` | `list` | `List` |
| `Checklist` | `task-list` | `Checklist` |
| `Collapsible Paragraph`, `Collapsible Heading 1` ... `Collapsible Heading 4` | `collapsible` | `Collapsible` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | `callout` | `Callout` |
| `Table` | `table` | `Table` |
| `Image` | `image` | `Image` |
| `Link` | `link` | `Link` |
| `Emoji` | `emoji` | `Emoji` |

Default `SlashCommandSettings.Items`: `Paragraph`, `Emoji`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4`, `NumberedList`, `BulletList`, `Checklist`, `Blockquote`, `Table`, `Link`, `Image`, `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`, `Info`, `Warning`, `Error`, `Success`, `Note`. Slash items whose extension is not loaded are dropped and also warn in the console (same message text as toolbar items). See the features reference for slash command configuration.

## Quick toolbars

- The text quick toolbar (`QuickToolbarSettings.Text`) is filtered with the toolbar map above.
- The link, image and table quick toolbars are created only when `EditorExtension.Link`, `EditorExtension.Image` or `EditorExtension.Table` is loaded. Video and audio quick toolbars come with `EditorExtension.Video` and `EditorExtension.Audio`.

## Extension dependencies

| Extension | Also load | Why |
| --- | --- | --- |
| `Checklist` | `List` | The checklist command is routed by the list plugin |
| `ValueFormat.Markdown` / `getMarkdown()` | `Markdown` | Markdown parse/serialize |
| `VersionHistory` | `VersionHistorySettings` storage | Snapshots need storage |
| `Collaboration` | `CollaborationSettings` `yjs` + `fragment` | Collaboration requires both |
| Content types in `Value` | Their extensions | Nodes/marks with no loaded extension are dropped from loaded HTML |

With `EditorExtension.Bold` only, a loaded `<table>` or `<img>` is not kept.

## Extension handles and identity

Built-in extensions are selected with `EditorExtension` values and configured through editor properties (`LinkSettings`, `TableSettings`, `KeyBindings`, ...).

Custom extensions are created in script with `ej.richtexteditorui.editorDefineExtension()` and `ej.richtexteditorui.editorDefineUIExtension()`. Each returns an opaque, frozen handle that exposes only `name`. The editor finds a handle's implementation by object identity, so:

- Create each custom handle once, at the top level of your script, never inside a function that runs repeatedly.
- Use the handle returned by the define function as-is. A copy (`Object.assign({}, handle)`, JSON round trip) is skipped with the warning `was not created with editorDefineExtension or editorDefineUIExtension`.
- One handle can be listed in many editors; each editor binds its own instance.
- To change a custom extension, call the define function again to get a new handle and create the editor again.

Custom handles are passed in the `extensions` option of a script-created editor:

```javascript
var editor = new ej.richtexteditorui.RichTextEditorUI({
    extensions: [ej.richtexteditorui.basicExtension, noteExtension]
});
editor.appendTo('#editor');
```

The view then only needs the target element:

```cshtml
<div id="editor"></div>
```

## Custom editor extensions: editorDefineExtension

`ej.richtexteditorui.editorDefineExtension(config)` adds new content types, commands, input rules and shortcuts. It validates field names and delegates to the Headless Editor's `defineExtension()`.

| Field | Description |
| --- | --- |
| `name` | Unique name (required). Must not collide with a loaded extension name (e.g. `bold`, `table`): first occurrence wins |
| `priority` | Load order relative to other extensions |
| `nodes` | `function () { return [...] }` block or inline node types |
| `marks` | `function () { return [...] }` inline marks |
| `domSpecs` | `function () { return { nodes: {...}, marks: {...} } }` maps of `{ toDOM, parseDOM }` (render to and parse from HTML) |
| `nodeViews` | `function () { return {...} }` custom renderers returning `{ dom, contentDOM }` |
| `commands` | `function () { return [...] }`, each `{ name, execute(context), canExecute?(context), meta? }` |
| `inputRules` | `function () { return [...] }`, each `{ id, pattern: RegExp, handler(context) }` |
| `keyboardShortcuts` | `function () { return { 'Mod-Shift-y': function () { return true; } } }` |
| `selectNodeOnDelete` | Headless option for node selection on delete |

Any other field (`plugins`, `defineOptions`, `addExtensions`, `serializers`, `pasteRules`, `onRegister`, `onReady`, `onDestroy`, `configure`, `addStorage`) throws `RichTextEditorUI: "<field>" is not an allowed extension field.`

### Custom block node

```cshtml
<div id="editor"></div>

<script>
    var noteExtension = ej.richtexteditorui.editorDefineExtension({
        name: 'note',
        priority: 10,
        nodes: function () {
            return [{ name: 'note', group: 'block', content: ej.richtexteditorui.NodeContent.inline().zeroOrMore() }];
        },
        domSpecs: function () {
            return {
                nodes: {
                    note: {
                        toDOM: function () { return ['div', { class: 'e-note' }, 0]; },
                        parseDOM: [{ tag: 'div.e-note' }]
                    }
                }
            };
        }
    });

    var editor = new ej.richtexteditorui.RichTextEditorUI({
        extensions: [ej.richtexteditorui.basicExtension, noteExtension],
        valueFormat: 'html',
        value: '<div class="e-note">Remember to save.</div>'
    });
    editor.appendTo('#editor');
</script>
```

Add `parseDOM` so HTML such as `<div class="e-note">` in `value` or paste is recognized as the node.

### Custom mark

```javascript
var highlightMark = ej.richtexteditorui.editorDefineExtension({
    name: 'highlight',
    marks: function () { return [{ name: 'highlight', inclusive: true }]; },
    domSpecs: function () {
        return {
            marks: { highlight: { toDOM: function () { return ['mark', 0]; }, parseDOM: [{ tag: 'mark' }] } }
        };
    }
});
```

### Command + keyboard shortcut

```javascript
var blockCounter = ej.richtexteditorui.editorDefineExtension({
    name: 'blockCounter',
    commands: function () {
        return [{
            name: 'countBlocks',
            canExecute: function (context) { return !!context.document; },
            execute: function (context) {
                console.log('Count the blocks of the document here.');
            }
        }];
    },
    keyboardShortcuts: function () {
        var scope = this;
        return {
            'Mod-Shift-y': function () {
                scope.editor.execute('countBlocks');
                return true;
            }
        };
    }
});

var editor = new ej.richtexteditorui.RichTextEditorUI({
    extensions: [ej.richtexteditorui.basicExtension, blockCounter]
});
editor.appendTo('#editor');
```

`Mod` is Ctrl on Windows/Linux and Cmd on macOS. Custom commands run from inside the extension (shortcut, input rule); the `commands()` builder holds the built-in methods (`bold()`, `table()`, `insertContent()`, ...).

### Input rule (typing pattern)

```javascript
var arrowRule = ej.richtexteditorui.editorDefineExtension({
    name: 'arrow',
    inputRules: function () {
        return [{
            id: 'arrow',
            pattern: /->$/,
            handler: function (context) {
                console.log('typed', context.match[0]);
            }
        }];
    }
});
```

### Node view

```javascript
var noteWithView = ej.richtexteditorui.editorDefineExtension({
    name: 'note',
    nodes: function () {
        return [{ name: 'note', group: 'block', content: ej.richtexteditorui.NodeContent.inline().zeroOrMore() }];
    },
    domSpecs: function () {
        return { nodes: { note: { toDOM: function () { return ['div', { class: 'e-note' }, 0]; }, parseDOM: [{ tag: 'div.e-note' }] } } };
    },
    nodeViews: function () {
        return {
            note: function () {
                var dom = document.createElement('div');
                dom.className = 'e-note-view';
                return { dom: dom, contentDOM: dom };
            }
        };
    }
});
```

## Custom UI extensions: editorDefineUIExtension

`ej.richtexteditorui.editorDefineUIExtension(config)` adds UI around the editor (status bar, panel, badge). It carries no schema or commands and never reaches the Headless Editor.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `string` | Required. Shares the name space with editor extensions |
| `defaultOptions` | object | Passed (frozen) to `create`. To use other options, define a new handle |
| `create` | `function (editor, context, options)` returning `{ destroy() }` | Required. Runs once per render, after the editor core, toolbar and extension modules exist, in list order, before `created` |
| `clipboard` | `function (editor, options)` | Optional clipboard hooks read once before the editor core is created |

Missing `name` or `create` throws ``editorDefineUIExtension: `name` and `create` are required.``

- The returned instance is `{ destroy() }`, called once when the editor is destroyed (reverse creation order).
- `context.renderTemplate(template, data, target)` renders a string template and returns a view with `update(data)` and `destroy()`. Templates left rendered are cleaned up on editor destroy.

```javascript
var wordCountBar = ej.richtexteditorui.editorDefineUIExtension({
    name: 'wordCountBar',
    defaultOptions: { template: '<span>${words} words</span>' },
    create: function (editor, context, options) {
        var bar = document.createElement('div');
        editor.element.appendChild(bar);
        var count = function () { return { words: editor.getText().split(/\s+/).filter(Boolean).length }; };
        var view = context.renderTemplate(options.template, count(), bar);
        var update = function () { view.update(count()); };
        editor.addEventListener('change', update);
        return {
            destroy: function () {
                editor.removeEventListener('change', update);
                view.destroy();
                bar.remove();
            }
        };
    }
});

var editor = new ej.richtexteditorui.RichTextEditorUI({
    extensions: [ej.richtexteditorui.basicExtension, wordCountBar]
});
editor.appendTo('#editor');
```

Inside `create` you can use the public editor API: `editor.commands()`, `editor.getHtml()`, `editor.getText()`, `editor.element`, `editor.addEventListener(...)`.

## Wiring a custom extension to the toolbar or slash menu

Toolbar and slash items are not part of an extension. Add a custom toolbar item (`{ actionId, tooltipText, prefixIcon }`) handled in `ToolbarSettings.ItemClicked`, or a custom slash item (`{ text, command, iconCss, type, description }`) handled in `SlashCommandSettings.ItemSelect`. To insert a custom node from such a handler, insert HTML that its `parseDOM` rule matches. In a script-created editor the same settings are passed as `toolbarSettings` and `slashCommandSettings` options:

```cshtml
<div id="editor"></div>

<script>
    var NOTE_HTML = '<div class="e-note">New note</div>';

    var noteExtension = ej.richtexteditorui.editorDefineExtension({
        name: 'note',
        nodes: function () {
            return [{ name: 'note', group: 'block', content: ej.richtexteditorui.NodeContent.inline().zeroOrMore() }];
        },
        domSpecs: function () {
            return { nodes: { note: { toDOM: function () { return ['div', { class: 'e-note' }, 0]; }, parseDOM: [{ tag: 'div.e-note' }] } } };
        }
    });

    var editor = new ej.richtexteditorui.RichTextEditorUI({
        extensions: [ej.richtexteditorui.basicExtension, ej.richtexteditorui.slashCommandExtension, noteExtension],
        toolbarSettings: {
            items: ['Bold', 'Italic', '|', { actionId: 'insertNote', tooltipText: 'Insert note', text: 'Note' }],
            itemClicked: function (args) {
                if (args.item && args.item.id && args.item.id.indexOf('insertNote') > -1) {
                    editor.commands().insertContent().content(NOTE_HTML).apply();
                }
            }
        },
        slashCommandSettings: {
            items: ['Paragraph', 'Heading 1', 'BulletList',
                { text: 'Note', command: 'note', iconCss: 'e-icons e-note', type: 'Custom', description: 'Insert a note block' }],
            itemSelect: function (args) {
                if (args.itemData.command === 'note') {
                    editor.commands().insertContent().content(NOTE_HTML).apply();
                }
            }
        }
    });
    editor.appendTo('#editor');
</script>
```

## Raw Headless Editor extension definitions

A definition created with the Headless Editor's own `defineExtension()` (an object with a `config`) can be listed in the `extensions` array of a script-created editor as is. The editor passes it to the Headless Editor unchanged and unchecked, so it may use the full headless `ExtensionConfig` (for example `plugins`), which `editorDefineExtension()` rejects.

- `@syncfusion/ej2-headless-editor` is installed as a dependency of the editor.
- `editorDefineExtension()` validates fields and gives a clone-safe handle; use it for your own extensions unless you need the full headless config.
- An object with `kind: 'ui'` that was not made by `editorDefineUIExtension()` is skipped with `UI extension "<name>" was ignored because it was not created with editorDefineUIExtension.`

## Headless Editor architecture

The editor has two layers:

| Layer | Package | Provides |
| --- | --- | --- |
| Headless Editor | `@syncfusion/ej2-headless-editor` | Document model, node/mark schema, JSON/HTML/Markdown conversion, commands, input rules, keyboard handling, undo/redo, paste pipeline, search engine, Yjs, comment/track-changes/version storage |
| Modern Rich Text Editor | `@syncfusion/ej2-richtexteditor-ui` (MVC: `Syncfusion.AspNetMvc.RichTextEditorUI`) | Toolbar, quick toolbars, slash menu, dialogs, sidebar panels, themes, localization |

The Headless Editor is installed with the Modern Rich Text Editor, so you don't add it yourself. Each built-in extension pairs a Headless Editor extension with its toolbar items, dialogs and settings. `InteractionSettings`, `UndoRedoSteps`, `UndoRedoTimer` and the collaboration, comment, track changes and version history settings are passed to the Headless Editor at creation. Commands from `commands()` and from the UI go through the Headless Editor and raise `BeforeCommandExecute` and `CommandExecuted`.

| Use | When you want |
| --- | --- |
| Modern Rich Text Editor | A ready-made editor with toolbar, dialogs, themes and accessibility |
| Headless Editor | To build your own editing UI from scratch, with full control over the markup and styles |

## Common use cases

| Use case | Extensions | Toolbar items |
| --- | --- | --- |
| Minimal comment box | default (omit) | `Bold`, `Italic`, `Link` or `ToolbarSettings(e => e.Enable(false))` |
| Bold/italic only (strict) | `Bold`, `Italic` | `Bold`, `Italic` |
| Blog editor | `Basic`, `Image`, `Video`, `Table`, `CodeBlock`, `SlashCommand` | add `Image`, `Video`, `Table`, `CodeBlock` |
| Notes app with checklists | `Basic`, `Checklist`, `Callout`, `SlashCommand` | add `Checklist`, `Callout` (`List` is in Basic) |
| Markdown in/out | `Basic`, `Markdown` + `ValueFormat(ValueFormat.Markdown)` | default |
| Character limit | `Basic`, `Counter` + `CounterSettings` `characters = { enable = true, limit = 500 }` | none |
| Document review | `Standard`, `Comments`, `TrackChanges` | `AddComment`, `ViewComments`, `TrackChanges` |
| Everything | `Standard` | list every item you want |
| Custom block type | `Basic` + `editorDefineExtension({...})` defined once in script | custom `actionId` item |
| Status bar / side widget | `Basic` + `editorDefineUIExtension({...})` | none |

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Toolbar / quick toolbar / slash item missing; console: `toolbar item "X" was ignored because the "Y" extension is not loaded` | Load the extension mapped to `Y` (tables above) |
| `commands().table()...apply()` or a `ui.*` getter does nothing / is `undefined` | Owning extension not loaded |
| `TableSettings` (or any feature settings) has no effect | Settings are read only when their extension is loaded |
| Changing `Extensions` after render does nothing | Read once when the editor is created. Render the editor again |
| Checklist button does nothing | Load `EditorExtension.List` with `EditorExtension.Checklist` (the Basic preset includes it) |
| Loaded HTML loses tables/images/colors | Their extensions are not loaded; their nodes are dropped |
| Custom extension silently ignored | Its `name` duplicates an earlier one (first wins), or the handle was cloned/recreated |
| Console: `extension "X" was ignored because it was not created with editorDefineExtension or editorDefineUIExtension` | Pass the handle returned by the define function, not a plain object or a copy |
| Error `"<field>" is not an allowed extension field` | Allowed fields: `name`, `priority`, `nodes`, `marks`, `inputRules`, `domSpecs`, `nodeViews`, `keyboardShortcuts`, `commands`, `selectNodeOnDelete`; use a raw headless definition for others |
| Error ``editorDefineUIExtension: `name` and `create` are required.`` | Provide both |
| Console: `` `extensions` is empty and `basicExtension` is not loaded `` | Set `Extensions` to `EditorExtension.Basic`, a preset or your list explicitly |
| `VersionHistory` button shows but does nothing | Load `EditorExtension.VersionHistory` and set `VersionHistorySettings.Storage` at initial render in the helper with `JRaw` (not in `Created`) |
| Custom node HTML not recognized on load/paste | Add `parseDOM` to its `domSpecs` entry |
| Need to change a built-in extension's behavior | Configure it through editor properties (`KeyBindings`, `LinkSettings`, ...) |
