# Architecture: OCR App

## System Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Image     │────▶│    OCR      │────▶│    Output   │
│   Input     │     │   Engine    │     │   (Text)    │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  Preprocess │
                    │   (Optional)│
                    └─────────────┘
```

## Components

### 1. Input Handler
**Responsibility:** Load and validate image files

```
Input Handler
├── validate_format()     # Check file extension
├── load_image()          # Use Pillow to load
└── check_readable()      # Verify image is valid
```

**Input:** File path (string) or file object
**Output:** PIL Image object
**Dependencies:** Pillow

### 2. Preprocessor (Optional)
**Responsibility:** Enhance image quality for better OCR

```
Preprocessor
├── grayscale()           # Convert to B&W
├── denoise()             # Remove noise
├── threshold()           # Improve contrast
├── deskew()              # Correct rotation
└── resize()              # Scale for OCR engine
```

**Input:** PIL Image
**Output:** Enhanced PIL Image
**Dependencies:** OpenCV, Pillow
**Note:** Can be bypassed for simple use case

### 3. OCR Engine
**Responsibility:** Extract text from image

```
OCR Engine
├── extract_text()        # Main extraction
├── get_confidence()      # Per-word confidence
├── set_language()        # Configure language
└── get_version()        # Tesseract version info
```

**Input:** PIL Image, language code
**Output:** Extracted text (string)
**Dependencies:** pytesseract, Tesseract binary

### 4. Output Handler
**Responsibility:** Present or save results

```
Output Handler
├── print_text()         # Console output
├── copy_to_clipboard()  # System clipboard
├── save_to_file()       # Write .txt file
└── format_output()      # Clean up whitespace
```

**Input:** Extracted text
**Output:** Displayed/saved text
**Dependencies:** pyperclip (optional), built-in file I/O

## Data Flow

```
1. User provides image path
       ↓
2. Input Handler validates and loads image
       ↓
3. [Optional] Preprocessor enhances image
       ↓
4. OCR Engine extracts text using Tesseract
       ↓
5. Output Handler displays/saves text
```

## Build Order

### Phase 1: Core Pipeline
1. Input Handler (image loading)
2. Basic OCR Engine
3. Console output

### Phase 2: Output Options
1. Clipboard copy
2. File save
3. Multiple format support

### Phase 3: Enhancement (Optional)
1. Preprocessor
2. Image quality detection
3. Auto-enhancement

## CLI Architecture

```
ocr-app.py [OPTIONS] IMAGE_PATH

Options:
  --lang TEXT           Language code (default: eng)
  --output, -o FILE     Save to file
  --clipboard, -c       Copy to clipboard
  --preprocess          Apply image enhancement
  --help                Show help
```

## Error Handling

| Error | Handling |
|-------|----------|
| File not found | Show error, exit with code 1 |
| Unsupported format | List supported formats, exit |
| OCR failed | Show error, suggest --preprocess |
| Tesseract not installed | Show installation instructions |
