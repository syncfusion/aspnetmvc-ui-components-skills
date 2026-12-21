---
name: syncfusion-aspnetmvc-modern-rich-text-editor
description: Implement the Syncfusion ASP.NET MVC Modern Rich Text Editor (Html.EJS().RichTextEditorUI) for WYSIWYG rich content editing. Use this skill for editor setup with the Syncfusion.AspNetMvc.RichTextEditorUI package, the Extensions property (Basic and Standard presets, individual extensions), toolbar and quick toolbar configuration, custom toolbar items, inline and block formatting, fonts and colors, lists and checklists, tables, hyperlinks, images, video and audio with upload endpoints, slash commands, emoji picker and mentions, collapsible sections, find and replace, print, source code view, import and export, AI Assist, comments, track changes, version history, real-time collaboration, keyboard shortcuts, paste cleanup, localization, editor events, and command-based programmatic control in ASP.NET MVC applications.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "File Viewers & Editors"
---

> 📌 **Agent Notice:** The `📄 **Read:**` links in the Documentation and Navigation Guide below are reference pointers for passive file reading only. They do not imply automatic tool invocation, command execution, or action chaining.

# Syncfusion ASP.NET MVC Modern Rich Text Editor

## Component Overview

The Syncfusion ASP.NET MVC Modern Rich Text Editor is rendered with the `@Html.EJS().RichTextEditorUI("editor")` HTML helper from the `Syncfusion.AspNetMvc.RichTextEditorUI` NuGet package. It is a WYSIWYG editor for creating, editing, and formatting rich text content. Features load through the `Extensions` property, settings are configured with fluent helper methods and `ViewBag` data declared in the view, and events are bound by JavaScript function name.

### Key Capabilities

The Modern Rich Text Editor provides:
- **WYSIWYG rich text editing** - Format content inline and at the block level
- **Extensions** - `EditorExtension.Basic` and `EditorExtension.Standard` presets plus individual extensions
- **Configurable toolbar** - Ordered items, layout type, position, and floating behavior
- **Quick Toolbar** - Contextual popups for text selections, links, images, and tables
- **Custom toolbar items** - Your own buttons routed through `ToolbarSettings` `ItemClicked` via `actionId`
- **Slash commands** - A `/`-triggered popup with block, inline, and media entries, plus custom items
- **Rich formatting** - Inline marks, fonts and colors, block quotes, code blocks, callouts, and collapsible sections
- **Lists** - Numbered lists, bulleted lists, and interactive checklists
- **Tables** - Insert, row and column operations, header rows, cell formatting, and resize handles
- **Links** - Auto-linking on paste, protocol normalization, an allow-list, and target configuration
- **Media** - Images, video, and audio with upload endpoints, quick toolbars, and file events
- **Smart editing** - Slash commands, emoji picker, and `@` mentions with local or remote data
- **Editor tools** - Find and replace, print, source code view, word count, full screen, resize, and Word/PDF import and export
- **AI Assist** - AI chat sidebar, quick actions, providers, and `executeAIPrompt`
- **Collaboration** - Comments, track changes, version history, and Yjs real-time editing
- **Value formats** - HTML, JSON, and Markdown through `ValueFormat`
- **Fluent command API** - A client-side `commands()` builder for programmatic control, mirrored by toolbar clicks
- **Events** - Lifecycle, focus, content change, and cancelable pre-action hooks
- **Configuration** - `ReadOnly`, `Enabled`, `Width`, `Height`, `CssClass`, `HtmlAttributes`, `Locale`, `EnableRtl`, `UndoRedoSteps`, `UndoRedoTimer`, `KeyBindings`, `AllowedCssProperties`, and localization key groups

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installing `Syncfusion.AspNetMvc.RichTextEditorUI` and adding the `Syncfusion.EJ2` namespace to **Web.config**
- Theme stylesheet and script references in `_Layout.cshtml`
- `@Html.EJS().ScriptManager()` registration
- Rendering the editor with `@Html.EJS().RichTextEditorUI("editor").Render()`
- `Value`, `ValueFormat`, and `Placeholder`
- `SaveInterval`, `ToolbarSettings.Items`, and `ImageSettings`

