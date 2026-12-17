# File Preview — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Opening a File Preview](#opening-a-file-preview)
- [Supported File Types](#supported-file-types)
- [File Types the Assistant Can Create](#file-types-the-assistant-can-create)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Limitations](#limitations)

---

## Overview

When the assistant generates a file, the response shows a file card. Clicking the card opens the file in a preview pane beside the conversation when the file type can be previewed. The preview depends on the extension and MIME type of the file, not on a property. Source: UG page "File preview in AI AssistView".

## Opening a File Preview

The file card shows the file name and its kind, for example `Markdown · MD`. Your own backend adds a generated file to the running response with the `addResponseFile` method, which takes the `name`, `size`, `mimeType` and `url` of the file. Click the card to open the preview pane; its close button removes the pane.

```javascript
assistObj.addResponseFile({
    name: 'report.md',
    size: 2048,
    mimeType: 'text/markdown',
    url: '/files/report.md'
});
```

## Supported File Types

A type is matched by its MIME type and extension.

| Handling | File types | Behavior |
|---|---|---|
| Preview: PDF | `.pdf`, `application/pdf` | Shown in the pane. |
| Preview: image | `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, any `image/*` type | Shown in the pane. |
| Preview: Markdown | `.md`, `.markdown`, `text/markdown` | Shown as rendered Markdown, with a **Code** tab for the source and a **Preview** tab that returns to the rendered view. |
| Preview: HTML | `.html`, `.htm`, `text/html` | Shown as a rendered page, with a **Code** tab for the source and a **Preview** tab that returns to the rendered view. |
| Preview: text | `.txt`, `.csv`, `.json`, `.log`, `.xml`, any `text/*`, JSON or XML type | Shown as text. |
| New browser tab | `.docx`, `.xlsx`, `.pptx`, `.zip`, `.bin` | Opened in a new tab instead of the pane. |
| Download only | Any other type | The pane says the file type cannot be previewed; use the download action. |

If a file's link has expired or cannot be loaded, the preview shows a message and the file can still be downloaded.

## File Types the Assistant Can Create

The built-in `create_file` tool creates files in these formats: `md`, `txt`, `csv`, `json`, `xml`, `html` and `svg`. The tool writes text content only, up to 512 KB; PDF, DOCX, XLSX and image files are not generated. Each created file is added to the response as a file card with the MIME type of its format.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .Created("onCreated")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Description |
|---|---|---|
| `addResponseFile` | Method | Adds a file card to the running response (`name`, `size`, `mimeType`, `url`). |

## Limitations

- The UG sample adds HTML, JSON and SVG files from a button click; the snippet above shows only the setup.
- Names checked against `src/ai-assistview`: `addResponseFile`.
