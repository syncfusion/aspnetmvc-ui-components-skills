# Images in ASP.NET MVC Modern Rich Text Editor

## Table of Contents
- [Insert Images](#insert-images)
- [Local Storage](#local-storage)
- [Web URLs](#web-urls)
- [Allowed Image Formats](#allowed-image-formats)
- [Image Size Restrictions](#image-size-restrictions)
- [Image Save Formats](#image-save-formats)
- [Blob Format (Recommended - Default)](#blob-format-recommended---default)
- [Base64 Format](#base64-format)
- [Limitations of Base64 and Blob](#limitations-of-base64-and-blob)
- [Base64 Limitations](#base64-limitations)
- [Blob Limitations](#blob-limitations)
- [Dimension](#dimension)
- [Image Display Options](#image-display-options)
- [Image Resizing](#image-resizing)
- [Image Quick Toolbar](#image-quick-toolbar)
- [Available Quick Toolbar Items](#available-quick-toolbar-items)
- [Caption](#caption)
- [Alt Text](#alt-text)
- [Replace](#replace)
- [Text Wrap](#text-wrap)
- [Alignment](#alignment)
- [Remove](#remove)
- [Customizing Quick Toolbar Items](#customizing-quick-toolbar-items)
- [Remote Image Upload](#remote-image-upload)
- [Writing an Endpoint for Image Upload](#writing-an-endpoint-for-image-upload)
- [Rename Images Before Inserting](#rename-images-before-inserting)
- [Secure Image Upload with Authentication](#secure-image-upload-with-authentication)
- [API Reference](#api-reference)

Image insertion in the ASP.NET MVC Modern Rich Text Editor supports several workflows. Users can insert images from local storage and web URLs, and you can configure storage, display, sizing and a contextual image quick toolbar.

Load `EditorExtension.Image` (also part of `EditorExtension.Standard`) and add the `Image` toolbar item. Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view to use the enums on this page.

## Insert Images

### Local Storage

Click the `Image` tool, or press Ctrl + Shift + I (Cmd + Shift + I on macOS), to open the Insert Image dialog. The user can browse for a file, or drop a file on the dialog. Users can also drag image files into the editor, paste images from the clipboard, or choose **Image** in the slash command popup.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Image" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

To insert an image from code:

```javascript
var editor = document.getElementById('editor').ej2_instances[0];
editor.commands().image().insertImage({ src: 'https://example.com/photo.jpg', alt: 'Team photo', width: 400, display: 'block' }).apply();
```

`insertImage` payload:

| Field | Type | Description |
| --- | --- | --- |
| `src` | `string` | Required. Image address. |
| `alt` | `string` | Alternative text. |
| `title` | `string` | Title attribute. |
| `width` | `number` | Width in CSS pixels. |
| `height` | `number` | Height in CSS pixels. |
| `display` | `'inline' \| 'block'` | Display mode of the inserted image. |
| `attributes` | `object` | Extra attributes stored on the node. |

### Web URLs

In the Insert Image dialog, type the web address of the image in the input field. A typed address takes priority over a picked file.

## Allowed Image Formats

`AllowedTypes` lists the image file extensions that can be selected, dropped, pasted or uploaded.

**Default formats:**
- JPEG (`.jpg`, `.jpeg`)
- PNG (`.png`)
- GIF (`.gif`)
- BMP (`.bmp`)
- WebP (`.webp`)

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.imageSettingsAllowedTypes = new string[] { ".jpg", ".jpeg", ".png", ".gif", ".bmp", ".webp" };
    ViewBag.toolbarSettingsItems = new string[] { "Image" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => e.AllowedTypes(ViewBag.imageSettingsAllowedTypes))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

## Image Size Restrictions

`MaxFileSize` sets the maximum image file size in bytes. The default is `30000000` (about 30 MB).

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => e.MaxFileSize(5242880))
    .Render()
```

## Image Save Formats

Without an `UploadUrl`, images stay on the client. `SaveFormat` chooses between Blob (object URL) and Base64 (embedded data URI). Each format has its own trade-offs.

### Blob Format (Recommended - Default)

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => e.SaveFormat(ImageSaveFormat.Blob))
    .Render()
```

### Base64 Format

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => e.SaveFormat(ImageSaveFormat.Base64))
    .Render()
```

| `SaveFormat` | Resulting `src` | Survives save and reload? |
| --- | --- | --- |
| `Blob` (default) | `blob:https://app/...` object URL | Valid only in the current page. Use for previews, or replace sources before saving. |
| `Base64` | `data:image/png;base64,...` | Yes. The HTML is about 1.33 times the file size. |

For persistent content in production, set `UploadUrl` and `ImageUrl` so the document stores server URLs.

## Limitations of Base64 and Blob

### Base64 Limitations

| Issue | Impact | Solution |
|-------|--------|----------|
| File size increase | 33% larger than original | Compress images first |
| Email compatibility | Large Base64 breaks email clients | Use URLs for emails |
| Performance | Slower parsing with many images | Limit to < 5 images per document |
| Mobile concerns | Large payload on mobile devices | Use Blob format for mobile apps |
| Debugging | Hard to inspect in dev tools | Use Blob for development |

### Blob Limitations

| Issue | Impact | Solution |
|-------|--------|----------|
| Page-bound URL | `blob:` URLs are valid only in the page that created them | Upload to a server before saving |
| Cross-domain issues | CORS restrictions on remote files | Configure CORS headers |
| Temporary files | Need cleanup mechanism | Implement file lifecycle management |
| Session dependency | Files tied to session | Persist files properly |

## Dimension

`Dimension` sets the default size and limits of images. Specify width and height as CSS strings (`"300px"`, `"auto"`) or numbers (pixels).

| Key | Description |
| --- | --- |
| `width`, `height` | Default size applied to images inserted from the dialog. Pixel values (a number or `"300px"`) are applied; `"auto"` inserts the image at its natural size. |
| `minWidth`, `minHeight` | Lower bound for the resize handles. |
| `maxWidth`, `maxHeight` | Upper limits (`null` by default). Constrain rendered size with CSS such as `.e-richtexteditor-ui img { max-width: 100%; }`. |

Default: `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.imageSettingsDimension = new { width = 300, height = "auto", minWidth = 50, minHeight = 50 };
    ViewBag.toolbarSettingsItems = new string[] { "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "Image", "Link", "Table" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => e.Dimension(ViewBag.imageSettingsDimension))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

`Dimension` is a plain object. When you change it at runtime, assign the whole object.

## Image Display Options

`Display` controls how new images are placed in the content.

**Display modes:**
- `Inline` (default): the image flows within the current text line.
- `Break`: the image is placed on its own line.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "Image" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => e.Display(ImageDisplayMode.Break))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

Users can switch an existing image between inline and block with the `Display` item in the image quick toolbar, or in code with `editor.commands().image().display('block').apply()`.

## Image Resizing

`Resize` shows resize handles on a selected image. The default is `true`. The aspect ratio is kept and `minWidth` / `minHeight` from `Dimension` are honored.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => { e.Resize(true); e.Dimension(ViewBag.imageSettingsDimension); })
    .Render()
```

Track resizing with the `ResizeStart`, `Resizing` and `ResizeStop` events. They are raised for images, videos and the editor resize grip, so check `args.element`.

| Event | Fields |
| --- | --- |
| `ResizeStart` | `element`, `width`, `height`, `cancel` (set `true` to stop) |
| `Resizing` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |
| `ResizeStop` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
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

## Image Quick Toolbar

Clicking an image selects it and opens the image quick toolbar. It gives direct access to common image operations without a separate dialog.

Default `QuickToolbarSettings.Image`:
`AltText`, `Caption`, `|`, `Align`, `Display`, `WrapText`, `|`, `Dimension`, `Replace`, `Remove`.

### Available Quick Toolbar Items

| Item | Action |
| --- | --- |
| `AltText` | Opens a dialog to set the alternative text |
| `Caption` | Adds or removes a caption below the image |
| `Align` | Dropdown: Align Left, Center, Right |
| `Display` | Dropdown: Inline, Break |
| `WrapText` | Dropdown: Wrap Left, Wrap Right |
| `Dimension` | Opens a dialog to set width and height |
| `Replace` | Opens a dialog to replace the source (raises `FileRemoving` first) |
| `Remove` | Deletes the image |
| `\|` | Separator |

### Caption

The caption is rendered as a `<figcaption>` inside a `<figure>`.

```html
<figure>
    <img src="image.png" alt="Sample" class="e-img-inline" />
    <figcaption>Image Caption Text</figcaption>
</figure>
```

```javascript
editor.commands().image().caption().apply();
```

### Alt Text

Use `AltText` to add descriptive alternative text that screen readers read.

```javascript
editor.commands().image().altText('Team photo').apply();
```

### Replace

Use `Replace` to swap the selected image for a new file or address.

```javascript
editor.commands().image().replace('https://example.com/new.png').apply();
```

The `replace` command swaps the source directly. The `Replace` dialog raises `FileRemoving` first.

### Text Wrap

`WrapText` lets text flow to the left or right of the image.

```javascript
editor.commands().image().wrapText('left').apply();   // 'left' | 'right' | 'none'
```

### Alignment

```javascript
editor.commands().image().align('center').apply();    // 'left' | 'center' | 'right' | 'none'
```

### Remove

```javascript
editor.commands().image().remove().apply();
```

### Customizing Quick Toolbar Items

Set `QuickToolbarSettings.Image` to show only the items you need.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.quickToolbarSettingsImage = new string[] { "AltText", "Caption", "|", "Align", "|", "Replace", "Remove" };
    ViewBag.toolbarSettingsItems = new string[] { "Image" };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .QuickToolbarSettings(e => e.Image(ViewBag.quickToolbarSettingsImage))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

`commands().image()` methods. Each returns the builder; finish with `apply()`. They act on the selected image, except `insertImage` and `updateImage` with `target`.

| Method | Arguments |
| --- | --- |
| `insertImage(payload)` | `src` (required), `alt`, `title`, `width`, `height`, `display`, `attributes` |
| `updateImage(payload)` | `target` (`{ src, id }`), `src`, `alt`, `title`, `width`, `height` (`null` clears), `display`, `attributes` |
| `altText(alt)` | `string` |
| `caption()` | Toggles the caption |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` |
| `display(mode)` | `'block' \| 'inline'` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` |
| `dimension(width, height)` | `number \| null`, `number \| null` |
| `replace(src)` | `string` |
| `remove()` | none |

```javascript
editor.commands().image().dimension(320, 240).apply();
editor.commands().image().updateImage({ target: { src: '/old.png' }, src: '/new.png', alt: 'New' }).apply();
```

## Remote Image Upload

Remote upload stores images on your server. Set `UploadUrl` to the endpoint that receives the file, `ImageUrl` to the public base address, and `RemoveUrl` to the endpoint that deletes a file the user removes from the dialog's file list.

### Writing an Endpoint for Image Upload

The editor sends a `POST` request in `multipart/form-data` format. The file is in the form field named `UploadFiles`. Any 2xx status is a success. When `ImageUrl` is set, the image source is `ImageUrl` plus the file name.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image })
    .ImageSettings(e => { e.UploadUrl("/Home/SaveFile"); e.RemoveUrl("/Home/RemoveFile"); e.ImageUrl("/uploads/"); e.AllowedTypes(ViewBag.imageSettingsAllowedTypes); e.MaxFileSize(5242880); })
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Render()
```

**Controller (HomeController.cs)**

```csharp
using System.IO;
using System.Web;
using System.Web.Mvc;

public class HomeController : Controller
{
    private static readonly string[] AllowedExtensions = { ".jpg", ".jpeg", ".png", ".gif" };

    public ActionResult Index()
    {
        ViewBag.imageSettingsAllowedTypes = AllowedExtensions;
        ViewBag.toolbarSettingsItems = new string[] { "Image" };
        return View();
    }

    [HttpPost]
    public ActionResult SaveFile(HttpPostedFileBase UploadFiles)
    {
        if (UploadFiles == null || UploadFiles.ContentLength == 0)
        {
            return new HttpStatusCodeResult(400, "No file provided");
        }

        // Use only the file name part and validate the extension.
        string fileName = Path.GetFileName(UploadFiles.FileName);
        string extension = Path.GetExtension(fileName).ToLowerInvariant();
        if (System.Array.IndexOf(AllowedExtensions, extension) < 0)
        {
            return new HttpStatusCodeResult(400, "File type not allowed");
        }

        string uploadsPath = Server.MapPath("~/uploads");
        Directory.CreateDirectory(uploadsPath);
        UploadFiles.SaveAs(Path.Combine(uploadsPath, fileName));
        return new HttpStatusCodeResult(200);
    }

    [HttpPost]
    public ActionResult RemoveFile(string[] fileNames)
    {
        if (fileNames != null)
        {
            foreach (string name in fileNames)
            {
                string path = Path.Combine(Server.MapPath("~/uploads"), Path.GetFileName(name));
                if (System.IO.File.Exists(path))
                {
                    System.IO.File.Delete(path);
                }
            }
        }
        return new HttpStatusCodeResult(200);
    }
}
```

N> `RemoveUrl` is called when the user removes an uploaded file from the dialog's file list. Deleting an image from the document (quick toolbar `Remove`, Backspace, `remove()` command) or replacing it does not call it. Clean up orphaned server files on your side, for example by comparing media URLs in the saved HTML.

For files larger than the request limit set in `Web.config`, raise `maxRequestLength` (KB) and `maxAllowedContentLength` (bytes):

```xml
<system.web>
  <httpRuntime maxRequestLength="10240" />
</system.web>
<system.webServer>
  <security>
    <requestFiltering>
      <requestLimits maxAllowedContentLength="10485760" />
    </requestFiltering>
  </security>
</system.webServer>
```

### Rename Images Before Inserting

Rename the file on the server so every upload follows your naming standard. Leave `ImageUrl` unset and make the server return the final address as JSON, such as `{ "url": "/uploads/img-20250101120000000.png" }`. The editor reads the property `url`, `fileSource`, `location` or `link` for images pasted or dropped into the editing area (the value must start with `http://`, `https://` or `/`). For the Insert Image dialog, copy the address into `args.file.fileSource` in `FileUploadSuccess`.

**Controller (HomeController.cs)**

```csharp
[HttpPost]
public ActionResult SaveFile(HttpPostedFileBase UploadFiles)
{
    if (UploadFiles == null || UploadFiles.ContentLength == 0)
    {
        return new HttpStatusCodeResult(400, "No file provided");
    }

    string extension = Path.GetExtension(Path.GetFileName(UploadFiles.FileName)).ToLowerInvariant();
    if (System.Array.IndexOf(AllowedExtensions, extension) < 0)
    {
        return new HttpStatusCodeResult(400, "File type not allowed");
    }

    string newFileName = "img-" + System.DateTime.UtcNow.ToString("yyyyMMddHHmmssfff") + extension;
    string uploadsPath = Server.MapPath("~/uploads");
    Directory.CreateDirectory(uploadsPath);
    UploadFiles.SaveAs(Path.Combine(uploadsPath, newFileName));

    return Json(new { url = "/uploads/" + newFileName });
}
```

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => e.UploadUrl("/Home/SaveFile"))
    .FileUploadSuccess("onFileUploadSuccess")
    .Render()

<script>
    function onFileUploadSuccess(args) {
        if (args.operation !== 'upload') { return; }
        var xhr = args.e && args.e.target;
        try {
            var body = JSON.parse((xhr && xhr.responseText) || '{}');
            if (typeof body.url === 'string') {
                args.file.fileSource = body.url;
            }
        } catch (err) {
            // A response that is not JSON raises FileUploadFailed.
        }
    }
</script>
```

When `ImageUrl` is set instead, assign the server's file name to `args.file.name` in `FileUploadSuccess`; the editor then uses `ImageUrl` plus `args.file.name`.

### Secure Image Upload with Authentication

Use the `FileUploading` event to add a header or form data to the upload request, and validate it on the server. Both the dialog and the paste or drop path support `customFormData`. `setRequestHeader` works once the request is opened, so guard it:

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ImageSettings(e => { e.UploadUrl("/Home/SaveSecureFile"); e.ImageUrl("/uploads/"); })
    .FileUploading("onFileUploading")
    .Render()

<script>
    function onFileUploading(args) {
        var xhr = args.currentRequest;
        if (xhr && xhr.readyState === XMLHttpRequest.OPENED) {
            xhr.setRequestHeader('Authorization', 'Bearer YOUR_ACCESS_TOKEN');
        } else {
            // The request is not opened yet for pasted or dropped images; send the token as form data.
            args.customFormData = (args.customFormData || []).concat([{ access_token: 'YOUR_ACCESS_TOKEN' }]);
        }
    }
</script>
```

**Controller (HomeController.cs)**

```csharp
[HttpPost]
public ActionResult SaveSecureFile(HttpPostedFileBase UploadFiles)
{
    string authorization = Request.Headers["Authorization"];
    string formToken = Request.Form["access_token"];
    if (string.IsNullOrEmpty(authorization) && string.IsNullOrEmpty(formToken))
    {
        return new HttpStatusCodeResult(401, "Authorization missing");
    }

    // Validate the token here (JWT, API key or session id).

    if (UploadFiles == null || UploadFiles.ContentLength == 0)
    {
        return new HttpStatusCodeResult(400, "No file provided");
    }

    string fileName = Path.GetFileName(UploadFiles.FileName);
    if (fileName.Length > 255)
    {
        return new HttpStatusCodeResult(400, "File name too long");
    }

    string uploadsPath = Server.MapPath("~/uploads");
    Directory.CreateDirectory(uploadsPath);
    UploadFiles.SaveAs(Path.Combine(uploadsPath, fileName));
    return new HttpStatusCodeResult(200);
}
```

Use a token that comes from your own server session. Keep real tokens out of page source.

## API Reference

### ImageSettings

Configure with `.ImageSettings(e => { ... })`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `AllowedTypes` | `string[]` | `['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp']` | Image file extensions accepted when selecting, dropping, pasting or uploading |
| `Dimension` | `object` | `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }` | Default size and limits |
| `Display` | `ImageDisplayMode` | `Inline` | `Inline` places the image in the text flow; `Break` places it on its own line |
| `ImageUrl` | `string` | `null` | Public base URL. With `/uploads/images/` and the file `sample.png`, the source is `/uploads/images/sample.png` |
| `MaxFileSize` | `number` | `30000000` | Maximum file size in bytes |
| `RemoveUrl` | `string` | `null` | Endpoint that removes an uploaded file |
| `Resize` | `bool` | `true` | Shows resize handles on a selected image |
| `SaveFormat` | `ImageSaveFormat` | `Blob` | Local source format when `UploadUrl` is empty: `Blob` or `Base64` |
| `UploadUrl` | `string` | `null` | Endpoint that receives image files. When empty, `SaveFormat` decides the local source |

### ImageSaveFormat

- `Blob`: creates a temporary object URL for the image.
- `Base64`: embeds the image as a Base64 data URL.

### ImageDisplayMode

- `Inline`: places the image within the current text flow.
- `Break`: places the image on a separate line.

### Image quick toolbar items

`AltText`, `Caption`, `Align`, `Display`, `WrapText`, `Dimension`, `Replace`, `Remove`, the separator `|`, and custom items (an object with an `actionId`). Set them with `QuickToolbarSettings.Image`.

### Related

- File events (`FileSelected`, `BeforeFileUpload`, `FileUploading`, `FileUploadSuccess`, `FileUploadFailed`, `FileRemoving`): see [file-upload.md](file-upload.md) and [media.md](media.md).
