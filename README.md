# Neural Face Comparison (OpenCV Haar Cascade vs MTCNN)

A benchmarking notebook project that compares **traditional computer vision** face detection (**OpenCV Haar Cascades**) with a **deep-learning-based** detector (**MTCNN**) on a real-world face dataset workflow.  
The goal is to provide **data-driven evidence** for the trade-offs between **speed** and **detection performance** under realistic conditions.

---

## What This Project Achieves

### 1) Core Goal
This project answers:

> **Which face detection method works better in real-world conditions: Haar Cascade or MTCNN?**

It compares:
- **OpenCV Haar Cascade** (classical CV approach)
- **MTCNN** (deep learning approach)

### 2) Technical Outcome
An **Face Detection Benchmark System** that:
- Processes a dataset of face images (e.g., **Labeled Faces in the Wild (LFW)** provided as a zip by the user)
- Runs **two detection algorithms** on the same sample
- Measures:
  - **Detection count** (faces found per image)
  - **Runtime** (time per detection call)
- Produces quantitative outputs:
  - Printed summary metrics (averages)
  - A comparison plot
  - Saved sample images with bounding boxes
  - A `results.csv` file containing per-image metrics
---

## How It Works (Pipeline)

1. **Prepare folders**
   - `data/lfw/` for extracted images
   - `outputs/opencv/` and `outputs/mtcnn/` for saved sample results

2. **Install dependencies**
   - `mtcnn`, `opencv-python`, `matplotlib`, `tqdm` (and `pandas` for CSV export)

3. **Load dataset**
   - Notebook expects a **zip upload** (Google Colab workflow), then extracts into `data/lfw/`
   - Collects all `.jpg` image paths

4. **Run detectors**
   - Haar Cascade via `cv2.CascadeClassifier(...).detectMultiScale(...)`
   - MTCNN via `MTCNN().detect_faces(...)`

5. **Benchmark**
   - Uses a sample of images (first 100 in the notebook)
   - Records:
     - `opencv_faces`, `mtcnn_faces`
     - `opencv_time`, `mtcnn_time`

6. **Outputs**
   - Prints average faces detected and average detection time
   - Plots faces detected per image (OpenCV vs MTCNN)
   - Saves example images with bounding boxes:
     - `outputs/opencv/sample.jpg`
     - `outputs/mtcnn/sample.jpg`
   - Exports a CSV:
     - `results.csv`

---

## Getting Started

### Option A: Run in Google Colab (recommended)
1. Open `Neural Face Comparision.ipynb` in Colab
2. Run cells in order
3. Upload your dataset zip when prompted (e.g., an LFW image archive)
4. Review printed metrics, plots, and saved outputs

### Option B: Run locally (advanced)
You can adapt the notebook to run locally by replacing the Colab upload cell with a local dataset path.

**Typical dependencies:**
- Python 3.x
- `opencv-python`
- `mtcnn`
- `matplotlib`
- `tqdm`
- `numpy`
- `pandas`

Install (example):
```bash
pip install mtcnn opencv-python matplotlib tqdm pandas numpy
```

---

## Results (What to Look At)

The notebook reports:

- **Average Faces Detected**
  - Higher is generally better (but note: this is *not* ground-truth accuracy; it’s a useful proxy in this notebook’s current form)

- **Average Detection Time (seconds)**
  - Lower is faster

It also generates:
- A plot comparing faces detected across images
- Saved sample images showing bounding boxes for visual comparison
- `results.csv` for further analysis

---

## Real-World Relevance

Face detection is foundational for:
- Surveillance / CCTV systems
- Mobile face unlock
- Photo tagging (social media)
- Attendance and access-control systems

This project helps decide which approach to choose depending on:
- **Speed constraints** (real-time / edge devices)
- **Robustness requirements** (angles, lighting, multiple faces)

---
**Sasudul** (GitHub: `Sasudul`)
