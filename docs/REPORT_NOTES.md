# Report notes

The PDFs are the team's original Vietnamese project reports and are included unchanged. The notes below describe the team's training work and the implementation in this repository.

## Original documents

| Document | Contents |
| --- | --- |
| [TechnicalReport.pdf](../TechnicalReport.pdf) | Data collection, difference-based annotation, model training, evaluation, and example outputs. |
| [SoftwareDesignReport.pdf](../SoftwareDesignReport.pdf) | Functional requirements, use-case/activity/component diagrams, wireframes, and testing. |

## Training described in the technical report

The report describes collecting manga pages and manually removing dialogue in reference copies. Differences between each original and edited image are grouped into regions, then converted to YOLO bounding-box labels for the single `text` class. This avoids transcribing the text during annotation.

The historical training setup is recorded in sections 2.4 and 4.1:

| Item | Reported setup |
| --- | --- |
| Collected images | 225 |
| Training environment | Google Colab, with data stored in Google Drive |
| Starting weights | `yolov5s.pt` |
| Image size | 640 x 640 |
| Batch size | 16 |
| Epochs | 100 |
| Training / validation split | 80% / 20% |

Section 4.3 reports mAP of approximately 0.87 and says the model is not yet fully reliable. This is a result from the original report, not a new evaluation of this repository. The summary does not state an IoU threshold for that number. Section 4.4 separately describes trying the model on 25 pages from *Spy x Family*, chapter 108; those examples should not be treated as a separate measured benchmark.

The report's discussion of confidence thresholds does not configure this app. Here, `app.py` uses the detector's returned boxes without setting a custom confidence threshold.

## What this repository implements

The shared project has two implementations: the [backend in this repository](https://github.com/chautanphat/MangaTextEraser/tree/707ea84000874f93afc7f1e6cf5e3aa9f37a232b) and the [web app in a teammate's copy](https://github.com/lftroq/MangaTextEraser/tree/1296f7e66f0e1a1b0279e011f61af3313326657f).

| Area | This backend | Web app in teammate's copy |
| --- | --- | --- |
| Entry point | Root `main.py`, port 5000. | `MangaTextEraser/main.py`, port 3000. |
| Upload | `POST /process`, one multipart field named `image`. | `POST /` or `/final`, multiple files under `images[]`. |
| Result | JSON with a base64 PNG data URI. | Rendered HTML with original/processed image pairs encoded as JPEG. |
| Fill | White across every detected rectangle. | Samples a color at the top center of each box and fills boxes with confidence above 0.5. |
| Browser interface | `/` references `templates/index.html`, which is missing. | Includes templates, styles, scripts, preview and download controls. |
| Weights | `models/custom_model.pt`. | `MangaTextEraser/models/best.pt`. |
| Training materials | Not included. | Includes `AI/yolov5/`, data, and preprocessing scripts. |

Both implementations include the same trained weights under different filenames.

The software design report covers the full upload, preview, and download workflow. This repository contains the image-processing API; its browser templates are absent.

## API details

With the model loaded, `POST /process` accepts a PNG or JPEG under `image` and returns HTTP 200 with `success: true` and a `processed_image` data URI. It does not save the result to disk on the server.

| Condition | HTTP status | Error message |
| --- | --- | --- |
| Model failed to load | 500 | `Model is not loaded. Please ensure custom_model.pt is present in the models directory.` |
| Missing `image` field | 400 | `No image uploaded` |
| Empty filename | 400 | `No selected file` |
| Extension other than PNG/JPG/JPEG | 400 | `Invalid file format` |
| Image decoding or processing exception | 500 | The exception text. |

The model check runs before upload validation, so an unavailable model returns HTTP 500 even if the request is also missing an image. Allowed extensions are checked before Pillow attempts to decode the image.

`app.py` imports `manga_utils.py`. The two-pixel padding in `_utils.py` is not part of the active processing path. Despite the name `create_inpainting_mask`, the app fills the mask with white rather than running a background reconstruction algorithm.

## Running and reproducing results

The declared Python requirement is `>=3.11`. The lockfile includes Flask 3.1.0, PyTorch 2.6.0, and torchvision 0.21.0. The [README](../README.md#run-locally) uses the existing lockfile rather than a nonexistent `requirements.txt`.

PyTorch Hub fetches YOLOv5 separately from the Python lockfile. The app does not pin a YOLOv5 revision, and this repository does not contain the training dataset or an evaluation script. A locked Python environment alone is therefore insufficient to reproduce the original training run or its reported metrics. No new accuracy or speed measurements are claimed here.
