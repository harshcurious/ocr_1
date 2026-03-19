# Stack: OCR App

**Confidence:** High | **Last Updated:** 2026-03-19

## Recommended Stack

### Core OCR Engine

**Tesseract OCR** (v5.x) — The standard open-source OCR engine
- Python bindings via `pytesseract`
- Supports 100+ languages
- Best accuracy for printed text
- Requires system installation (`apt install tesseract-ocr`)

**Alternative: EasyOCR**
- Pure Python (no system dependencies)
- GPU acceleration support
- Slower but easier setup
- Good for hand-written text

**Recommendation:** Start with Tesseract — it's faster and more accurate for standard printed text.

### Image Preprocessing

**Pillow** (PIL Fork) — Image handling
```bash
pip install Pillow
```

Preprocessing libraries to consider:
- **OpenCV** (cv2) — Advanced image preprocessing (thresholding, deskewing)
- **pdf2image** — Convert PDFs to images first
- **scikit-image** — Scientific image processing

### Python CLI Framework

**Click** — Best choice for CLI applications
```bash
pip install click
```

**Alternative: argparse** — Built-in, no dependencies

### Project Structure

```
ocr_app/
├── main.py           # Entry point
├── ocr/
│   ├── __init__.py
│   ├── engine.py     # OCR processing
│   └── utils.py      # Image preprocessing
├── requirements.txt
└── README.md
```

## What NOT to Use

| Library | Reason |
|---------|--------|
| Google Cloud Vision API | Cloud dependency, costs money, overkill for simple use |
| AWS Textract | Same as above |
| ABBYY FineReader | Commercial, expensive |
| Tesseract v4 (old) | v5 has significant improvements |

## Dependencies

```txt
pytesseract>=0.3.10
Pillow>=10.0.0
click>=8.0.0
opencv-python>=4.8.0  # Optional, for preprocessing
```

## System Requirements

- Python 3.8+
- Tesseract OCR installed on system
- 4GB RAM minimum
- For best results: clean, high-resolution images
