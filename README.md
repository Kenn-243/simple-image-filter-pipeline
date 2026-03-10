# Image Filter Pipeline

A small **learning project** that builds a classic image-processing pipeline from scratch using NumPy and PIL—no OpenCV or high-level image libraries for the actual filtering. Good for understanding how convolution, blur, and edge detection work under the hood.

---

## What’s in the project

- **`main.ipynb`** – Jupyter notebook that runs the full pipeline step by step and shows the image after each stage.
- **`data.jpg`** – Place any image you want to process here (e.g. a photo). The notebook expects this file in the project folder.

### Pipeline steps (in order)

1. **Load & convert** – Load image with PIL, convert to a NumPy array (`float32`).
2. **Grayscale** – Luminosity formula: `0.299*R + 0.587*G + 0.114*B`.
3. **Normalize** – Scale pixel values to `[0, 1]`.
4. **Convolution demo** – Apply a simple 3×3 identity kernel with explicit loops to illustrate how 2D convolution works.
5. **Gaussian blur** – Build a Gaussian kernel (configurable size and σ), then convolve it with the image to smooth and reduce noise.
6. **Sobel edge detection** – Convolve with Sobel X and Y kernels, then compute gradient magnitude √(Gx² + Gy²). You get horizontal gradient, vertical gradient, and the edge strength image.
7. **Laplacian sharpening** – Apply a Laplacian kernel and add the result to the edge image to emphasize edges (sharpening).
8. **Binary threshold** – Threshold the sharpened result (e.g. at 0.5) to get a binary edge map.

All filters are implemented with plain NumPy and explicit loops over image/kernel indices so the math is visible and easy to tweak.

---

## Why it works

- **Blur before edges** – Gaussian blur smooths the image first, so Sobel sees less noise and produces cleaner edges.
- **Sobel for edges** – Sobel approximates horizontal and vertical derivatives; the magnitude gives edge strength regardless of direction.
- **Sharpening after edges** – Adding the Laplacian response to the edge image boosts high-frequency detail, making edges stand out more before thresholding.
- **Threshold at the end** – A single threshold turns the continuous edge strength into a clear on/off edge map.

So the pipeline works because it follows the usual order: **smooth → detect edges → sharpen (optional) → binarize**, and each step is implemented in a straightforward, educational way.

---

## How to run

1. Put an image named `data.jpg` in the project folder (or change the filename in the first cells of `main.ipynb`).
2. Install dependencies (if needed):
   ```bash
   pip install numpy matplotlib pillow
   ```
3. Open `main.ipynb` in Jupyter and run the cells from top to bottom.

No other setup required. For learning only—have fun experimenting with kernel sizes, σ, and threshold values.
