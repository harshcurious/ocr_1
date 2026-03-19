# OCR App

## What This Is

A simple OCR (Optical Character Recognition) application built in Python that extracts text from images. Users can input images and receive the recognized text output.

## Core Value

Extract readable text from images accurately and quickly.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] User can load an image file
- [ ] User can extract text from the loaded image
- [ ] User can view the extracted text
- [ ] User can copy the extracted text to clipboard

### Out of Scope

- Multi-page document processing — too complex for v1
- Handwriting recognition — requires specialized models
- Language detection — not requested
- PDF OCR — image files only
- Cloud API integration — local processing only

## Context

Building a simple, standalone Python OCR tool. No web interface or API needed — CLI or simple GUI.

## Constraints

- **Tech Stack**: Python — requested by user
- **Simplicity**: Keep it simple, no over-engineering
- **Local Processing**: No cloud dependencies

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use Tesseract OCR | Mature, well-supported open-source OCR engine | — Pending |
| CLI-first approach | Fastest path to working OCR | — Pending |

---
*Last updated: 2026-03-19 after initialization*
