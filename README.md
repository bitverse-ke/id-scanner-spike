# ID Scanner Spike

Throwaway proof-of-concept for the ID scanner PRD. Validates the **4-second mobile target** and **Kenya ID OCR accuracy** before committing to a full Angular 20 + Firebase build.

## What it does

Single-file vanilla JS app. No build step. Loads from CDN.

Pipeline per image:

1. **Image load** — file → `<canvas>`
2. **Edge detection** (OpenCV.js) — grayscale → Gaussian blur (5×5) → Canny → find contours → find largest 4-point polygon
3. **Perspective warp** (OpenCV.js) — 4-point `getPerspectiveTransform` → `warpPerspective` → 856×540 px (ID-1 / 85.6×54 mm ratio, ~300 DPI for OCR)
4. **OCR** (Tesseract.js v5) — runs `eng` traineddata on warped image, returns text + confidence

Fall back to raw image if no 4-point contour is found with area > 10% of image (per PRD §3.2).

## How to run

### Option A: Local Python server (recommended)

```bash
cd /home/hermes/id-scanner-spike
python3 -m http.server 8080
```

Open `http://localhost:8080` in Chrome/Edge/Safari.

### Option B: Open file directly

```bash
xdg-open /home/hermes/id-scanner-spike/index.html
```

Works in most browsers for the file-input path. Camera capture won't work from `file://` but the spike uses file input only.

### Testing on phone

If your phone is on the same network as the VPS, hit `http://<vps-ip>:8080` from the phone. Otherwise run the server on a laptop and hit `http://<laptop-ip>:8080`.

## What to test

Snap photos of a real Kenya ID — front and back. Anything rectangular works for the edge detection, but the OCR accuracy is what we need to validate.

1. **Good conditions first** — ID on a plain background, even lighting, no glare, full card in frame.
2. **Tricky conditions** — ID held in hand, on a wooden/textured table, with glare, partially out of frame.
3. **Different phones** — your primary phone + at least one other (Tecno / Samsung / iPhone).

## What to look for

The page shows four canvases (original, edges debug, warped, OCR) plus a verdict with three pills:

| Pill | Pass criterion |
|------|----------------|
| **Total time** | < 4000 ms on your phone (the PRD's hard target) |
| **Card contour** | Green = 4-point polygon found + warped. Red = fallback used (raw image). |
| **OCR confidence** | Tesseract's own confidence ≥ 70% on the warped card |

Plus a **diagnostics JSON** with: image size, contour count, quad area as % of image, the actual 4 corner coordinates found, and OCR line/word/char counts.

## Tweakable knobs

- **Tesseract PSM** (page segmentation mode): 3 (auto), 4 (single column), 6 (single uniform block — default), 11 (sparse text), 12 (sparse + OSD). Try 4 or 11 if PSM 6 misses labels.
- **Canny threshold**: 50/150 (sensitive — finds more edges, more false positives), 75/200 (default), 100/250 (strict — fewer false positives, may miss faint card edges).

## Known limitations of the spike

- **File input only**, no camera. Camera comes in the Angular build.
- **No Web Worker** for OpenCV. Tesseract runs in a worker via its own internal pipeline; OpenCV runs on the main thread. The Angular build will move OpenCV to a worker.
- **No Firebase** — this spike is local-only. The Angular build adds Auth + Storage + Firestore.
- **No re-capture flow** — spike is one-shot. Build will add confidence-based re-prompt.
- **No field extraction** — spike returns raw OCR text. Build will add Kenya-ID-specific positional extraction (NAME, ID NUMBER, DATE OF BIRTH, etc.).

## What the spike answers

1. **Is 4 seconds realistic on a mid-range phone?** — read the Total pill. If green, build can proceed. If red, we need to optimize (worker threads, smaller model, or move OCR to a Cloud Function).
2. **Is Tesseract OCR accurate enough on a real Kenya ID?** — read the OCR confidence pill + the raw text. If confidence is < 70% or text is garbage, the build needs a Kenya-ID template matcher (positional extraction, not generic OCR).
3. **Does OpenCV edge detection work on real card backgrounds?** — read the Card contour pill. If fallback triggers often, the build needs more robust preprocessing (adaptive threshold, morphological operations, maybe a pre-trained card detector).

## After the spike

Send me back:

- 1-2 photos you tested with (or just the timing/confidence numbers if you don't want to share the photos themselves)
- Total ms on your phone
- Whether card detection passed
- OCR confidence + a few lines of the raw text

I'll use the results to write the implementation plan — task list, file paths, Kenya ID extraction strategy, Firebase rules, and build order.
