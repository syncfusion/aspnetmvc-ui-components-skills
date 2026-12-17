# Editor Configuration: Interaction, Undo/Redo, Dialogs, Sidebar, Keyboard, Accessibility, Globalization

Editor-wide behavior settings of the ASP.NET MVC Modern Rich Text Editor (`Html.EJS().RichTextEditorUI`): typing behavior, history, where dialogs and the sidebar render, keyboard shortcuts, accessibility, localization and right-to-left layout.

## Table of Contents
- [Interaction Settings](#interaction-settings)
- [Undo and Redo](#undo-and-redo)
- [Dialog Settings](#dialog-settings)
- [Sidebar Settings](#sidebar-settings)
- [Keyboard Shortcuts (KeyBindings)](#keyboard-shortcuts-keybindings)
- [BeforeKeyAction (Enter, Backspace, Delete)](#beforekeyaction-enter-backspace-delete)
- [Accessibility](#accessibility)
- [Localization (Locale, L10n.load)](#localization-locale-l10nload)
- [Right-to-Left (EnableRtl)](#right-to-left-enablertl)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view for enums such as `EditorExtension`, `ModalMode` and `SidebarMode`. Samples assume the package, theme, namespace and script manager from `getting-started.md`. Client code gets the instance with `document.getElementById('editor').ej2_instances[0]`.

---

## Interaction Settings

`InteractionSettings` changes editing behavior only, never the saved content format. No extension required.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `EnableAutoFormat` | `bool` | `true` | Markdown-style typing shortcuts at the start of a block become formatting: `# ` / `## ` heading, `> ` quote, `- ` bulleted list, `1. ` numbered list, three backticks code block |
| `EnableTabKeyIndent` | `bool` | `true` | Tab at the start of a supported block indents it, Shift+Tab outdents, Tab mid-block inserts tab spacing. `false`: Tab moves focus out of the editor |

```cshtml
@* Plain-typing editor: keep "# " and "- " as literal text, let Tab move focus (form-friendly). *@
@Html.EJS().RichTextEditorUI("editor")
    .InteractionSettings(e => { e.EnableAutoFormat(false); e.EnableTabKeyIndent(false); })
    .Render()
```

Notes:
- With `EnableTabKeyIndent(false)`, Tab at the start of a list item still nests the item, because list indentation uses the `indents` / `outdents` key bindings. To stop that, clear them with `KeyBindings` (`indents = ""`, `outdents = ""`).
- Auto-format runs as the `autoFormat` command (`args.value.rule`), so a single rule can be cancelled in `BeforeCommandExecute`.
- Changing `interactionSettings` at runtime makes the editor rebuild: content is kept but the undo history restarts. Avoid toggling it often.

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.interactionSettings = { enableAutoFormat: true, enableTabKeyIndent: false };
```

---

## Undo and Redo

Undo/redo is always on; no extension is needed. The `Undo` and `Redo` toolbar items are part of the default toolbar.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `UndoRedoSteps` | `int` | `30` | Maximum undo steps kept. The history can briefly exceed the limit; old entries are dropped once a 20-entry overflow is reached |
| `UndoRedoTimer` | `int` | `300` | Milliseconds within which compatible adjacent changes are merged into one undo step. Larger value = coarser steps |

| Action | Toolbar item | Default key (`KeyBindings` key) | Command builder |
| --- | --- | --- | --- |
| Undo | `Undo` | Ctrl+Z (`undo`); Cmd+Z on macOS | `commands().undo().apply()` |
| Redo | `Redo` | Ctrl+Shift+Z (`redo`); Ctrl+Y also works by default (see [headless defaults](#additional-default-keys-from-the-headless-editor)) | `commands().redo().apply()` |

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Undo", "Redo", "|", "Bold", "Italic" };
    ViewBag.keyBindings = new { redo = "ctrl+y" };
}

<button id="undoBtn">Undo</button>
<button id="redoBtn">Redo</button>

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .UndoRedoSteps(50)
    .UndoRedoTimer(500)
    .KeyBindings(ViewBag.keyBindings)
    .Render()

<script>
    var editor = document.getElementById('editor').ej2_instances[0];
    document.getElementById('undoBtn').addEventListener('click', function () { editor.commands().undo().apply(); });
    document.getElementById('redoBtn').addEventListener('click', function () { editor.commands().redo().apply(); });
</script>
```

Notes:
- `UndoRedoSteps` and `UndoRedoTimer` are read when the editor renders. To change them, render the editor again.
- `apply()` returns `Promise<CommandExecutedEventArgs>`; `status` is `'noop'` when there is nothing to undo.
- Undo / redo raise `BeforeCommandExecute` / `CommandExecuted` with `command: 'undo' | 'redo'`.

---

## Dialog Settings

The editor opens dialogs for links, images, video, audio, tables, table properties, find and replace, paste options and version history. `DialogSettings` controls where they render. Settings are read each time a dialog opens, so runtime changes apply to the next opening.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Target` | `string \| HTMLElement \| null` | `null` | Host of the dialog. `null`: inside the editor. `'body'`: on `document.body`, centered in the viewport. Any CSS selector or element; an unresolved selector falls back to the editor |
| `ModalMode` | `ModalMode` (`Auto`, `Modal`, `NonModal`) | `Auto` | `Auto`: modal on mobile, non-modal on desktop. `Modal`: always modal with overlay. `NonModal`: never modal |
| `ZIndex` | `int` | `1005` | Dialog stacking order; the modal overlay is one level below |

`Target` is honored when the dialog opens non-modal (`NonModal`, or `Auto` on desktop). A modal dialog is mounted on `document.body`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@* Editor inside a small scrolling card: render dialogs on <body> so they are not clipped. *@
<div style="height: 300px; overflow: auto;">
    @Html.EJS().RichTextEditorUI("editor")
        .Extensions(new EditorExtension[] { EditorExtension.Standard })
        .DialogSettings(e => { e.Target("body"); e.ModalMode(ModalMode.Modal); e.ZIndex(2000); })
        .BeforeDialogOpen("onBeforeDialogOpen")
        .Render()
</div>

<script>
    var userCanUpload = false;

    function onBeforeDialogOpen(args) {
        if (args.source === 'Image' && !userCanUpload) {
            args.cancel = true;
        }
    }
</script>
```

### Dialog events

| Event | Args | Notes |
| --- | --- | --- |
| `BeforeDialogOpen` | `BeforeDialogOpenEventArgs` (ej2 `BeforeOpenEventArgs` + `source`) | `args.cancel = true` keeps it closed |
| `BeforeDialogClose` | `BeforeDialogCloseEventArgs` (ej2 `BeforeCloseEventArgs` + `source`) | `args.cancel = true` keeps it open |

`args.source` values: `'Link'`, `'Image'`, `'Video'`, `'Audio'`, `'Table'`, `'TableProperties'`, `'FindReplace'`, `'PasteCleanup'`, `'VersionHistory'`.

### Close a dialog from code

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.closeDialog(ej.richtexteditorui.DialogType.InsertLink);
```

`DialogType` values: `InsertLink`, `InsertImage`, `InsertAudio`, `InsertVideo`, `InsertTable`. Other dialogs (find and replace, paste prompt, version history) are closed by the user or by their own feature APIs.

---

## Sidebar Settings

The sidebar is a panel host beside the content, created by features that open panels: Comments (`EditorExtension.Comments`, panel id `'comments'`), Track Changes (`EditorExtension.TrackChanges`, `'trackChanges'`), Version History (`EditorExtension.VersionHistory`, `'versionHistory'`) and AI Assist (`EditorExtension.AiAssist`, `'aiAssist'`). Only one panel is visible at a time; the header shows the panel title, a view menu (Sidebar / Floating) and a close button. The sidebar needs no extension or toolbar item of its own.

Comments, Track Changes, Version History and Collaboration are not part of `EditorExtension.Standard`; AI Assist is.

`SidebarSettings`:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Position` | `'Left' \| 'Right'` | `'Right'` | Physical side; `'Right'` stays right in RTL |
| `Type` | `SidebarMode` (`Push`, `Over`, `Floating`, `Auto`) | `Push` | Layout (see below) |
| `IsOpen` | `bool` | `false` | Open the sidebar when the first panel is added |
| `Width` | `string \| number` | `'360px'` | Sidebar width |
| `MinHeight` | `string \| number` | `'360px'` | Minimum content height of an auto-height editor while the sidebar is open |
| `ZIndex` | `string \| number` | `1000` | Stacking order; applies when the sidebar overlaps the content (`Over`) |
| `DockBreakpoint` | `string \| number` | `'960px'` | `Auto` only: editor width at or above which the sidebar docks (`Push`) |
| `OverlayBreakpoint` | `string \| number` | `'600px'` | `Auto` only: editor width at or above which it is a drawer over the content (`Over`); below it, the drawer keeps the configured width |

| `Type` | Layout |
| --- | --- |
| `Push` | Docked beside the content; the content narrows |
| `Over` | Drawer over the content edge with a shadow; content does not reflow |
| `Floating` | Card floating over the content, inset, rounded with shadow |
| `Auto` | Chosen from the editor's (not the window's) width using the breakpoints. Events keep reporting `'Auto'` |

### Sidebar events

| Event | Args | Fields |
| --- | --- | --- |
| `BeforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | `panelId`, `mode`, `cancel` |
| `BeforeSidebarClose` | `BeforeSidebarCloseEventArgs` | `panelId`, `mode`, `cancel` |

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.commentSettingsUser = new { id = "u1", name = "Alex" };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "AddComment", "ViewComments" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Comments })
    .CommentSettings(e => e.User(ViewBag.commentSettingsUser))
    .SidebarSettings(e => { e.Position("Right"); e.Type(SidebarMode.Auto); e.Width("320px"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .BeforeSidebarOpen("onBeforeSidebarOpen")
    .Render()

<script>
    function onBeforeSidebarOpen(args) {
        console.log("Opening " + args.panelId + " in " + args.mode + " layout");
        // e.g. block the comments panel on small screens:
        if (args.panelId === 'comments' && window.innerWidth < 480) {
            args.cancel = true;
        }
    }
</script>
```

To open/close specific panels from code, use the feature APIs (for example `editor.ui.trackChanges.showChangesPanel()`, `editor.ui.versionHistory.showPanel()`); see the collaboration reference.

---

## Keyboard Shortcuts (KeyBindings)

`KeyBindings` is a component-level property only; it is not part of `ToolbarSettings` or any other settings object.

- Pass an object whose property names are the action keys and whose values are key strings, declared in the view: `ViewBag.keyBindings = new { bold = "alt+b", redo = "ctrl+y" };`.
- Format: keys joined by `+`, case-insensitive: `'ctrl+shift+k'`, `'alt+b'`, `'tab'`. Modifiers: `ctrl`, `alt`, `shift`, `cmd` / `meta`.
- macOS: `ctrl` is mapped to Cmd automatically; no separate Mac bindings.
- Only the actions you set change; other defaults stay.
- `""` removes a shortcut.
- A shortcut works only when its feature's extension is loaded (for example `table` needs `EditorExtension.Table`).
- Read when the editor renders; set it up front.
- Action keys that contain a hyphen (`clear-format`, `code-block`, `ordered-list`, `source-code`, ...) cannot be C# anonymous-object member names. Build a `Dictionary<string, object>` in the view for them (not covered by a published sample).

### Default shortcuts (all valid `KeyBindings` keys)

| `KeyBindings` key | Default (Windows/Linux) | Action | Extension needed |
| --- | --- | --- | --- |
| `toolbar-focus` | Alt+F10 | Move focus to the toolbar | none |
| `undo` | Ctrl+Z | Undo | none |
| `redo` | Ctrl+Shift+Z | Redo | none |
| `bold` | Ctrl+B | Bold | `EditorExtension.Bold` (basic) |
| `italic` | Ctrl+I | Italic | `EditorExtension.Italic` (basic) |
| `underline` | Ctrl+U | Underline | `EditorExtension.Underline` (basic) |
| `strikethrough` | Ctrl+Shift+S | Strikethrough | `EditorExtension.StrikeThrough` (basic) |
| `subscript` | Ctrl+= | Subscript | `EditorExtension.Subscript` |
| `superscript` | Ctrl+Shift+= | Superscript | `EditorExtension.Superscript` |
| `inlinecode` | Ctrl+E | Inline code | `EditorExtension.InlineCode` (basic) |
| `uppercase` | Ctrl+Shift+U | Uppercase | `EditorExtension.ToUpperCase` |
| `lowercase` | Ctrl+Shift+L | Lowercase | `EditorExtension.ToLowerCase` |
| `clear-format` | Ctrl+Shift+R | Clear formatting | `EditorExtension.ClearFormat` |
| `ordered-list` | Ctrl+Shift+O | Numbered list | `EditorExtension.List` (basic) |
| `unordered-list` | Ctrl+Alt+O | Bulleted list | `EditorExtension.List` (basic) |
| `checklist` | Ctrl+Shift+7 | Checklist | `EditorExtension.Checklist` |
| `indents` | Tab | Indent | list / `EditorExtension.IndentOutdent` |
| `outdents` | Shift+Tab | Outdent | list / `EditorExtension.IndentOutdent` |
| `code-block` | Ctrl+Shift+B | Code block | `EditorExtension.CodeBlock` |
| `link` | Ctrl+K | Insert / edit link | `EditorExtension.Link` (basic) |
| `image` | Ctrl+Shift+I | Insert image | `EditorExtension.Image` |
| `video` | Ctrl+Alt+V | Insert video | `EditorExtension.Video` |
| `audio` | Ctrl+Shift+A | Insert audio | `EditorExtension.Audio` |
| `table` | Ctrl+Shift+E | Insert table | `EditorExtension.Table` |
| `comment` | Ctrl+Alt+M | Add comment | `EditorExtension.Comments` |
| `track-changes` | Ctrl+Shift+Y | Toggle track changes | `EditorExtension.TrackChanges` |
| `source-code` | Ctrl+Shift+H | Source code view | `EditorExtension.SourceCode` |
| `full-screen` | Ctrl+Shift+F | Full screen | `EditorExtension.FullScreen` |
| `find` | Ctrl+F | Find | `EditorExtension.FindReplace` |
| `replace` | Ctrl+H | Find and replace | `EditorExtension.FindReplace` |

The `EditorExtension` member names for individual extensions follow the extension names (see `extensions.md` for the exact list).

### Fixed keys (not configurable through KeyBindings)

| Keys | Action |
| --- | --- |
| Esc | Leave full screen; close dialogs and popups |
| Ctrl+Shift+V | Paste as plain text (with `EditorExtension.PasteCleanup`) |
| Alt+Shift+C / Alt+Shift+V | Copy / apply formatting (format painter) |
| Alt+C / Alt+W / Alt+L | Match case / whole word / find in selection (inside the find dialog) |
| Enter / Shift+Enter, Up / Down | Next / previous match (inside the find dialog) |

### Additional default keys from the headless editor

The underlying headless editor registers its own default keys for some actions. They are active in addition to the defaults above until you set that action in `KeyBindings`, which removes the headless key:

| Action | Extra default key |
| --- | --- |
| `redo` | Ctrl+Y |
| `strikethrough` | Ctrl+Shift+X |
| `subscript` | Ctrl+, |
| `superscript` | Ctrl+. |
| `clear-format` | Ctrl+\ |
| `code-block` | Ctrl+Alt+C |
| `inlinecode` | Ctrl+` |
| `unordered-list` / `ordered-list` | Ctrl+Shift+8 / Ctrl+Shift+9 |

### Change and remove shortcuts

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .KeyBindings(ViewBag.keyBindings)
    .Render()
```

```csharp
// bold/redo/link are changed; strikethrough, find and replace are removed with "".
ViewBag.keyBindings = new
{
    bold = "alt+b",
    redo = "ctrl+y",
    link = "ctrl+shift+k",
    strikethrough = "",   // also removes the headless Ctrl+Shift+X
    find = "",            // let the browser's Ctrl+F work
    replace = ""
};
```

Toolbar tooltips show each item's current shortcut.

Duplicate bindings: if two formatting / insert actions resolve to the same key (for example `bold = "ctrl+i"` while `italic` keeps Ctrl+I), the editor throws `Duplicate editor key binding detected for "<action>"`. When you move a key, move or clear the action that already owns it.

### Intercept shortcut commands

Shortcut-triggered commands go through `BeforeCommandExecute` with `args.source === 'keyboard'`:

```cshtml
@Html.EJS().RichTextEditorUI("editor").BeforeCommandExecute("onBeforeCommandExecute").Render()

<script>
    function onBeforeCommandExecute(args) {
        if (args.source === 'keyboard' && args.command === 'underline') {
            args.cancel = true;   // allow underline from the toolbar only
        }
    }
</script>
```

---

## BeforeKeyAction (Enter, Backspace, Delete)

`BeforeKeyAction` fires before the editor handles Enter, Backspace or Delete. Set `cancel = true` to block the editor's handling.

| Field | Type |
| --- | --- |
| `name` | `'beforeKeyAction'` |
| `key` | `'Enter' \| 'Backspace' \| 'Delete'` |
| `originalEvent` | `KeyboardEvent` |
| `cancel` | `boolean` |

```cshtml
@* Single-line editor: Enter submits instead of creating a new paragraph. *@
@Html.EJS().RichTextEditorUI("editor").BeforeKeyAction("onBeforeKeyAction").Render()

<script>
    function onBeforeKeyAction(args) {
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            args.cancel = true;
            document.getElementById('titleForm').submit();
        }
    }
</script>
```

---

## Accessibility

Built in:
- The host element gets `role="application"` and a default `aria-label` of "Rich Text Editor".
- Toolbar items have accessible names from their localized tooltips; toggle items report pressed state.
- Dialogs have the dialog role and a label. Checklist checkboxes report checked state.
- Live regions announce results (for example find-and-replace match counts).
- Keyboard: Alt+F10 moves focus to the toolbar; dialogs, dropdowns, quick toolbars, slash menu, emoji picker and sidebar panels work with arrow keys, Tab, Enter and Esc. The version-history list supports arrows, Home, End, Enter, F2 (rename), Delete and Shift+F10 (menu).

Give each editor a meaningful accessible name with `HtmlAttributes` (applied to the host element):

```cshtml
@{
    ViewBag.htmlAttributes = new Dictionary<string, object> { { "aria-label", "Article body" } };
}

@Html.EJS().RichTextEditorUI("editor").HtmlAttributes(ViewBag.htmlAttributes).Placeholder("Write the article body").Render()
```

Checklist for accessible apps:
- Provide `aria-label` (or a visible label plus `aria-labelledby`) per editor, especially with several editors on a page.
- Keep `EnableTabKeyIndent` `true` only when users expect Tab to indent; in forms where Tab must move focus, set it to `false` (see [Interaction Settings](#interaction-settings)).
- Ask authors to fill image alternative text (the `AltText` item of the image quick toolbar).
- Keep the `toolbar-focus` shortcut (Alt+F10) unless you provide another way to reach the toolbar.

---

## Localization (Locale, L10n.load)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Locale` | `string` | `'en-US'` | Culture used for toolbar tooltips, dialog labels, buttons and messages. Can change at runtime (toolbar and quick toolbars update) |

Load translations with `ej.base.L10n.load` under the namespace key `'richtexteditor-ui'`, then set `Locale`. Untranslated keys fall back to English.

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Undo", "Redo", "|", "Bold", "Italic", "Underline", "Strikethrough" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Locale("de-DE")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    ej.base.L10n.load({
        'de-DE': {
            'richtexteditor-ui': {
                undo: 'Rückgängig',
                redo: 'Wiederholen',
                bold: 'Fett',
                italic: 'Kursiv',
                underline: 'Unterstrichen',
                strikethrough: 'Durchgestrichen',
                dialogInsert: 'Einfügen',
                dialogCancel: 'Abbrechen',
                countWords: 'Wörter',
                countCharacters: 'Zeichen'
            }
        }
    });
</script>
```

### Where the keys are defined

- The full list of keys and their English text is in the Syncfusion `ej2-locale` repository under `richtexteditor-ui`.
- Slash command, mention and table strings use the same `'richtexteditor-ui'` namespace.
- The emoji picker uses its own namespace, `'emojipicker'`.

Representative key groups:

| Area | Keys |
| --- | --- |
| Toolbar | `undo`, `redo`, `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `uppercase`, `lowercase`, `horizontalline`, `inlineCode`, `formats`, `fontSize`, `lineHeight`, `fontColor`, `backgroundColor`, `fontName`, `bulletList`, `numberedList`, `checklist`, `alignment`, `blockquote`, `codeBlock`, `callout`, `link`, `image`, `table`, `clearFormat`, `formatPainter`, `indent`, `outdent`, `sourceCode`, `print`, `import`, `export`, `fullScreen`, `exitFullScreen`, `findReplace`, `emojiPicker` |
| Headings / blocks | `heading1`-`heading4`, `paragraph`, `collapsible`, `calloutInfo`, `calloutSuccess`, `calloutWarning`, `calloutError`, `calloutNote` |
| Dialog buttons | `dialogInsert`, `dialogCancel`, `dialogUpdate` |
| Links | `linkWebUrl`, `linkText`, `linkTooltipLabel`, `linkHeader`, `linkOpenInNewWindow`, `openLink`, `editLink`, `removeLink`, `copyLink`, `protocolNotAllowed` |
| Images / media | `insertImage`, `replaceImage`, `altText`, `imageCaption`, `imageUploadMessage`, `browse`, `insertVideo`, `insertAudio` |
| Tables | `insertTable`, `tableRows`, `tableColumns`, `tableProperties`, `tableCellProperties`, `delete` |
| Import / export | `importWord`, `importHTML`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHTML`, `exportMarkdown`, `serviceUrlMissingImport`, `serviceUrlMissingExport` |
| Paste | `pasteCleanupPrompt`, `pasteCleanupPromptMessage`, `pasteCleanupKeepFormat`, `pasteCleanupCleanFormat`, `pasteCleanupPlainText`, `pasteCleanupOk`, `pasteCleanupCancel` |
| Counter / resize | `countWords`, `countCharacters`, `resizeHandle` |
| Find and replace | `findReplaceFindLabel`, `findReplaceFindPlaceholder`, `findReplaceReplaceLabel`, `findReplaceMatchCase`, `findReplaceWholeWord`, `findReplaceInSelection`, `findReplaceReplace`, `findReplaceReplaceAll`, `findReplaceNoResults`, `findReplaceMatchPosition` |
| Sidebar | `sidebar`, `sidebarClose`, `sidebarView`, `sidebarViewSidebar`, `sidebarViewFloating` |
| Comments / track changes / versions / AI | `comments`, `addComment`, `commentPlaceholder`, ...; `trackChanges`, `acceptAllChanges`, ...; `versionHistory`, `versionSave`, ...; `aiAssist`, `aiPromptPlaceholder`, ... |
| Slash menu items (each has a `Text` and a `Description` key) | `slashCommandItem<Name>Text` / `slashCommandItem<Name>Description` for `HeadingOne`-`HeadingFour`, `Paragraph`, `CollapsibleParagraph`, `CollapsibleHeadingOne`-`CollapsibleHeadingFour`, `Blockquote`, `CalloutInfo`, `CalloutWarning`, `CalloutError`, `CalloutSuccess`, `CalloutNote`, `OrderedList`, `UnorderedList`, `Checklist`, `Code`, `Table`, `Link`, `Image`; emoji entry: `slashEmoji`, `slashEmojiDescription`; also `mentionNoRecords` |
| Emoji / mention | `emojiPickerTooltip`, `specialCharacters`, `emojiSuggestions`, `emojiNoResults`, `mentionAriaLabel` (contains `{0}`), `mentionPopupLabel` |
| Lists / line height / quote | `numberFormatList`, `bulletFormatList`, `quote`, `lineHeightDefault` |
| Collapsible | `collapsibleParagraph`, `collapsibleHeading1`-`collapsibleHeading4` |
| Code block | `codeBlockCopiedToClipboard`, `codeBlockCopyFailed` |
| Link dialog / quick toolbar | `linkurl`, `textPlaceholder`, `protocolHttp`, `protocolHttps`, `protocolMailto`, `protocolTel`, `quickToolbarOpenLink`, `quickToolbarCopyLink`, `quickToolbarEditLink`, `quickToolbarRemoveLink`, `linkCopiedToClipboard`, `linkCopyFailed` |
| Image | `imageDeviceUploadMessage`, `alternativeText`, `wrapText`, `changeSize`, `imageWidth`, `imageHeight` |
| Video / audio | `videoCaption`, `videoChangeSize`, `videoPlaybackSettings`, `videoControls`, `videoAutoplay`, `videoLoop`, `videoMuted`; `audioCaption`, `audioPlaybackSettings`, `audioAutoplay`, `audioLoop`, `audioMuted` |
| Table toolbar / properties | `header`, `tableColumnHeader`, `headerRow`, `headerColumn`, `tableCellVerticalAlign`, `tableCellHorizontalAlign`, `tableWidth`, `tableBackgroundColor`, `cellPadding`, `cellSpacing`, `tableBorderLabel`, `tableBorderWidth`, `tableBorderStyle`, `tableBorderColor`, `tableSelectStyle`, `mixedValues`, `tableStyles`, `tableStylesDashedBorders`, `tableStylesAlternateRows` |
| Table merge / split | `tableMergeCells`, `mergeCellUp`, `mergeCellRight`, `mergeCellDown`, `mergeCellLeft`, `horizontalSplit`, `verticalSplit` |
| Table cell properties | `cellPropsWidth`, `cellPropsHeight`, `cellPropsPadding`, `cellPropsBackground`, `cellPropsHorizontalAlign`, `cellPropsVerticalAlign`, `cellPropsBorder`, `cellPropsBorderWidth`, `cellPropsBorderStyle`, `cellPropsBorderColor`, `cellPropsMixed`, `cellPropsSelectStyle`, `cellPropsAuto`, `cellPropsAlignTop`, `cellPropsAlignMiddle`, `cellPropsAlignBottom` |
| Import / export messages | `htmlImportUnsupportedExtension`, `htmlImportEmptyContent`, `htmlImportReadFailed`, `htmlImportUnavailable`, `htmlExportUnavailable`, `markdownImportUnsupportedExtension`, `markdownImportEmptyContent`, `markdownImportReadFailed`, `markdownImportUnavailable`, `markdownExportUnavailable` |
| Source code | `sourceCodeJsonAriaLabel`, `sourceCodeHtmlAriaLabel`, `sourceCodeMarkdownAriaLabel`, `sourceCodeJsonSyntaxError` (`{0}` line, `{1}` column, `{2}` message), `sourceCodeInvalid` (`{0}`), `sourceCodeContentRemoved` |
| Find and replace (additional) | `findReplaceReplacePlaceholder`, `findReplaceFind`, `findReplacePrevious`, `findReplaceNext`, `findReplaceCounter` (`{0}` of `{1}`), `findReplaceMatchesFound`, `findReplaceOneMatchFound`, `findReplaceNoMatches`, `findReplaceReplaced`, `findReplaceReplacedOne` |
| Track changes | `trackChangesToggle`, `discardAllChanges`, `acceptSelectedChanges`, `discardSelectedChanges`, `viewChanges`, `changesPanelTitle` (`{0}`), `noPendingChanges`, `acceptChange`, `discardChange`, `trackChangesMoreOptions` |
| Collaboration | `collaborators`, `collaboratorUnnamed`, `collaboratorsOverflow` (`{0}`) |

Some keys contain placeholders such as `{0}` (for example `lineHeightCustom`, `findReplaceMatchPosition`); keep them in translations.

---

## Right-to-Left (EnableRtl)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `EnableRtl` | `bool` | `false` | Flips the editor layout, toolbar and content direction for Arabic, Hebrew, etc. Can change at runtime |

```cshtml
@Html.EJS().RichTextEditorUI("editor").EnableRtl(true).Locale("ar").Render()
```

`SidebarSettings` `Position` is physical: `'Right'` stays on the right in RTL. Load the `'ar'` translations with `ej.base.L10n.load` as shown above; `Locale("ar")` alone does not translate anything.

---

## Common Use Cases

- **Comment box inside a form**: `.InteractionSettings(e => { e.EnableAutoFormat(false); e.EnableTabKeyIndent(false); })` so Tab moves to the next field and `# ` stays literal.
- **Word-like shortcuts**: `ViewBag.keyBindings = new { redo = "ctrl+y" }` (ensure no other action already uses the key).
- **Browser find instead of editor find**: `ViewBag.keyBindings = new { find = "", replace = "" }` or don't load `EditorExtension.FindReplace`.
- **Editor inside a modal / scroll container**: `.DialogSettings(e => { e.Target("body"); e.ZIndex(3000); })` with a `ZIndex` above your modal's.
- **Always-modal dialogs on desktop**: `.DialogSettings(e => e.ModalMode(ModalMode.Modal))`.
- **Restrict media insertion by role**: cancel `BeforeDialogOpen` when `args.source` is `'Image'`, `'Video'` or `'Audio'`, and hide those toolbar items.
- **Responsive comments panel**: `.SidebarSettings(e => { e.Type(SidebarMode.Auto); e.DockBreakpoint("1100px"); })`.
- **Coarser undo**: `.UndoRedoTimer(1000)`; **longer history**: `.UndoRedoSteps(100)`.
- **Multi-language app**: call `ej.base.L10n.load` for every culture at startup, switch `Locale` from the server, or assign `editor.locale` on the client (runtime change is supported).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `KeyBindings` placed inside `ToolbarSettings` has no effect | `KeyBindings` is a component-level property |
| Error `Duplicate editor key binding detected` | Two actions share one key; move or clear (`""`) the other action |
| A shortcut does nothing | Its extension is not loaded, the editor is read-only/disabled, or focus is outside the editor |
| Ctrl+Y still redoes after setting `undo` only | Headless default Ctrl+Y belongs to `redo`; set `redo` in `KeyBindings` to remove it |
| Tab still nests list items with `EnableTabKeyIndent(false)` | Lists use `indents` / `outdents`; clear them in `KeyBindings` |
| Undo history lost after changing `interactionSettings` | Expected: the editor rebuilds on that change |
| Changing `UndoRedoSteps` / `UndoRedoTimer` / `KeyBindings` at runtime does nothing | Read at render; set them in the helper |
| Dialog clipped inside a small editor | `DialogSettings` `Target("body")` (non-modal) or `ModalMode(ModalMode.Modal)` |
| `Target` ignored | The dialog is modal (`Modal`, or `Auto` on mobile); modal dialogs mount on `body` |
| `closeDialog()` does not close find/replace | Only `DialogType` insert dialogs are closed this way |
| Sidebar never appears | No feature that opens a panel is loaded (comments, track changes, version history, AI Assist) |
| Translations do not show | Use the `'richtexteditor-ui'` namespace (not `'richtexteditor'`); call `ej.base.L10n.load` before the editor renders; `Locale` must match the culture key exactly |
| Emoji picker stays English | It uses the `'emojipicker'` namespace |
