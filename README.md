# MangaTextEraser

Detect dialogue text in manga pages with a custom YOLOv5 model and fill the detected regions with white. The output can then be edited and typeset with a translation. This project locates text; it does not read or translate it.

This repository contains the Flask backend and trained weights. The web page templates are missing, so the browser upload page is not available here. Use the `/process` endpoint below to submit an image.

## How it works

1. Read a PNG or JPEG and convert it to RGB.
2. Detect text regions with `models/custom_model.pt`, loaded through PyTorch Hub.
3. Create a rectangular mask from the detected boxes and fill it with white.
4. Return the result as a base64-encoded PNG in a JSON response.

White fill works best on plain speech bubbles. It can cover artwork or leave visible rectangles on shaded and textured backgrounds; the app does not reconstruct the background.

## Run locally

Requires Python 3.11 or later and [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/chautanphat/MangaTextEraser.git
cd MangaTextEraser
uv sync --locked
uv run --locked python main.py
```

The Flask development server listens on port `5000`. The model file is included in the repository. On first startup, PyTorch Hub downloads YOLOv5 code and may need additional dependencies. That download is not pinned by `uv.lock`.

Opening `/` currently raises `TemplateNotFound` because `templates/index.html` is absent. This does not prevent using `/process` if the model loads successfully. If model loading fails, the server still starts, but `/process` returns HTTP 500; check the startup log for the cause.

## Process an image

Send one image per request using the multipart field `image`. Accepted filename extensions are `.png`, `.jpg`, and `.jpeg`.

```sh
curl -F "image=@page.png" http://127.0.0.1:5000/process -o result.json
```

In Windows PowerShell, use `curl.exe` in place of `curl`.

A successful response has this shape:

```json
{
  "success": true,
  "processed_image": "data:image/png;base64,..."
}
```

Save the returned image from `result.json`:

```sh
uv run --locked python -c "import base64, json; from pathlib import Path; data = json.loads(Path('result.json').read_text()); Path('page-clean.png').write_bytes(base64.b64decode(data['processed_image'].split(',', 1)[1]))"
```

Errors are returned as `{"error": "..."}`. Missing uploads, empty filenames, and unsupported extensions return HTTP 400. Model or image-processing failures return HTTP 500.

## Files

| Path | Purpose |
| --- | --- |
| `main.py` | Starts the Flask server on port 5000. |
| `app.py` | Loads the model and handles image-processing requests. |
| `manga_utils.py` | Converts images to RGB and builds the detection mask. |
| `_utils.py` | Alternate helper with two-pixel mask padding; not imported by the app. |
| `models/custom_model.pt` | Trained YOLOv5 weights. |
| `pyproject.toml`, `uv.lock` | Python dependencies and locked versions. |

Training data, training scripts, and web templates are not bundled in this version. The [team repository](https://github.com/lftroq/MangaTextEraser) contains the training materials and a separate web implementation with batch upload, previews, and downloads. Its routes and fill behavior differ from this backend.

## Reports and demo

The original Vietnamese team reports are included without edits:

- [Technical report](TechnicalReport.pdf): data collection, label generation, YOLOv5 training, and evaluation.
- [Software design report](SoftwareDesignReport.pdf): requirements, diagrams, interface designs, and testing.
- [Report notes](docs/REPORT_NOTES.md): sources, reported results, and differences between the reports and this repository.
- [Team demo video](https://github.com/lftroq/MangaTextEraser/blob/1296f7e66f0e1a1b0279e011f61af3313326657f/demo.mp4): demonstrates the separate team web app.

## Team

Developed as a group project at Trần Đại Nghĩa High School for the Gifted, class 12CTin, by Vũ Gia Bảo, Trương Hoàng Long, Châu Tấn Phát, Đào Tuấn Sơn, Nguyễn Thị Phương Thảo, Lê Minh Tiến, and Lê Phú Trọng.

The reports and project background come from [Lê Phú Trọng's repository](https://github.com/lftroq/MangaTextEraser). See the report notes for the exact source revision.
