# Links in the ASP.NET MVC Modern Rich Text Editor

How to insert, edit, open, copy and remove hyperlinks, configure `LinkSettings` (target, protocol handling, link-on-paste, allowed protocols), drive links from code with `commands().link()`, and enforce link policies.

## Table of Contents
- [Required extension and items](#required-extension-and-items)
- [Insert a link (dialog)](#insert-a-link-dialog)
- [Link quick toolbar: open, copy, edit, remove](#link-quick-toolbar-open-copy-edit-remove)
- [LinkSettings reference](#linksettings-reference)
- [Security: AllowedProtocols](#security-allowedprotocols)
- [Link on paste](#link-on-paste)
- [Programmatic links: commands().link()](#programmatic-links-commandslink)
- [Keyboard shortcut](#keyboard-shortcut)
- [Events](#events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Required extension and items

| What | Value |
| --- | --- |
| Extension | `EditorExtension.Link` (included in `EditorExtension.Basic` and `EditorExtension.Standard`) |
| Toolbar item | `"Link"` (already in the default toolbar) |
| Quick toolbar | `QuickToolbarSettings.Link`: `"Open"`, `"Copy"`, `"Edit"`, `"Remove"`, `"|"` |
| Slash command item | `"Link"` (in the default `SlashCommandSettings.Items`; needs `EditorExtension.SlashCommand`) |
| Command builder | `editor.commands().link()` |
| Shortcut action | `link` (default `ctrl+k`, Cmd+K on macOS) |

`EditorExtension.Basic` is loaded when `Extensions` is not set, so links work with no `Extensions` call at all. A custom `Extensions` array without a preset must include `EditorExtension.Link`.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Link" };
}

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Load the theme `<link>` and `ej2.min.js` in `_Layout.cshtml`, and call `@Html.EJS().ScriptManager()` before `</body>`.

## Insert a link (dialog)

Select text and click **Link** (or press Ctrl+K / Cmd+K, or type `/` and choose **Link**). The link dialog has:

- **Web address** (with a protocol dropdown listing `AllowedProtocols` when `AutoPrependProtocol` is `true`)
- **Display text** (defaults to the selected text; when empty the URL is used)
- **Title** (tooltip, written to the `title` attribute)
- **Open in new window** checkbox (checked → `target="_blank"`; unchecked → `LinkSettings.DefaultTarget`)

The Insert button is blocked and the URL field gets the `e-error` class when the address is empty or uses a protocol that is not in `AllowedProtocols`. When the cursor is already inside a link, the same shortcut/button opens the dialog pre-filled to edit that link (operation `'edit'`).

## Link quick toolbar: open, copy, edit, remove

When the cursor is inside a link, the link quick toolbar appears.

| Item | Action | Underlying `link` command operation |
| --- | --- | --- |
| `Open` | Opens the address with `window.open(href, target \|\| '_blank')` | `'open'` |
| `Copy` | Copies the address to the clipboard (plain text and HTML) | `'copy'` |
| `Edit` | Opens the link dialog for the current link | dialog, then `'edit'` |
| `Remove` | Removes the link and keeps the text | `'remove'` |
| `\|` | Separator | - |

Default: `{ "Open", "Copy", "Edit", "Remove" }`. Set `QuickToolbarSettings.Link` to change the order or drop items. Only the keys you set are replaced; `Image`, `Table` and the others keep their defaults.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.quickToolbarSettingsLink = new string[] { "Open", "Edit", "|", "Remove" };
}

@Html.EJS().RichTextEditorUI("editor")
    .QuickToolbarSettings(e => e.Link(ViewBag.quickToolbarSettingsLink))
    .Render()
```

Set `QuickToolbarSettings.Enable` to `false` to turn off all quick toolbars (link, image, table, ...).

## LinkSettings reference

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `LinkOnPaste` | `bool` | `true` | Pasting a single URL over selected text turns the selection into a link. When `false`, the URL is pasted as plain text. |
| `DefaultTarget` | `string` | `"_blank"` | Target for new links when the dialog's "Open in new window" box is unchecked, and for links created by paste. Values: `""`, `"_self"`, `"_blank"`, `"_parent"`, `"_top"`. |
| `AutoPrependProtocol` | `bool` | `true` | Adds `DefaultProtocol + '://'` to addresses without a protocol (for example `example.com`). Also shows the protocol dropdown in the dialog. |
| `DefaultProtocol` | `string` | `"https"` | Protocol prepended by `AutoPrependProtocol`. Must be in `AllowedProtocols`; otherwise a console warning is logged and the first allowed protocol is used. |
| `AllowedProtocols` | `string[]` | `{ "http", "https", "mailto", "tel" }` | Protocols accepted for link addresses. Other protocols are rejected. Relative URLs, query strings (`?`) and fragments (`#`) skip this check. Compared case-insensitively. |

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.linkSettingsAllowedProtocols = new string[] { "https", "mailto" };
    ViewBag.toolbarSettingsItems = new string[] { "Link" };
}

@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => { e.DefaultTarget("_self"); e.LinkOnPaste(false); e.AllowedProtocols(ViewBag.linkSettingsAllowedProtocols); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Security: AllowedProtocols

`AllowedProtocols` is the main guard against `javascript:`, `data:` and `vbscript:` links entered by users.

**Enforced in:**
- The link dialog (Insert/Update is blocked for a disallowed protocol).
- Link-on-paste (a pasted URL with a disallowed protocol is inserted as plain text, never as a link).

**Policy for code-driven links:** `commands().link()...apply()` calls from your script pass the address straight to the link plugin. Validate addresses yourself before calling it, or enforce a policy for every source in `BeforeCommandExecute` (see [Common use cases](#common-use-cases)).

The editor's schema and HTML sanitizer also strip `javascript:` / `vbscript:` links, `<script>` and `on*` attributes from loaded or source-edited HTML. Always sanitize again on the server; client-side checks can be bypassed.

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.linkSettingsAllowedProtocols = new string[] { "https" };
}

@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => e.AllowedProtocols(ViewBag.linkSettingsAllowedProtocols))
    .Render()
```

## Link on paste

With `LinkOnPaste` set to `true`, the editor intercepts a paste whose clipboard text is a single URL-like token (no spaces): something starting with a protocol (`https:`, `mailto:`...), `www.`, `/`, `?`, `#`, or a bare domain such as `example.com/path`.

- Selection not empty: the selected text becomes the link text.
- Selection empty: the URL itself is inserted as linked text.
- The link uses `DefaultTarget`, and `AutoPrependProtocol` / `DefaultProtocol` are applied to protocol-less URLs.
- Protocol not allowed, or `LinkOnPaste` is `false`: the URL is inserted as plain text.

Text that merely contains a URL among other words is pasted normally (no auto-link).

## Programmatic links: commands().link()

`commands()` returns the command executor; `link()` returns a `LinkCommandBuilder`. Every chain ends with `apply()`, which returns a `Promise` of the command result.

| Builder method | Parameter | Effect |
| --- | --- | --- |
| `url(value)` | `string` | Sets the address (`href` and `url`). |
| `href(value)` | `string` | Sets the address. |
| `text(value)` | `string` | Visible text of the link. |
| `displayText(value)` | `string` | Alias of `text()`; wins over `text()` when both are set. |
| `title(value)` | `string \| null` | `title` attribute. |
| `target(value)` | `'_blank' \| '_self' \| string \| null` | `target` attribute. |
| `operation(op)` | `'insert' \| 'edit' \| 'remove' \| 'open' \| 'copy'` | Default `'insert'`. |
| `apply()` | - | Runs the `link` command. |

The `link` command value also carries a `rel` field. Set `rel` by changing `args.value.rel` in `BeforeCommandExecute` (example below).

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Link" };
}

<button onmousedown="event.preventDefault()" onclick="insertLink()">Insert link</button>
<button onmousedown="event.preventDefault()" onclick="editLink()">Edit link</button>
<button onmousedown="event.preventDefault()" onclick="removeLink()">Remove link</button>

@Html.EJS().RichTextEditorUI("editor")
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Value("<p>Place the cursor here.</p>")
    .Render()

<script>
    function getEditor() {
        return document.getElementById('editor').ej2_instances[0];
    }

    // Insert at the current selection (or replace the selected text).
    function insertLink() {
        getEditor().commands().link()
            .url('https://www.syncfusion.com')
            .text('Syncfusion')
            .title('Syncfusion home')
            .target('_blank')
            .apply()
            .then(function (result) {
                console.log(result.status); // 'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'
            });
    }

    // Update the link that contains the cursor.
    function editLink() {
        getEditor().commands().link().operation('edit').url('https://help.syncfusion.com').apply();
    }

    // Remove the link at the cursor and keep its text.
    function removeLink() {
        getEditor().commands().link().operation('remove').apply();
    }
</script>
```

Notes:
- `insert` / `edit` do nothing when the address is empty.
- `open` and `copy` need the address: `commands().link().operation('open').url(href).target('_blank').apply()`.
- The selection must be inside the editor. The `onmousedown` handler above keeps the editor selection when a button outside the editor is clicked.

## Keyboard shortcut

| Action key | Default | Behavior |
| --- | --- | --- |
| `link` | `ctrl+k` (Cmd+K on macOS) | Opens the link dialog; edits the link at the cursor if there is one |

Override it with `KeyBindings` (`ctrl` maps to Cmd on macOS automatically):

```cshtml
@{
    ViewBag.keyBindings = new { link = "ctrl+shift+k" };
}

@Html.EJS().RichTextEditorUI("editor").KeyBindings(ViewBag.keyBindings).Render()
```

## Events

| Event | Relevance to links |
| --- | --- |
| `BeforeCommandExecute` | Raised for `args.command === 'link'` from the link dialog and the link quick toolbar actions (both reported as `source: 'dialog'`) and the API (`source: 'api'`, `isInteracted: false`). Link-on-paste is also reported with `source: 'api'`, so use more than `source` to tell paste from code. `args.value` holds `operation`, `href`/`url`, `displayText`/`text`, `title`, `target` and `rel`. Set `args.cancel = true` to stop it or change `args.value`. |
| `CommandExecuted` | After the `link` command: `status`, `documentChanged`, final `value`. |
| `BeforeDialogOpen` / `BeforeDialogClose` | `args.source === 'Link'` for the link dialog. Cancelable. |

Bind events by function name, for example `.BeforeCommandExecute("onBeforeCommandExecute")`.

## Common use cases

### Force every link to open in a new tab with rel="noopener noreferrer"

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => e.DefaultTarget("_blank"))
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    function onBeforeCommandExecute(args) {
        if (args.command === 'link' && (args.value.operation === 'insert' || args.value.operation === 'edit')) {
            args.value = Object.assign({}, args.value, { target: '_blank', rel: 'noopener noreferrer' });
        }
    }
</script>
```

### Allow only HTTPS links from any source (dialog, paste and API)

```cshtml
@{
    ViewBag.linkSettingsAllowedProtocols = new string[] { "https" };
}

@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => { e.AllowedProtocols(ViewBag.linkSettingsAllowedProtocols); e.DefaultProtocol("https"); })
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Render()

<script>
    function isSafe(href) {
        return /^https:\/\//i.test(href) || /^[/?#]/.test(href);
    }

    function onBeforeCommandExecute(args) {
        if (args.command === 'link' && (args.value.operation === 'insert' || args.value.operation === 'edit')) {
            var href = (args.value.href || args.value.url || '').trim();
            if (!isSafe(href)) {
                args.cancel = true; // covers commands().link() calls, which skip AllowedProtocols
            }
        }
    }
</script>
```

### Same-tab internal links, no auto https

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => { e.DefaultTarget("_self"); e.AutoPrependProtocol(false); }) // '/docs/intro' and 'page.html' are kept as typed
    .Render()
```

### Allow phone and email links only

```cshtml
@{
    ViewBag.linkSettingsAllowedProtocols = new string[] { "mailto", "tel" };
}

@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => { e.AllowedProtocols(ViewBag.linkSettingsAllowedProtocols); e.DefaultProtocol("mailto"); })
    .Render()
```

### Turn off auto-linking on paste

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .LinkSettings(e => e.LinkOnPaste(false))
    .Render()
```

### Track links created by users

```javascript
function onCommandExecuted(args) {
    if (args.command === 'link' && args.status === 'success' && args.value.operation !== 'remove') {
        console.log('Link saved by', args.source, args.value);
    }
}
```

Bind it with `.CommandExecuted("onCommandExecuted")`.

## Pitfalls and troubleshooting

- **Link button missing**: `ToolbarSettings.Items` replaces the whole toolbar; include `"Link"`. If you pass a custom `Extensions` array without `EditorExtension.Basic`, add `EditorExtension.Link` explicitly.
- **`DefaultProtocol` not in `AllowedProtocols`**: a console warning is logged and the first allowed protocol is used.
- **Programmatic links skip `AllowedProtocols`**: validate in `BeforeCommandExecute` or before calling `apply()`.
- **Quick toolbar names**: use `"Open"`, `"Copy"`, `"Edit"`, `"Remove"` in `QuickToolbarSettings.Link`.
- **Setting `rel`**: set it through `BeforeCommandExecute` by replacing `args.value`.
- **"Open in new window" unchecked still opens in a new tab**: unchecked means `DefaultTarget`, which is `"_blank"` by default. Set `DefaultTarget` to `"_self"` (or `""`) to change that.
- **Event handler not called**: the handler must be a global JavaScript function declared in a `<script>` block, and the helper receives its name as a string.
