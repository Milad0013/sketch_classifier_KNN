# Sketch Classifier (KNN)

A Python project that classifies hand-drawn sketches across eight object classes (cherry,
banana, lemon, tree, envelope, golf club, pencil, wine glass) using engineered image
features, statistical analysis, and machine-learning models including K-nearest-neighbours.

## What it does

- **Feature engineering** — extracts 16 numeric features from each 45×45 sketch (pixel
  counts, dimensions, aspect ratio, connected regions, "eyes", hollowness, and more).
- **Statistical analysis** — descriptive statistics, distribution/normality checks,
  hypothesis testing for living vs non-living items, and correlation between features.
- **Machine learning** — regression and classification models including logistic
  regression and K-nearest-neighbours, evaluated with appropriate metrics.

## Contents

The project is organised into notebook sections covering dataset creation and processing,
feature engineering, statistical analysis, and the machine-learning models, along with the
computed feature table, generated figures, and the hand-drawn image dataset.

## Running

```bash
pip install jupyter numpy pandas scipy scikit-learn matplotlib
jupyter notebook
```

Open the notebooks and run the sections in order. Code uses a fixed random seed for
reproducibility and reads the dataset from the local `images` folder.

## Author

Milad Alkhatib
