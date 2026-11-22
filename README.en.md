# Screen QR Scanner (`screen-qr-scanner`)

[简体中文](README.md) | [English](README.en.md)

Turn your entire desktop monitor into a live QR viewfinder—no need to hold your phone up to your screen for desktop login QR codes. As soon as a QR code appears anywhere on screen, `screen-qr-scanner` detects it at full native resolution, draws a green bounding box in the preview window, and surfaces copyable text.

## Workflow Diagram

```mermaid
flowchart LR
    A["1. Launch Live View or Single-Image CLI<br/>(python -m screen_qr / --image sample.png)"] --> B["2. Scaled Preview + Full-Res Frame Decode<br/>(OpenCV QRCodeDetector)"]
    B -->|Decoded| D["4. Highlight Green Box & Copy Text"]
    B -->|Low contrast| C["3. Adaptive Threshold / Otsu Fallback"]
    C -->|Decoded| D
```

## Why Full-Resolution Decoding Matters

Dense login QR codes have many small modules. Downscaling a `2560×1440` desktop frame before decoding blurs module boundaries and drops accuracy. `screen-qr-scanner` separates the two: **scale down for the preview window, decode on the raw full-resolution frame**, with two automatic fallbacks (grayscale adaptive thresholding + Otsu global thresholding) for dark themes or glare.

## Installation & Quick Start

Requires Python 3.9+ (`tkinter` comes with official Windows Python; Debian/Ubuntu requires `python3-tk`):

```bash
git clone https://github.com/NPLMSHJTR/screen-qr-scanner.git
cd screen-qr-scanner
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt

# Live screen scanner window (default)
python -m screen_qr

# Decode a single image file and exit
python -m screen_qr --image sample.png
```

## Controls & Python Library Usage

| Action | Effect |
|---|---|
| Right-click drag on preview | Restrict scanning to the selected region |
| `R` | Clear selection and return to full-screen scanning |
| `Space` | Pause / resume decoding (preview stays live) |
| Double-click preview or press `C` | Copy last decoded text |
| `Esc` or `✕` | Exit |

Library API (`QRDecoder` takes a BGR `numpy.ndarray` and returns `(text, points)` or `(None, None)`):

```python
import cv2
from screen_qr.detector import QRDecoder

frame = cv2.imread("sample.png")
text, points = QRDecoder().decode(frame)
print(text, points)
```

## Tests, Limits & Privacy

```bash
python -m unittest discover -s tests -v
```

- Primarily tested on **Windows** (`ctypes.windll` DPI awareness); captures the primary monitor (`mss.monitors[1]`).
- Uses OpenCV's built-in `QRCodeDetector`; heavy skew, occlusion, or inverted colors may not decode.
- **100% local**: frames never touch disk or network; decoded results remain in memory until exit.

## License

MIT. See [LICENSE](LICENSE).
