# Computer Vision - Plant Analysis

A collection of Jupyter notebooks for plant image analysis using OpenCV, NumPy, and Matplotlib.

## Files

- **`Growth Analysis.ipynb`** – Enhances plant regions using HSV color masking and analyzes plant growth across images.
- **`Health Indicater.ipynb`** – Detects and enhances green plant regions in HSV color space to assess plant health.
- **`Leaf Count.ipynb`** – Removes image backgrounds (using GrabCut) to count leaves, with both an automated approach and a manual method for testing.
- **`Segmentation Model.ipynb`** – Segments resized plant images using OpenCV and visualizes the results.

## Requirements

- Python 3
- Jupyter Notebook
- `opencv-python`
- `numpy`
- `matplotlib`

Install the dependencies with:

```bash
pip install opencv-python numpy matplotlib jupyter
```

## Usage

Open any notebook in Jupyter Notebook or VS Code, update the image paths to point to your local dataset, and run the cells.
