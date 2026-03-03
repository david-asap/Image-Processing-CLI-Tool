# 🖼️ Mini Image Editor — Command-Line Photoshop

A lightweight **command-line image processing tool** written in **C**, capable of loading, editing, and saving images in **PGM** (grayscale) and **PPM** (color) formats, both in ASCII and binary encoding.

> 📚 Built as a first-year university assignment — Politehnica University of Bucharest.

---

## ✨ Features

| Command | Description |
|---|---|
| `LOAD <file>` | Load a PGM/PPM image (P2, P3, P5, P6 formats) |
| `SELECT <x1> <y1> <x2> <y2>` | Select a rectangular region of the image |
| `SELECT ALL` | Select the entire image |
| `CROP` | Crop the image to the current selection |
| `ROTATE <angle>` | Rotate the image or selection by ±90°, ±180°, ±270°, ±360° |
| `APPLY <filter>` | Apply a kernel filter to a color image (PPM) |
| `EQUALIZE` | Histogram equalization on grayscale images (PGM) |
| `HISTOGRAM <max_stars> <bins>` | Display an ASCII histogram for grayscale images |
| `SAVE <file> [ascii]` | Save image in binary (default) or ASCII format |
| `EXIT` | Free all resources and exit the program |

### 🎨 Supported Filters (`APPLY`)

- **SHARPEN** — Enhances edges and fine details
- **EDGE** — Detects edges using a Laplacian kernel
- **BLUR** — Box blur for a softening effect
- **GAUSSIAN_BLUR** — Weighted blur for smoother results

---

## 🗂️ Supported Image Formats

| Magic Number | Type | Encoding |
|---|---|---|
| `P2` | PGM (Grayscale) | ASCII |
| `P3` | PPM (Color RGB) | ASCII |
| `P5` | PGM (Grayscale) | Binary |
| `P6` | PPM (Color RGB) | Binary |

---

## 🛠️ Build & Run

### Prerequisites
- A C compiler (`gcc` recommended)
- `make` (optional)

### Compile
```bash
gcc -o image_editor tema3.c -lm -Wall -Wextra
```

### Run
```bash
./image_editor
```

The program reads commands interactively from **stdin**. You can also pipe a script:
```bash
./image_editor < commands.txt
```

---

## 📖 Usage Example

```
LOAD photo.ppm
SELECT ALL
APPLY SHARPEN
SELECT 10 10 200 200
CROP
ROTATE 90
SAVE result.ppm
SAVE result_ascii.ppm ascii
EXIT
```

---

## 🏗️ Architecture

The project is implemented in a single `tema3.c` file organized into well-separated modules:

- **Memory management** — Dynamic allocation/deallocation for both PGM (`int**`) and PPM (`pixel**`) image matrices, with error handling
- **I/O layer** — Load and save functions for all 4 format variants (P2, P3, P5, P6)
- **Selection system** — Coordinate-based region selection with validation and automatic coordinate swapping
- **Image transformations** — Crop, rotate (arbitrary multiples of 90°), with support for both full-image and sub-region rotation (square selections)
- **Filters** — 3×3 convolution kernel application with clamping to [0, 255]
- **Histogram & Equalization** — Histogram computation with ASCII visualization and histogram equalization for contrast enhancement

---

## 🧠 Key Technical Details

- **Dynamic memory** — All image data is heap-allocated with proper cleanup on every load/exit
- **Convolution kernels** — Filters are implemented via 3×3 matrix convolution with configurable divisors (e.g., 1 for Sharpen/Edge, 9 for Blur, 16 for Gaussian Blur)
- **Pixel clamping** — All filter results are clamped to the valid `[0, 255]` range
- **Rotation** — Supports ±90°, ±180°, ±270°, and ±360° rotations; sub-image rotations require square selections
- **Binary I/O** — File position tracking (`ftell`/`fseek`) ensures correct transition between text header and binary pixel data

---

## 📝 License

This project was developed for educational purposes as part of the **Computer Programming and Programming Languages** course (PCLP) at **Politehnica University of Bucharest**.
