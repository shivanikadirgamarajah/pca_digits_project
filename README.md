# PCA Digits Project

This repository contains a Python script that applies Principal Component Analysis (PCA) to the `sklearn` digits dataset.

## What it does

- Loads the handwritten digits dataset from `scikit-learn`
- Standardizes the input features
- Applies PCA to reduce the 64-dimensional digit images to 2 dimensions
- Visualizes the 2D PCA embedding with the digit labels
- Plots explained variance for each principal component
- Plots cumulative explained variance to show how much information is retained

## Files

- `untitled2.py`: Example script demonstrating PCA on the digits dataset and plotting the results.

## Requirements

- Python 3.8+
- `scikit-learn`
- `matplotlib`

## Install

```bash
python -m pip install scikit-learn matplotlib
```

## Run

```bash
python "untitled2.py"
```

## Notes

This script is useful for visualizing how PCA compresses digit image data and for understanding explained variance across principal components.
