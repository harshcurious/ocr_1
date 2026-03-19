# Research Summary: OCR App

**Project:** Simple OCR App in Python
**Date:** 2026-03-19
**Type:** Greenfield Project

## Stack

**Primary:** Tesseract OCR (v5.x) + pytesseract + Pillow
**CLI Framework:** Click
**Optional Enhancement:** OpenCV for preprocessing

### Key Dependencies
```txt
pytesseract>=0.3.10
Pillow>=10.0.0
click>=8.0.0
opencv-python>=4.8.0  # Optional
```

## Table Stakes

Core features users expect:
1. Load image files (PNG, JPG, BMP, TIFF)
2. Extract text using OCR
3. Display extracted text
4. Copy to clipboard
5. Save to file

## Differentiators

Features that add value beyond basic OCR:
1. Image preprocessing (contrast, threshold, deskew)
2. Batch processing (multiple images)
3. Multiple language support
4. Confidence scoring

## Watch Out For

1. **Tesseract not installed** — Check installation on startup
2. **Poor image quality** — Implement preprocessing pipeline
3. **No error handling** — Show actionable messages
4. **Memory issues** — Limit image size before processing
5. **Wrong orientation** — Auto-detect and rotate

## Architecture

Simple pipeline:
```
Input → Preprocess (optional) → OCR Engine → Output
```

Core components:
- Input Handler (image loading)
- Preprocessor (optional enhancement)
- OCR Engine (Tesseract wrapper)
- Output Handler (display/save/copy)

## Recommended Build Order

1. **Phase 1:** Core pipeline (load → OCR → display)
2. **Phase 2:** Output options (clipboard, file, multiple formats)
3. **Phase 3:** Enhancement (preprocessing, batch, language packs)
