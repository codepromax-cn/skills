---
name: blackboard-to-printable
slug: blackboard-to-printable
displayName: Blackboard to Printable
version: 1.0.2
description: "Turn classroom blackboard, greenboard, or whiteboard photos into clean, black-on-white printable PNG images at 300 DPI. Preserves original handwriting, diagrams, and layout without OCR errors or hallucinations. Applies Gaussian flat-field illumination correction, adaptive Otsu thresholding, speckle noise reduction, and projection-based deskew."
summary: "Turn blackboard and whiteboard photos into clean, black-on-white printable PNGs at 300 DPI — no OCR, no hallucinated handwriting."
homepage: https://github.com/codepromax-cn/skills/tree/main/skills/blackboard-to-printable
license: MIT
category: document-processing
tags:
  - blackboard
  - whiteboard
  - printable
  - pdf
  - image-processing
language: en
---

# Blackboard to Printable

Convert photos of classroom blackboards, greenboards, or whiteboards into high-contrast, black-strokes-on-white-background printable documents. The process preserves authentic handwriting, complex mathematical formulas, and hand-drawn diagrams exactly as written—without OCR distortion, artificial transcription, or hallucinated content.

## When to use

- **Chalkboard & whiteboard notes**: Converting lecture board photos, classroom discussions, or conference whiteboards into clean handouts.
- **Ink-saving printing**: Removing dark blackboard backgrounds, uneven room lighting, shadows, and dirty eraser smudges so notes print clearly without draining ink.
- **Diagrams & complex notation**: Preserving custom math symbols, chemical structures, circuit diagrams, geometric sketches, and spatial layouts that OCR fails to parse.
- **Batch study material prep**: Converting lecture photo sets into a uniform set of high-contrast 300 DPI PNG handouts that print consistently.

## When not to use

- **Editable text required**: When the user explicitly requests editable text (LaTeX, Word `.docx`, or Markdown transcription), use OCR or transcription tools instead.
- **Standard printed documents**: For flatbed-scanned typed paper or office forms, use standard document binarization tools.

## Core processing pipeline

1. **Orientation & Dimension Normalization**: Reads image with EXIF orientation correction via `ImageOps.exif_transpose`, converts to grayscale, and scales the longest side to 2500 px to maintain high fidelity while ensuring fast, memory-efficient processing.
2. **Flat-Field Illumination Correction**: Applies a large-radius Gaussian blur ($\text{radius} = \max(w, h) / 15$) to estimate uneven lighting, corner vignetting, glare spots, and background shading.
3. **Contrast Stroke Extraction**:
   - **Blackboard mode** (chalk brighter than board): $\text{strokes} = \max(G - B, 0)$
   - **Whiteboard mode** (marker darker than board): $\text{strokes} = \max(B - G, 0)$
   - **Auto detection**: Evaluates background luminance to select mode automatically.
   - Normalizes contrast against the 99.5th percentile to guard against extreme specular highlights.
4. **Adaptive Otsu Thresholding**: Calculates global separation threshold using Otsu's method and applies a configurable offset (default `+15`) to suppress faint ghosting and chalk haze.
5. **Morphological Noise Cleaning**: Applies morphological opening ($3\times 3$ erode then dilate) to strip isolated dust particles, chalk powder specks, and minor reflections while retaining fine stroke connections.
6. **Projection Skew Correction**: Evaluates row-sum projection profile variance across small rotation angles ($[-5.0^\circ, +5.0^\circ]$ at $0.2^\circ$ steps) to detect horizontal text baseline alignment and rotate the image straight.
7. **Print-Ready PNG**: Inverts the binary mask to generate crisp black strokes on a clean white page, and writes the image with 300 DPI metadata. Because the long side is capped at 2500 px — exactly A4 width at 300 DPI — a typical phone photo prints at full A4 width without upscaling; lower-resolution sources are scaled up by the print dialog. A 300 DPI A4 PDF is available on request with `--pdf`.

## Quick start

### Dependencies

Requires Python 3.8+ with Pillow and NumPy:

```sh
pip install -r requirements.txt
# or: pip install "Pillow>=10.0.0" "numpy>=1.24.0"
```

### Command line

Run the bundled conversion script [blackboard_to_printable.py](scripts/blackboard_to_printable.py):

```sh
# Basic usage (auto-detects board type, generates a 300 DPI printable PNG)
python3 scripts/blackboard_to_printable.py lecture_photo.jpg --out-dir ./output

# Custom output base name and threshold tuning for faint chalk
python3 scripts/blackboard_to_printable.py photo.jpg --name math_lecture_01 --thresh-offset 5

# Force whiteboard mode
python3 scripts/blackboard_to_printable.py whiteboard.png --mode whiteboard

# Additionally export a 300 DPI A4 PDF next to the PNG
python3 scripts/blackboard_to_printable.py photo.jpg --pdf --orientation portrait
```

### Printing

The PNG carries 300 DPI metadata, and the long side is capped at 2500 px — which is exactly A4 width at 300 DPI. A typical phone photo therefore prints at full A4 width at native resolution; a low-resolution source will be scaled up by the print dialog. Print in **black-and-white / grayscale** for the lowest ink use—the background is already pure white, so no dark board area is being fed to the printer.

### Python API

```python
from scripts.blackboard_to_printable import convert

result = convert(
    input_path="blackboard.jpg",
    out_png="output/lecture-printable.png",
    thresh_offset=15,
    deskew=True,
    mode="auto",         # "auto", "blackboard", or "whiteboard"
)

print(f"Processed as {result['mode']}, deskewed by {result['angle']}°")
```

## CLI options & parameters

| Option | Default | Description |
| :--- | :--- | :--- |
| `input` | *(required)* | Path to source photo (JPEG, PNG, WEBP, HEIC, TIFF, etc.). |
| `--out-dir` | `.` | Target directory for generated output files. |
| `--name` | `None` | Custom base filename (defaults to input file stem). |
| `--mode` | `auto` | Board classification: `auto` (auto-detect by luminance), `blackboard`, or `whiteboard`. |
| `--thresh-offset` | `15` | Otsu threshold offset. Lower (e.g. `5`) for faint strokes; raise (e.g. `25`–`35`) to suppress heavy haze/reflections. |
| `--orientation` | `auto` | A4 PDF page orientation (only used with `--pdf`): `auto` (matches image aspect ratio), `landscape`, or `portrait`. |
| `--max-side` | `2500` | Maximum pixel dimension for downscaling before processing. |
| `--no-deskew` | `False` | Disable automatic projection deskewing. |
| `--pdf` | `False` | Additionally write a 300 DPI A4 PDF next to the PNG. |

## Tuning guide

- **Faint or thin chalk strokes**: Set `--thresh-offset 5` or `--thresh-offset 8` to capture low-contrast handwriting.
- **Heavy reflections or chalk powder haze**: Increase `--thresh-offset 25` to `--thresh-offset 35` to clear stubborn background haze.
- **Mixed or unusual lighting**: If auto-detection chooses the wrong board type due to extreme backlighting, explicitly specify `--mode blackboard` or `--mode whiteboard`.
- **Pre-straightened photos**: If the image was already captured with a document scanner app or tripod, pass `--no-deskew` to skip rotational re-sampling.

## Bundled resources

- [scripts/blackboard_to_printable.py](scripts/blackboard_to_printable.py): Standalone CLI tool and reusable conversion library.
- [requirements.txt](requirements.txt): Minimal Python package specifications (`Pillow`, `numpy`).
