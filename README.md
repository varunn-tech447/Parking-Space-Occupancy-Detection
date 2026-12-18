# AI-Based Smart Parking Analytics

A computer-vision project that detects whether parking spaces are occupied or free from camera imagery, built as a benchmark notebook comparing YOLO-family detectors on the PKLot dataset.

## What it does

- Loads PKLot parking-lot imagery with per-space occupancy labels
- Benchmarks YOLO variants for parking-space occupancy detection
- Reports detection quality per model so the trade-off between speed and accuracy is visible, not guessed

## Tech stack

- Python, Jupyter / Google Colab
- YOLO object detection (Ultralytics)
- PKLot dataset

## Contents

- `00_MASTER_PARKING_BENCHMARK_COLAB.ipynb` — the full benchmark notebook: data loading, model runs, and results

## Run it

Open the notebook in Google Colab (or Jupyter with a GPU runtime recommended) and run the cells top to bottom. The notebook downloads/prepares its data as documented in the first sections.

## Author

Varun Tej Kallaganti — final-year B.Tech CSE, ICFAI Tech Hyderabad. [GitHub](https://github.com/varunn-tech447) · [LinkedIn](https://www.linkedin.com/in/varun-tej-kallaganti-b93558262)
