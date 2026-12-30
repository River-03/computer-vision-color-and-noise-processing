# Color Analysis, Noise Filtering & Video Denoising with OpenCV

OpenCV-based project covering three classical image/video processing topics. Every step ships with built-in `check()` self-tests, and the notebook is committed **already executed** so you can see all outputs without running anything.

*Course project — Hamedan University of Technology, Fall 1405 (2026–27).*

## Part 1 — Color analysis & separation (`Peppers.png`)

- Image properties: dimensions, dtype, channels, value ranges.
- Channel order: proving `cv2.imread` stores **B, G, R** (the red pepper peaks in channel 2).
- Grayscale conversion (0.299R + 0.587G + 0.114B) and manual binarization.
- Splitting RGB & HSV channels and recombining them (`V = max(R,G,B)` round-trip check).
- Color segmentation: HSV masks isolating the **green** peppers only.
- Contrast manipulation (RMS contrast scaling) and brightness enhancement (histogram equalization vs. linear stretching), verifying hue preservation.

## Part 2 — Document noise, filtering & binarization (`scanned_document.png`)

- Corrupting the page with 5% salt & pepper + Gaussian noise (σ = 20).
- Manual convolution kernel engine (reflect/edge/constant borders) validated against `cv2.filter2D`.
- Mean, Gaussian and **median** filters — median wins on salt & pepper (PSNR check).
- Sobel/Laplacian edge maps: noise creates spurious edges; median restoration reaches F1 > 0.8 against clean edges.
- Global binarization of the restored page.

## Part 3 — Video noise & filtering (`park_video.mp4`)

- Reading metadata vs. actually decoded frames.
- Adding per-frame salt & pepper noise and writing three videos: `noisy_video.mp4`, `filtered_video_1.mp4` (median), `filtered_video_2.mp4` (Gaussian).
- Frame-wise PSNR: median improves PSNR by > 8 dB and beats Gaussian on S&P noise.
- Verifying output videos preserve frame count, FPS and size.

## Project structure

```
├── color_and_noise_processing.ipynb    # executed notebook with all tests passing
├── data/           # sample inputs (synthetic stand-ins generated to match the specs)
│   ├── Peppers.png (1024×1536)
│   ├── scanned_document.png (1650×1275)
│   └── park_video.mp4 (640×360, 24 fps, 300 frames)
├── outputs/        # sample output figures extracted from the executed notebook
├── requirements.txt
├── LICENSE
└── README.md
```

> **Note:** the original input media were not distributed, so the files in `data/` are synthetic stand-ins created to satisfy every assertion in the notebook (exact size, test-point colors, video specs). Re-running the notebook regenerates the `outputs/` figures and videos.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook color_and_noise_processing.ipynb
```

Run all cells top-to-bottom; inputs are read from `data/` and outputs are written to `outputs/`.

## License

[MIT](LICENSE)