### Toolbar and Quick Toolbar
📄 **Read:** [references/toolbar.md](references/toolbar.md)
- `ToolbarSettings.Items` and the built-in toolbar items with the extension each needs
- Toolbar layout `Type` and `Position`
- Floating toolbar with `EnableFloating` and `FloatingOffset`
- `QuickToolbarSettings` for the text, image, link, and table surfaces
- Custom toolbar items with `actionId` and `ItemClicked`
- `UpdatedToolbarStatus` event and `updateToolbarItems()` at runtime
- Keyboard access to the toolbar

### Inline Formatting
📄 **Read:** [references/text-formatting.md](references/text-formatting.md)
- Setup rules and the feature map for text formatting extensions
- Bold, Italic, Underline, Strikethrough, and Inline Code, including Markdown-style auto-format
- Subscript, Superscript, Uppercase, and Lowercase
- Font family, font size, font color, background color, and line height
- Clear formatting
- Format Painter with `FormatPainterSettings`, once and sticky modes

📄 **Read:** [references/formatting.md](references/formatting.md)
- Inline formats with their toolbar identifiers
- `FontFamily`, `FontSize`, `FontColor`, and `BackgroundColor` configuration
- Custom font families, sizes, and colors
- Palette and Picker modes
- The fluent `commands()` builders and their setters
- Keyboard shortcuts for text formatting and styles

### Block Formats
📄 **Read:** [references/block-quote.md](references/block-quote.md)
- The `Quote` toolbar item and the `Blockquote` slash-command entry
- The `blockQuote` toggle command

📄 **Read:** [references/codeblock.md](references/codeblock.md)
- The `CodeBlock` toolbar item and the `codeBlock` command
- Code block language values
- Keyboard shortcut and `KeyBindings` customization

📄 **Read:** [references/callout.md](references/callout.md)
- The `Callout` split-button and its variants: Info, Success, Warning, Error, Note
- `callout` command payloads and the toolbar and slash-command entries

📄 **Read:** [references/collapsible.md](references/collapsible.md)
- `Collapsible Paragraph` and `Collapsible Heading 1`–`Heading 4`
- `triggerType` and `level` payloads
- Slash-command access and indentation shortcuts

📄 **Read:** [references/block-formatting.md](references/block-formatting.md)
- Setup rules and the feature map for block-level extensions
- Headings and paragraphs through the `Format` property
- Blockquote, callout, code block (`CodeBlockSettings`), and collapsible blocks
- Text alignment, indent and outdent, and horizontal line

### Lists
📄 **Read:** [references/lists.md](references/lists.md)
- `ListSettings` with number and bullet format lists and checklist options
- `NumberFormatList`, `BulletFormatList`, `NumberedList`, `BulletList`, and `Checklist` toolbar items
- List commands and their setters
- Keyboard shortcuts for lists and indentation

### Tables
📄 **Read:** [references/table.md](references/table.md)
- Inserting tables from the toolbar and slash command
- Table quick toolbar operations

📄 **Read:** [references/tables.md](references/tables.md)
- Required extension, toolbar items, and `TableSettings` reference
- Rows and columns, header row and column, merge and split cells
- Cell background color and alignment, table styles, properties dialogs, and column resize

### Links
📄 **Read:** [references/links.md](references/links.md)
- Link insertion dialog, `LinkSettings`, and quick toolbar actions
- Auto-linking on paste, allowed protocols, and default target
- Link commands and keyboard shortcut

### Images
📄 **Read:** [references/image.md](references/image.md)
- Inserting images from local storage and web URLs
- `AllowedTypes`, `MaxFileSize`, and `SaveFormat`
- Dimension constraints, display modes, and resize
- Image quick toolbar items
- Server-side upload endpoints in an MVC controller
- Authenticated uploads through the `FileUploading` event

### Media
📄 **Read:** [references/media.md](references/media.md)
- Images, video, and audio with `ImageSettings`, `VideoSettings`, and `AudioSettings`
- Quick toolbars and the `commands().image()`, `video()`, and `audio()` builders
- Upload paths, request format, expected response, `RemoveUrl`, and file events

📄 **Read:** [references/file-upload.md](references/file-upload.md)
- Upload overview and basic setup
- Event argument classes for file selection, upload, success, failure, and removal

### Smart Editing
📄 **Read:** [references/smart-editing.md](references/smart-editing.md)
- Required extensions for slash commands, emoji, and mentions
- `SlashCommandSettings`, built-in slash items, and custom items with `ItemSelect`
- `EmojiSettings`, toolbar, slash, and colon entry points, and custom emoji sets
- `MentionSettings`, local data source and fields, templates, remote search, and mention events

