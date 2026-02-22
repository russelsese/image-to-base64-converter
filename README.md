# Image to Base64 Converter

A simple, single-file browser tool that converts images to Base64 and generates ready-to-use embed codes.

## Features

- **Upload** an image via file picker, drag-and-drop, or clipboard paste
- **Preview** the image directly in the browser
- **Copy** any of three output formats with one click:
  - Raw Base64 data URL string
  - Markdown embed (`![Alt text](data:...)`)
  - HTML `<img>` tag with inline Base64 source

## Usage

1. Open `index.html` in any modern browser — no server or dependencies required.
2. Provide an image using one of these methods:
   - Click the upload area to open the file picker
   - Drag and drop an image onto the upload area
   - Paste an image from your clipboard (`Ctrl+V` / `Cmd+V`)
3. The image preview and all three embed formats appear automatically.
4. Click the corresponding **Copy** button to copy the output you need.

## Output Formats

| Button | Output |
|---|---|
| Copy Base64 | Full `data:image/...;base64,...` string |
| Copy Markdown Embed | `![Alt text](data:image/...;base64,...)` |
| Copy HTML Embed | `<img src="data:image/...;base64,..." ... />` |

## Notes

- All processing happens client-side in the browser — no data is uploaded to any server.
- Accepts any image format supported by the browser (PNG, JPEG, GIF, WebP, SVG, etc.).
- Large images will produce large Base64 strings; be mindful of size limits when embedding in Markdown or HTML files.
