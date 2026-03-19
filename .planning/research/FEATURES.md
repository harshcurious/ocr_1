# Features: OCR App

## Table Stakes (Must Have)

These are expected features — without them, users won't consider it functional.

### Image Input
- **Load image files** — Support PNG, JPG, JPEG, BMP, TIFF formats
- **Drag and drop** (if GUI) — Or file path argument (CLI)
- **Image preview** — Show the loaded image before processing

### OCR Processing
- **Extract text from image** — Core functionality
- **Language selection** — English default, ability to specify others
- **Progress indication** — Show when processing

### Output
- **Display extracted text** — Console output or GUI text area
- **Copy to clipboard** — One-click copy
- **Save to file** — Export text as .txt

## Differentiators (Competitive Advantage)

Features that make this app stand out.

### Image Enhancement
- **Automatic preprocessing** — Improve scan quality (contrast, threshold)
- **Deskew** — Correct rotated images
- **Noise reduction** — Clean up scanned documents

### Output Options
- **PDF export** — Convert image + OCR text to searchable PDF
- **Format preservation** — Basic layout detection (paragraphs, columns)
- **Confidence scores** — Show which words were recognized with low confidence

### User Experience
- **Batch processing** — OCR multiple images at once
- **History** — Remember previous extractions
- **Dark mode** (if GUI) — Easier on eyes

## Anti-Features (Deliberately NOT Building)

These are out of scope — explicitly excluding to prevent scope creep.

| Feature | Reason for Exclusion |
|---------|---------------------|
| Handwriting recognition | Requires specialized ML models, much harder |
| Multi-page PDF processing | Adds significant complexity |
| Language auto-detection | Adds dependencies, not requested |
| Cloud OCR API | Adds costs, defeats "simple" goal |
| Mobile app | Different platform, future work |
| Real-time OCR from camera | Complex, different use case |
| Table/data extraction | Layout analysis is complex |
| OCR from screenshots | Can add later if needed |

## Feature Complexity

| Feature | Complexity | Dependencies |
|---------|------------|--------------|
| Basic image load + OCR | Low | pytesseract, Pillow |
| Copy to clipboard | Low | pyperclip (or tkinter) |
| Save to file | Low | Built-in |
| Image preprocessing | Medium | OpenCV |
| Batch processing | Medium | Path handling |
| Multiple formats | Medium | Format libraries |

## Dependencies Between Features

```
Image Load → OCR Process → Display/Copy/Save

Image Enhancement (optional preprocessing) → OCR Process
```

Basic flow doesn't need enhancement. Enhancement improves quality but adds complexity.
