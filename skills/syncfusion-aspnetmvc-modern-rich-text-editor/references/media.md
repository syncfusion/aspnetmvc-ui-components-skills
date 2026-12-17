# Images, Video, Audio and File Uploads in the ASP.NET MVC Modern Rich Text Editor

How to insert images, videos and audio (URL, browse, drop, paste, code), configure `ImageSettings`, `VideoSettings` and `AudioSettings`, choose Blob or Base64, upload to a server (endpoints, request format, how the final `src` is built), edit media with the quick toolbars and `commands()`, and handle every file event (`FileSelected`, `BeforeFileUpload`, `FileUploading`, `FileUploadSuccess`, `FileUploadFailed`, `FileRemoving`) and the media resize events.

## Table of Contents
- [Extensions and items at a glance](#extensions-and-items-at-a-glance)
- [Images](#images)
  - [Insert an image](#insert-an-image)
  - [ImageSettings reference](#imagesettings-reference)
  - [Blob vs Base64 (no upload URL)](#blob-vs-base64-no-upload-url)
  - [Image quick toolbar](#image-quick-toolbar)
  - [commands().image() reference](#commandsimage-reference)
  - [Image resize and resize events](#image-resize-and-resize-events)
- [Video](#video)
- [Audio](#audio)
- [Uploading to a server](#uploading-to-a-server)
  - [Two upload paths](#two-upload-paths)
  - [Request format and expected response](#request-format-and-expected-response)
  - [How the final src is built](#how-the-final-src-is-built)
  - [RemoveUrl](#removeurl)
- [File events](#file-events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Extensions and items at a glance

| | Image | Video | Audio |
| --- | --- | --- | --- |
| Extension | `EditorExtension.Image` | `EditorExtension.Video` | `EditorExtension.Audio` |
| In `EditorExtension.Standard` | yes | yes | yes |
| In `EditorExtension.Basic` | no | no | no |
| Toolbar item | `"Image"` | `"Video"` | `"Audio"` |
| Settings method | `.ImageSettings(e => ...)` | `.VideoSettings(e => ...)` | `.AudioSettings(e => ...)` |
| Quick toolbar setting | `QuickToolbarSettings.Image` | `QuickToolbarSettings.Video` | `QuickToolbarSettings.Audio` |
| Slash item | `Image` (default list) | none | none |
| Shortcut action / default | `image` / `ctrl+shift+i` | `video` / `ctrl+alt+v` | `audio` / `ctrl+shift+a` |
| Builder | `commands().image()` | `commands().video()` | `commands().audio()` |
| Paste / drop file into content | yes | dialog only | dialog only |
| Resize handles | yes (`Resize`) | yes (`Resize`) | no |

`Image`, `Video` and `Audio` are not in the default toolbar: add them to `ToolbarSettings` items. `ctrl` maps to Cmd on macOS. Override shortcuts with `.KeyBindings(ViewBag.keyBindings)`, where the view sets, for example, `ViewBag.keyBindings = new { image = "ctrl+alt+i" };`.

Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view to use the enums on this page. The theme CSS goes in the `<head>` of `_Layout.cshtml`.

## Images

### Insert an image

Ways to insert:
1. **Image** toolbar button, Ctrl+Shift+I, or slash menu **Image**: opens the Insert Image dialog. The user can **Browse**, **drop a file on the dialog's drop area**, or type a **web address**. A typed address wins over a picked file.
2. **Drag image files into the editing area** or **paste images** from the clipboard (see [Two upload paths](#two-upload-paths)).
3. **Code**: `commands().image().insertImage({...}).apply()`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Image" };
}

<button id="insertLogo" type="button">Insert logo</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()

<script>
    document.getElementById('insertLogo').addEventListener('click', function () {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.commands().image()
            .insertImage({ src: 'https://example.com/logo.png', alt: 'Company logo', width: 200, display: 'block' })
            .apply();
    });
</script>
```

`insertImage` payload:

| Field | Type | Description |
| --- | --- | --- |
| `src` | `string` | Required. Image address. |
| `alt` | `string` | Alternative text. |
| `title` | `string` | Title attribute. |
| `width` | `number` | Width in CSS pixels. |
| `height` | `number` | Height in CSS pixels. |
| `display` | `'inline' \| 'block'` | Display mode. The command uses `'block'`; the `Display` setting uses `Break`. |
| `attributes` | `object` | Extra attributes stored on the node. |

### ImageSettings reference

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `AllowedTypes` | `string[]` | `['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp']` | Extensions accepted when selecting, dropping, pasting or uploading. |
| `MaxFileSize` | `number` | `30000000` | Maximum file size in bytes (about 30 MB). |
| `UploadUrl` | `string` | `null` | POST endpoint for image files. When empty, `SaveFormat` decides the local source. |
| `RemoveUrl` | `string` | `null` | Endpoint the dialog's uploader calls to remove an uploaded file. See [RemoveUrl](#removeurl). |
| `ImageUrl` | `string` | `null` | Public base URL. Final `src` = `ImageUrl` + file name (for example `/uploads/images/` + `sample.png`). |
| `SaveFormat` | `ImageSaveFormat` (`Blob`, `Base64`) | `Blob` | Local source format when there is no `UploadUrl`. |
| `Display` | `ImageDisplayMode` (`Inline`, `Break`) | `Inline` | Default display of new images. `Break` puts the image on its own line. |
| `Dimension` | `object` | `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }` | Default size and limits. |
| `Resize` | `bool` | `true` | Shows resize handles on a selected image. |

`Dimension` keys (all optional): `width`, `height`, `minWidth`, `minHeight` accept a string or number; `maxWidth`, `maxHeight` accept a string, number or `null`. Numbers are pixels.

How the editor uses `Dimension`:
- `width` / `height`: applied to images inserted from the dialog when they resolve to pixels (a number or `"300px"`). `"auto"` and `%` values insert the image at its natural size.
- `minWidth` / `minHeight`: lower bound for the resize handles.
- `maxWidth` / `maxHeight`: stored as the configured limits. Constrain the rendered size with CSS, for example `.e-richtexteditor-ui img { max-width: 100%; }`.

`Dimension` is a plain object. To change it at runtime, assign a new object.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg" };
    ViewBag.imageSettingsDimension = new { width = 600, height = "auto", minWidth = 50, minHeight = 50 };
    ViewBag.toolbarSettingsItems = new string[] { "Image" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => { e.AllowedTypes(ViewBag.imageSettingsAllowedTypes); e.MaxFileSize(5000000); e.SaveFormat(ImageSaveFormat.Base64); e.Display(ImageDisplayMode.Break); e.Dimension(ViewBag.imageSettingsDimension); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Blob vs Base64 (no upload URL)

When `UploadUrl` is empty, picked, dropped and pasted images stay on the client:

| `SaveFormat` | Resulting `src` | Survives save and reload? | Notes |
| --- | --- | --- | --- |
| `Blob` (default) | `blob:https://app/...` object URL | **No**: valid only in the current page | Small HTML. Object URLs created by the dialog are revoked when the editor is destroyed. Use for previews, or replace sources yourself before saving. |
| `Base64` | `data:image/png;base64,...` | Yes | Self-contained but large HTML (about 1.33 times the file size). Good for small images or setups without a server. |

For persistent content in production, set `UploadUrl` (and `ImageUrl`) so the document stores server URLs.

When `ImageUrl` is set but `UploadUrl` is empty, a file picked in the dialog is inserted as `ImageUrl` + file name (the editor assumes the file is already hosted there).

### Image quick toolbar

Clicking an image selects it and shows the image quick toolbar.

Default `QuickToolbarSettings.Image`:
`AltText`, `Caption`, `|`, `Align`, `Display`, `WrapText`, `|`, `Dimension`, `Replace`, `Remove`.

| Item | Action | Command raised |
| --- | --- | --- |
| `AltText` | Dialog to set the alt text | `altText` |
| `Caption` | Adds or removes a caption below the image | `caption` |
| `Align` | Dropdown: Align Left, Center, Right | `setAlignImage` |
| `Display` | Dropdown: Inline, Break | `inlineImage`, `breakImage` |
| `WrapText` | Dropdown: Wrap Left, Wrap Right | `setWrapTextImage` |
| `Dimension` | Dialog to set width and height | `dimensionImage` |
| `Replace` | Dialog to replace the source (raises `FileRemoving` first) | `replaceImage` |
| `Remove` | Deletes the image | `removeImage` |
| `\|` | Separator | none |

```cshtml
@{
    ViewBag.quickToolbarSettingsImage = new string[] { "AltText", "Caption", "|", "Align", "|", "Replace", "Remove" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .QuickToolbarSettings(e => e.Image(ViewBag.quickToolbarSettingsImage))
    .Render()
```

### commands().image() reference

All methods return the builder; finish with `apply()` (returns a `Promise`). Except `insertImage` and `updateImage` with `target`, they act on the selected image.

| Method | Arguments | Command name |
| --- | --- | --- |
| `insertImage(payload)` | `src`, `alt`, `title`, `width`, `height`, `display`, `attributes` | `imageInsert` |
| `updateImage(payload)` | `target?: { src?, id? }`, `src`, `alt`, `title`, `width` (`null` clears), `height` (`null` clears), `display`, `attributes` | `imageUpdate` |
| `altText(alt)` | `string` | `altText` |
| `caption()` | none (toggles) | `caption` |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` | `alignImage` |
| `display(mode)` | `'block' \| 'inline'` | `displayImage` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` | `wrapTextImage` |
| `dimension(width, height)` | `number \| null`, `number \| null` | `dimensionImage` |
| `replace(src)` | `string` | `replaceImage` |
| `remove()` | none | `removeImage` |

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().image().altText('Team photo').apply();
editor.commands().image().align('center').apply();
editor.commands().image().dimension(320, 240).apply();
editor.commands().image().updateImage({ target: { src: '/old.png' }, src: '/new.png', alt: 'New' }).apply();
```

`commands().image().replace()` replaces the source directly; only the Replace dialog raises `FileRemoving`.

### Image resize and resize events

With `ImageSettings.Resize` set to `true`, a selected image shows handles. The aspect ratio is preserved and `minWidth` / `minHeight` are honored. Image and video resizing raise the component events below. The editor resize grip (`EditorExtension.Resize`) raises the same events, so check `args.element`.

| Event | Fields |
| --- | --- |
| `ResizeStart` | `element`, `width`, `height`, `cancel` (set `true` to stop) |
| `Resizing` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |
| `ResizeStop` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Image", "Video" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .ResizeStart("onResizeStart")
    .ResizeStop("onResizeStop")
    .Render()

<script>
    function onResizeStart(args) {
        // Lock resizing of images marked as logos.
        if (args.element.closest('img[alt="logo"], [data-locked]')) {
            args.cancel = true;
        }
    }

    function onResizeStop(args) {
        console.log('Resized from ' + args.originalWidth + 'x' + args.originalHeight + ' to ' + args.width + 'x' + args.height);
    }
</script>
```

Table column resizing raises no resize events.

## Video

Load `EditorExtension.Video` and add `Video` to the toolbar items. The Insert Video dialog (button or Ctrl+Alt+V / Cmd+Option+V) accepts a browsed file, a file dropped on the dialog, or a link. **Insert** is enabled when a file is staged (within `MaxFileSize`) or the link is valid. Insert video files through the Insert Video dialog.

`start` in the playback options is the start time in seconds for YouTube links. The dialog's **Insert** button tells the user whether a link is accepted. Generic `<iframe>` embeds are removed by the sanitizer.

### VideoSettings reference

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `AllowedTypes` | `string[]` | `['.mp4', '.mov', '.wmv', '.avi', '.webm', '.ogv']` | Extensions accepted when selecting or uploading. |
| `MaxFileSize` | `number` | `30000000` | Maximum size in bytes. |
| `UploadUrl` | `string` | `null` | POST endpoint for video files. |
| `RemoveUrl` | `string` | `null` | Endpoint the dialog's uploader calls to remove an uploaded file. |
| `VideoUrl` | `string` | `null` | Public base URL; final `src` = `VideoUrl` + file name. |
| `SaveFormat` | `VideoSaveFormat` (`Blob`, `Base64`) | `Blob` | Local source format when there is no `UploadUrl`. |
| `Display` | `VideoDisplayMode` (`Inline`, `Break`) | `Inline` | Default display of new videos. |
| `Dimension` | `object` (same shape as the image `Dimension`) | `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }` | Default size (pixel values) and resize minimums. |
| `Resize` | `bool` | `true` | Shows resize handles on a selected video. |
| `Playback` | `object` | `{ controls: true, autoplay: false, loop: false, muted: false }` | Default playback for inserted videos. |

Playback keys: `controls`, `autoplay`, `loop`, `muted` (booleans) and `start` (seconds for YouTube; `null` resets to 0). `autoplay` follows the browser autoplay policy and usually needs `muted`. `start` is set with `commands().video().playback({ start })` or the Playback Settings dialog.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.videoSettingsAllowedTypes = new string[] { ".mp4", ".webm" };
    ViewBag.videoSettingsDimension = new { width = 640, height = 360 };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Video" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Video })
    .VideoSettings(e => { e.AllowedTypes(ViewBag.videoSettingsAllowedTypes); e.MaxFileSize(50000000); e.UploadUrl("https://example.com/api/videos/upload"); e.VideoUrl("https://cdn.example.com/videos/"); e.Display(VideoDisplayMode.Break); e.Dimension(ViewBag.videoSettingsDimension); e.Playback(new { controls = true, muted = true }); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Video quick toolbar

Default `QuickToolbarSettings.Video`:
`Caption`, `|`, `Align`, `Display`, `WrapText`, `|`, `Dimension`, `Replace`, `PlaybackSettings`, `|`, `Remove`.

`PlaybackSettings` opens a dialog with Controls, Autoplay, Loop and Muted (one undo step). `Replace` changes only the source and keeps size, alignment, caption and playback; it raises `FileRemoving` first (`source: 'Video'`).

### commands().video() reference

| Method | Arguments | Command name |
| --- | --- | --- |
| `insertVideo(payload)` | `src` (required), `sourceType`, `title`, `display` (`'inline' \| 'block'`), `width`, `height`, `controls`, `autoplay`, `loop`, `muted` | `videoInsert` |
| `updateVideo(payload)` | `src`, `title` | `videoUpdate` |
| `caption()` | none | `captionVideo` |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` | `alignVideo` |
| `display(mode)` | `'block' \| 'inline'` | `displayVideo` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` | `wrapTextVideo` |
| `dimension(width, height)` | `number \| null` | `dimensionVideo` |
| `replace(src)` | `string` | `replaceVideo` |
| `playback(options)` | `controls`, `autoplay`, `loop`, `muted`, `start` (`number \| null`) | `playbackVideo` |
| `remove()` | none | `removeVideo` |

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().video().insertVideo({ src: 'https://example.com/intro.mp4', width: 640 }).apply();
editor.commands().video().playback({ controls: true, autoplay: false, loop: true, muted: true }).apply();
```

## Audio

Load `EditorExtension.Audio` and add `Audio` to the toolbar items. The Insert Audio dialog (button or Ctrl+Shift+A / Cmd+Shift+A) accepts a browsed file, a file dropped on the dialog, or a link. Audio has no dimension and no resize handles. Insert audio files through the Insert Audio dialog.

### AudioSettings reference

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `AllowedTypes` | `string[]` | `['.wav', '.mp3', '.m4a', '.wma']` | Extensions accepted. |
| `MaxFileSize` | `number` | `30000000` | Maximum size in bytes. |
| `UploadUrl` | `string` | `null` | POST endpoint for audio files. |
| `RemoveUrl` | `string` | `null` | Endpoint the dialog's uploader calls to remove an uploaded file. |
| `AudioUrl` | `string` | `null` | Public base URL; final `src` = `AudioUrl` + file name. |
| `SaveFormat` | `SaveFormat` (`Blob`, `Base64`) | `Blob` | Local source format when there is no `UploadUrl`. |
| `LayoutOption` | `DisplayLayoutOptions` (`Inline`, `Break`) | `Inline` | Default layout. Audio uses `LayoutOption`; images and video use `Display`. |
| `Playback` | `object` | `{ autoplay: false, loop: false, muted: false }` | Default playback. |

Playback keys: `autoplay`, `loop`, `muted` (booleans), `preload` (`'none' | 'metadata' | 'auto'`) and `start` (`number | null`). `autoplay`, `loop` and `muted` apply at insertion; set `preload` and `start` with `commands().audio().playback({...})`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.audioSettingsAllowedTypes = new string[] { ".mp3", ".m4a" };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Audio" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Audio })
    .AudioSettings(e => { e.AllowedTypes(ViewBag.audioSettingsAllowedTypes); e.LayoutOption(DisplayLayoutOptions.Break); e.UploadUrl("https://example.com/api/audio/upload"); e.AudioUrl("https://cdn.example.com/audio/"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

### Audio quick toolbar and commands

Default `QuickToolbarSettings.Audio`:
`Caption`, `|`, `Align`, `Display`, `WrapText`, `|`, `Replace`, `PlaybackSettings`, `|`, `Remove`. `PlaybackSettings` opens Autoplay, Loop and Muted.

| Method | Arguments | Command name |
| --- | --- | --- |
| `insertAudio(payload)` | `src` (required), `title`, `display` (`'block' \| 'inline'`), `autoplay`, `loop`, `muted` | `audioInsert` |
| `updateAudio(payload)` | `src`, `title` | `audioUpdate` |
| `caption()` | none | `captionAudio` |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` | `alignAudio` |
| `display(mode)` | `'block' \| 'inline'` | `displayAudio` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` | `wrapTextAudio` |
| `replace(src)` | `string` | `replaceAudio` |
| `playback(options)` | `autoplay`, `loop`, `muted`, `preload`, `start` | `playbackAudio` |
| `remove()` | none | `removeAudio` |

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().audio().insertAudio({ src: 'https://example.com/podcast.mp3', title: 'Episode 1' }).apply();
editor.commands().audio().playback({ preload: 'metadata', start: 30 }).apply();
```

## Uploading to a server

Set `UploadUrl` (POST endpoint) and the matching public base URL (`ImageUrl`, `VideoUrl` or `AudioUrl`), or let the server tell the editor the final URL (see [How the final src is built](#how-the-final-src-is-built)).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => { e.UploadUrl("https://example.com/api/images/upload"); e.RemoveUrl("https://example.com/api/images/remove"); e.ImageUrl("https://example.com/uploads/"); })
    .ToolbarSettings(e => e.Items(new string[] { "Image" }))
    .Render()
```

**Controller (HomeController.cs)**: an MVC action that receives the `UploadFiles` field.

```csharp
[HttpPost]
public ActionResult SaveFile(HttpPostedFileBase UploadFiles)
{
    if (UploadFiles == null || UploadFiles.ContentLength == 0)
    {
        return new HttpStatusCodeResult(400, "No file provided");
    }

    string fileName = System.IO.Path.GetFileName(UploadFiles.FileName);
    string uploadsPath = Server.MapPath("~/uploads");
    System.IO.Directory.CreateDirectory(uploadsPath);
    UploadFiles.SaveAs(System.IO.Path.Combine(uploadsPath, fileName));
    return new HttpStatusCodeResult(200);
}
```

Validate the extension and size on the server too; the client checks are a convenience.

### Two upload paths

| | Dialog path (image, video, audio) | Paste / drop path (images only) |
| --- | --- | --- |
| Trigger | Browse or drop a file on the Insert or Replace dialog | Paste or drag image files into the editing area (also local images inside pasted HTML) |
| Uploader | Syncfusion `Uploader` inside the dialog, uploads as soon as a file is selected | The editor's own `XMLHttpRequest` pipeline |
| Insertion | After a successful upload the user clicks **Insert** | Image inserted at once with a preview and a progress badge; `src` swapped to the server URL on success |
| Events | `FileSelected`, `BeforeFileUpload`, `FileUploading`, `FileUploadSuccess` or `FileUploadFailed`; `FileRemoving` when a file is removed from the dialog's list | `BeforeFileUpload`, `FileUploading`, `FileUploadSuccess` or `FileUploadFailed` (starts at `BeforeFileUpload`) |
| `BeforeFileUpload` cancel | Upload does not happen; Insert stays disabled | Upload skipped; the image is kept locally (Blob or Base64 by `SaveFormat`) |
| `FileUploading` cancel | Upload cancelled | Upload aborted |
| Validation failure | Uploader marks the file invalid; not staged | `FileUploadFailed` is raised with `statusText` such as `'Image type not allowed: image/tiff'` or `'Image size exceeds 5000000 bytes.'`; image not inserted |

Without `UploadUrl`, the paste and drop path still validates `AllowedTypes` and `MaxFileSize` but raises no upload events on success. SVG images are never accepted from paste or drop (they can carry script).

### Request format and expected response

- Method `POST`, `multipart/form-data`, file in the form field **`UploadFiles`**.
- Extra form fields: add them through `args.customFormData` in `BeforeFileUpload` or `FileUploading` (an array of `{ key: value }` objects).
- Success: any HTTP 2xx status. Anything else raises `FileUploadFailed`.
- Response body: not required when you set `ImageUrl`, `VideoUrl` or `AudioUrl`. Otherwise return JSON with the public address, for example `{ "url": "https://cdn.example.com/img/abc123.png" }`.

### How the final src is built

On success the editor computes the source in this order:

1. If `ImageUrl` (`VideoUrl`, `AudioUrl`) is set: base URL + `args.file.name`. `file.name` is the client file name unless you change `args.file.name` in `FileUploadSuccess`.
2. Otherwise `args.file.fileSource`.
   - Paste and drop path: pre-filled from the JSON response property `url`, `fileSource`, `location` or `link` (the value must start with `http://`, `https://` or `/`).
   - Dialog path: set `args.file.fileSource` in `FileUploadSuccess`.
3. If neither gives a value, `FileUploadFailed` is raised with the message `'imageUrl is not configured for the uploaded image.'` (or the video or audio equivalent).

### RemoveUrl

`RemoveUrl` is handed to the dialog's `Uploader` (`asyncSettings.removeUrl`). It is called when the user removes an already uploaded file from the dialog's file list, and the Uploader raises `FileRemoving` first. Deleting media from the document (quick toolbar `Remove`, Backspace, the `remove()` command) or replacing it does not call it. Clean up orphaned server files yourself, for example by comparing media URLs in the saved HTML on the server.

## File events

Every args object has `source` set to `'Image'`, `'Video'` or `'Audio'`. Bind each event by JavaScript function name, for example `.FileUploadSuccess("onFileUploadSuccess")`.

| Event | Args | Cancelable | Raised |
| --- | --- | --- | --- |
| `FileSelected` | `FileSelectedEventArgs` | yes (`cancel`) | Dialog path: a file was picked or dropped on the dialog |
| `BeforeFileUpload` | `BeforeFileUploadEventArgs` | yes | Before the POST to `UploadUrl` |
| `FileUploading` | `FileUploadingEventArgs` | yes | Just before sending; add headers or form data here |
| `FileUploadSuccess` | `FileUploadSuccessEventArgs` | no | Server answered 2xx |
| `FileUploadFailed` | `FileUploadFailedEventArgs` | no | Upload error, validation failure, or missing base URL |
| `FileRemoving` | `FileRemovingEventArgs` | yes | Before Replace changes a media source (`src` = old source), and before the dialog uploader removes a file through `RemoveUrl` |

Key fields:

| Args | Fields you will use |
| --- | --- |
| `FileSelectedEventArgs` | `filesData` (`name`, `size`, `type`, `rawFile`, `statusCode`), `cancel` |
| `BeforeFileUploadEventArgs` | `cancel`, `customFormData` |
| `FileUploadingEventArgs` | `fileData`, `customFormData`, `currentRequest` (`XMLHttpRequest`), `cancel` |
| `FileUploadSuccessEventArgs` | `file` (`name`, `fileSource`), `e` (load event; `e.target` is the XHR), `operation` (`'upload'` or `'remove'`), `response`, `statusText` |
| `FileUploadFailedEventArgs` | `file`, `e`, `operation`, `response`, `statusText` (validation message on the paste path) |
| `FileRemovingEventArgs` | `cancel`, `src` (old source on Replace) |

`FileRemoving` with `args.cancel = true` during **Replace** cancels the whole replacement: the old source stays and the new one is not applied.

## Common use cases

### Send an auth token with every upload (dialog and paste or drop)

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Image", "Video", "Audio" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => { e.UploadUrl("https://example.com/api/images/upload"); e.ImageUrl("https://example.com/uploads/"); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .FileUploading("onFileUploading")
    .Render()

<script>
    function onFileUploading(args) {
        var xhr = args.currentRequest;
        if (xhr && xhr.readyState === XMLHttpRequest.OPENED) {
            xhr.setRequestHeader('Authorization', 'Bearer YOUR_ACCESS_TOKEN');
        } else {
            // Paste or drop path: the request is not opened yet, so send the token as form data.
            args.customFormData = (args.customFormData || []).concat([{ access_token: 'YOUR_ACCESS_TOKEN' }]);
        }
    }
</script>
```

In the paste and drop path `FileUploading` is raised before the request opens, so `setRequestHeader` is called only when the request is open. Cookie-based authentication also works on both paths. Read the token from your server-side session rather than hard-coding it.

### Restrict uploads to PNG and JPEG under 2 MB with a friendly message

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => { e.AllowedTypes(ViewBag.imageSettingsAllowedTypes); e.MaxFileSize(2097152); e.UploadUrl("https://example.com/api/images/upload"); e.ImageUrl("https://example.com/uploads/"); })
    .ToolbarSettings(e => e.Items(new string[] { "Image" }))
    .FileSelected("onFileSelected")
    .FileUploadFailed("onFileUploadFailed")
    .Render()

<script>
    var maxSize = 2 * 1024 * 1024;

    function onFileSelected(args) {
        var file = args.filesData[0];
        if (file && file.size > maxSize) {
            args.cancel = true;
            alert('Images must be smaller than 2 MB.');
        }
    }

    function onFileUploadFailed(args) {
        // Paste and drop validation failures arrive here with a readable statusText.
        console.warn(args.source + ' rejected: ' + args.statusText);
    }
</script>
```

`AllowedTypes` is enforced for the dialog, drop and paste.

### Use the file name the server generated (rename on server)

Leave `ImageUrl` unset, have the server return `{ "url": "https://cdn.example.com/img/<generated>.png" }`, and copy it into `args.file.fileSource` so both paths use it:

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => e.UploadUrl("https://example.com/api/images/upload"))
    .ToolbarSettings(e => e.Items(new string[] { "Image" }))
    .FileUploadSuccess("onFileUploadSuccess")
    .Render()

<script>
    function onFileUploadSuccess(args) {
        if (args.operation !== 'upload') { return; }
        var xhr = args.e && args.e.target;
        try {
            var body = JSON.parse((xhr && xhr.responseText) || '{}');
            if (typeof body.url === 'string') {
                args.file.fileSource = body.url; // the editor reads this after the handler returns
            }
        } catch (err) {
            // A response that is not JSON: FileUploadFailed reports the missing URL.
        }
    }
</script>
```

With `ImageUrl` set, assign the server's file name to `args.file.name` in `FileUploadSuccess`; the editor then uses `ImageUrl` + `args.file.name`.

### Add extra form fields (folder, document id)

```javascript
function onBeforeFileUpload(args) {
    args.customFormData = [{ folder: 'articles' }, { documentId: '42' }];
}
```

Bind it with `.BeforeFileUpload("onBeforeFileUpload")`.

### Block uploads while offline (keep pasted images local)

```javascript
function onBeforeFileUpload(args) {
    if (!navigator.onLine) {
        args.cancel = true; // paste or drop: the image stays as Blob or Base64; dialog: no upload
    }
}
```

### Handle all media types in one handler

```javascript
function onFileUploadSuccess(args) {
    switch (args.source) {
        case 'Image': /* ... */ break;
        case 'Video': /* ... */ break;
        case 'Audio': /* ... */ break;
    }
}
```

### Confirm before replacing media

```javascript
function onFileRemoving(args) {
    if (args.src && !window.confirm('Replace this file?')) {
        args.cancel = true; // the Replace is aborted
    }
}
```

### Limit image paste and drop

`AllowedTypes` applies to the dialog, paste and drop. To block pasted or dropped files outright, intercept `paste` and `drop` events that carry files on a wrapper element in the capture phase and call `preventDefault()`.

### Video that autoplays silently in a loop

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Video })
    .VideoSettings(e => e.Playback(new { controls = false, autoplay = true, loop = true, muted = true }))
    .Render()
```

## Pitfalls and troubleshooting

- **Button missing**: add `Image`, `Video` or `Audio` to the `ToolbarSettings` items and load the extension (`EditorExtension.Image`, `Video`, `Audio` or `Standard`).
- **Images vanish after reload**: `SaveFormat` `Blob` without `UploadUrl` stores `blob:` URLs. Use `Base64` or upload to a server.
- **"imageUrl is not configured for the uploaded image."**: the upload succeeded but neither a base URL nor `args.file.fileSource` is set. Set `ImageUrl`, return JSON `url` (paste and drop), or set `fileSource` in `FileUploadSuccess`.
- **Auth header and pasted images**: use the guarded `FileUploading` example above.
- **`maxWidth` has no visible effect**: constrain the rendered size with CSS.
- **Percent widths ignored on insert**: `Dimension` `width: '50%'` is not applied; only pixel values are.
- **Audio `LayoutOption` vs image `Display`**: audio uses `LayoutOption` (`Inline`, `Break`); images and video use `Display` (`Inline`, `Break`); the commands use `'inline'` and `'block'`.
- **Upload returns 404 or 405 in MVC**: the `UploadUrl` must point to an action that accepts `POST` (`[HttpPost]`) and has a parameter named `UploadFiles`.
- **Large files rejected by IIS**: raise `maxRequestLength` and `maxAllowedContentLength` in `Web.config` to at least `MaxFileSize`.
- **Command names**: `beforeCommandExecute` and `commandExecuted` report `imageInsert`, `videoInsert`, `audioInsert` and the other command names listed above.
