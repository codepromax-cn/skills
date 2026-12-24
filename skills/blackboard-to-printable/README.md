# Blackboard to Printable

[English](README.md) | [简体中文](README_zh.md)

Convert classroom blackboard, greenboard, or whiteboard photos into clean, black-on-white printable PNG images at 300 DPI. Preserves original handwriting, mathematical formulas, and sketches without OCR hallucinations or distorted layouts.

## Example

| Original Photo (Before) | Printable Output (After) |
| :---: | :---: |
| ![Original Blackboard Photo](https://raw.githubusercontent.com/codepromax-cn/skills/main/skills/blackboard-to-printable/assets/example-input.jpg) | ![Clean Printable Output](https://raw.githubusercontent.com/codepromax-cn/skills/main/skills/blackboard-to-printable/assets/example-output.jpg) |

## Install

Install this skill into your AI coding assistant:

```sh
# Auto-detects your active agent (Cursor, Antigravity, Claude Code, etc.)
npx skills add codepromax-cn/skills --skill blackboard-to-printable

# Or install user-wide globally
npx skills add codepromax-cn/skills --skill blackboard-to-printable -g
```

## Standalone CLI Usage (Without an Agent)

You can also run the bundled Python converter script directly from your terminal.

### 1. Requirements

Requires Python 3.8+ with Pillow and NumPy:

```sh
pip install -r requirements.txt
# or: pip install "Pillow>=10.0.0" "numpy>=1.24.0"
```

### 2. Run the Converter

```sh
# Basic usage (auto-detects board type, generates a 300 DPI printable PNG)
python3 scripts/blackboard_to_printable.py lecture.jpg --out-dir ./output

# Custom output base name and threshold tuning for faint chalk
python3 scripts/blackboard_to_printable.py photo.jpg --name math_lecture_01 --thresh-offset 5

# Force whiteboard mode
python3 scripts/blackboard_to_printable.py whiteboard.png --mode whiteboard

# Additionally export a 300 DPI A4 PDF next to the PNG
python3 scripts/blackboard_to_printable.py photo.jpg --pdf --orientation portrait
```

The PNG carries 300 DPI metadata, and the long side is capped at 2500 px — exactly A4 width at 300 DPI. A typical phone photo prints at full A4 width at native resolution; a low-resolution source gets scaled up by the print dialog. Print in black-and-white for the lowest ink use—the background is already pure white.

### 3. CLI Options Reference

| Option | Default | Description |
| :--- | :--- | :--- |
| `input` | *(required)* | Path to source photo (JPG, PNG, HEIC, WEBP, etc.). |
| `--out-dir` | `.` | Target output directory. |
| `--name` | `None` | Base filename stem for outputs (defaults to input filename stem). |
| `--mode` | `auto` | Board classification: `auto` (auto-detects background tone), `blackboard`, or `whiteboard`. |
| `--thresh-offset`| `15` | Threshold adjustment (+ lowers sensitivity, - increases sensitivity for faint chalk). |
| `--orientation` | `auto` | A4 PDF page orientation (only used with `--pdf`): `auto` (matches image aspect ratio), `landscape`, or `portrait`. |
| `--no-deskew` | `False` | Skip automatic horizontal line tilt straightening. |
| `--pdf` | `False` | Additionally write a 300 DPI A4 PDF next to the PNG. |

## Core Processing Pipeline

1. **Flat-Field Illumination Correction**: Uses large-radius Gaussian blur ($\text{radius} = \max(w, h) / 15$) to isolate uneven lighting, glare spots, and shadows.
2. **Stroke Contrast Isolation**: Evaluates local luminance differences ($G - B$ for chalk on dark board, $B - G$ for marker on light whiteboard).
3. **Adaptive Otsu Thresholding**: Pure NumPy Otsu global thresholding with tuneable sensitivity offset.
4. **Morphological Opening**: $3\times 3$ erode-dilate filter eliminates chalk powder dust and specular noise specks.
5. **Projection Deskewing**: Row projection variance search rotates tilted writing horizontal.
6. **Print-Ready PNG Export**: Crisp black strokes on a pure white page, written with 300 DPI metadata so a full-size photo prints at A4 width.

## Agent Instructions

For the complete agent prompt loaded by AI coding assistants, see [`SKILL.md`](SKILL.md).

## License

[MIT License](LICENSE.md)