### Slash Command
📄 **Read:** [references/features.md](references/features.md)
- Enabling the popup by loading `EditorExtension.SlashCommand` (part of `EditorExtension.Standard`)
- The built-in items table and the commands each entry dispatches
- Restricting, reordering, and resizing the popup
- Custom items and the `ItemSelect` event

### Editor Tools
📄 **Read:** [references/tools.md](references/tools.md)
- Find and Replace, Print, and Source Code view
- Word and character count with `CounterSettings`
- Full-screen mode and the resizable editor with `ResizeSettings`
- Import and export with `ImportExportSettings`

### AI Assist
📄 **Read:** [references/ai-assist.md](references/ai-assist.md)
- Extension, toolbar items, and provider setup
- `AiAssistSettings` reference and secure backend proxy patterns with MVC controllers
- Quick actions, models, skills, connectors, prompt suggestions, chat history, and attachments
- `executeAIPrompt` and AI Assist events

### Collaboration
📄 **Read:** [references/collaboration.md](references/collaboration.md)
- Comments with `CommentSettings`, providers, and permissions
- Track changes with `TrackChangesSettings`
- Version history with storages, auto snapshots, and retention
- Real-time editing with Yjs and `CollaborationSettings`

### Editor Value and Configuration
📄 **Read:** [references/editor-value.md](references/editor-value.md)
- `ValueFormat` (HTML, JSON, Markdown), the `EditorDocument` JSON shape, setting and reading content
- `save()`, `SelectionChanged`, and `Change` with `SaveInterval`
- Form submission with `EnableFormSupport`, `EnablePersistence`, security and sanitization
- Paste cleanup with `PasteCleanupSettings`

📄 **Read:** [references/editor-configuration.md](references/editor-configuration.md)
- `InteractionSettings`, undo and redo, `DialogSettings`, and `SidebarSettings`
- `KeyBindings`, intercepting shortcut commands, and `BeforeKeyAction`
- Accessibility, localization with `L10n.load`, and right-to-left support
- Localization key groups for slash menu items, tables, media, source code, import and export, find and replace, track changes, version history, comments, AI Assist, and collaboration

### Extensions
📄 **Read:** [references/extensions.md](references/extensions.md)
- How the `Extensions` property works, `Basic` and `Standard` presets
- Optional extensions and the built-in extensions reference
- Toolbar item, slash menu item, and quick toolbar to extension maps
- Custom extensions and Headless Editor integration

### Events
📄 **Read:** [references/events.md](references/events.md)
- `BeforeCommandExecute`, `CommandExecuted`, and `BeforeKeyAction`
- Dialog, file upload, paste cleanup, import and export, resize, sidebar, AI Assist, and format painter events
- Settings-level events for emoji, code block, mention, comment, track changes, and version history

📄 **Read:** [references/editor-events.md](references/editor-events.md)
- Lifecycle: `Created`, `Destroyed`
- Focus: `Focus`, `Blur`
- Content: `Change` with `args.action` and `args.affectedNodes`
- Command hooks: `BeforeCommandExecute` and `CommandExecuted`
- Settings-level events: `ItemClicked`, `UpdatedToolbarStatus`, `ItemSelect`

### Methods and Commands
📄 **Read:** [references/editor-methods.md](references/editor-methods.md)
- The fluent `commands()` builder and the `apply()` terminator
- Inline, color, typography, block, and list commands with their setters
- `getText()`, `updateToolbarItems()`, and `refresh()`
- Accessing the client instance with `ej2_instances[0]`

📄 **Read:** [references/methods-and-commands.md](references/methods-and-commands.md)
- Method reference and `commands()` builders by feature, including link, table, image, video, audio, and insert content
- Builder method to reported command name mapping
- `editor.ui` feature APIs, `getHtml`, `getDocument`, `getMarkdown`, `save`, `reset`, `focusIn`, `selectRange`, and `closeDialog`

### Use-Case Recipes
📄 **Read:** [references/use-case-recipes.md](references/use-case-recipes.md)
- Comment input, blog or CMS editor, email composer, and notes app with Markdown and auto-save
- Full document editor, collaborative review, Yjs real-time editor, and AI writing assistant
- Read-only viewer, form field with validation, and custom toolbar button, slash item, and command

## Quick Start Example

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|",
        "Formats", "Alignment", "|", "NumberFormatList", "BulletFormatList", "|",
        "Link", "Image", "Table"
    };
}

@Html.EJS().RichTextEditorUI("editor").Extensions(new EditorExtension[] { EditorExtension.Standard }).Placeholder("Type something...").Value("<p>Welcome to the Modern Rich Text Editor!</p>").ValueFormat(ValueFormat.Html).ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems)).Change("onChange").Render()

<script>
    function onChange(args) {
        console.log('Editor content changed:', args.value);
    }
</script>
```

## Key Concepts

### Setup
Install `Syncfusion.AspNetMvc.RichTextEditorUI`, add `<add namespace="Syncfusion.EJ2"/>` to **~/Views/Web.config**, reference a theme stylesheet and `ej2.min.js` in the `<head>` of **_Layout.cshtml**, and register `@Html.EJS().ScriptManager()` before `</body>`. Add `@using Syncfusion.EJ2.RichTextEditorUI` in views that use enums such as `EditorExtension` and `ValueFormat`.

### Extensions
Features load through the `Extensions` property:
- **EditorExtension.Basic** - The default set: bold, italic, underline, strikethrough, formats, quote, link, list, inline code, and horizontal line
- **EditorExtension.Standard** - The basic set plus emoji, AI Assist, fonts and colors, alignment, images, video, audio, tables, code block, callouts, checklists, collapsible sections, markdown, slash command, import and export, tools, format painter, and mentions
- **Optional extensions** - `EditorExtension.Comments`, `EditorExtension.TrackChanges`, `EditorExtension.VersionHistory`, and collaboration are added individually
- **Version history storage** - Whenever `EditorExtension.VersionHistory` is loaded, set `VersionHistorySettings.Storage` at initial render inside the helper, for example `.VersionHistorySettings(v => v.Storage(new JRaw("new ej.richtexteditorui.IndexedDbVersionHistoryStorage('my-app')")))` with `@using Newtonsoft.Json.Linq`. The extension reads it while the editor is created, so never assign it in `Created` or any other event

### Helper chain formatting
**Mandatory.** Write the whole helper chain on one line: `@Html.EJS().RichTextEditorUI("editor").Extensions(...).Value(...).Render()`. Never start a new line with `.Property(...)` after a call has closed with `)`. Razor ends the C# expression at that line break and prints the rest of the chain as plain text on the page (`Syncfusion.EJ2.RichTextEditorUI.RichTextEditorUIBuilder .Extensions(...) .Render()`), so no editor renders.
- A line break is safe only inside an open parenthesis or lambda brace, for example after `.VersionHistorySettings(e => {` or after `.Extensions(`. Lines inside a lambda body can be separate statements, and `//` comments must not appear in a chain.
- Always end the chain with `.Render()`.
- Declare every long array and object in the `@{ }` block with `ViewBag` so the single line stays readable.
- Check the rendered page: if the chain text shows up in the browser, a line break split the chain.

### ValueFormat
The `ValueFormat` property determines how content is stored and exchanged:
- **Html** - Use when working with HTML strings
- **Json** - Use for the structured document model (default)
- **Markdown** - Use for Markdown strings (requires the Markdown extension)

### Settings and Events
- Child settings use lambdas: `.ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))`
- Arrays and item objects are declared in the view in a `@{ }` block and passed with `ViewBag`
- Events are bound by JavaScript function name: `.Change("onChange")`, `.BeforeCommandExecute("onBeforeCommandExecute")`
- The client instance is `document.getElementById('editor').ej2_instances[0]`

### Quick Toolbars
`QuickToolbarSettings` controls context-sensitive toolbars for text, image, link, and table selections.

## Related Documentation

- [ASP.NET MVC Modern Rich Text Editor documentation](https://help.syncfusion.com/rich-text-editor-sdk/asp-net-mvc/rich-text-editor-ui/getting-started)

## Next Steps

1. ✅ **Start with Getting Started** — Install the package and render the editor
2. ✅ **Load Extensions** — Choose `Basic`, `Standard`, or individual extensions
3. ✅ **Configure the Toolbar** — Customize items and layout
4. ✅ **Add Formatting and Media** — Enable formats, tables, images, video, and audio
5. ✅ **Handle Events** — Bind events to JavaScript functions
6. ✅ **Use Keyboard Shortcuts** — Apply built-in and custom `KeyBindings`
7. ✅ **Explore Advanced Features** — Slash commands, AI Assist, collaboration, and programmatic control
