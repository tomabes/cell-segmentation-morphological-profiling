# Cell Segmentation and Morphological Profiling

End-to-end microscopy workflow for segmenting drug-treated MCF-7 breast cancer cells, extracting morphometric features and testing whether cell morphology can distinguish treatment conditions. The project uses the public [BBBC021 dataset](https://bbbc.broadinstitute.org/BBBC021).

[Open the notebook with outputs in Google Colab](https://colab.research.google.com/drive/1EOPU8AgNrdOFhd61035fZIoDfvqkdfvW) · [Read the project report](REPORT.md)

![Project pipeline](assets/pipeline.png)

## Background

The project is based on the cell segmentation seminar by Alexander Sarachakov from the [OpenBio](https://edu.openbio.ru/mlforbiomed) course "Machine Learning in Biology and Biomedicine". The seminar notebook provided the starting pipeline: BBBC021 data loading, preprocessing, the watershed baseline, Cellpose segmentation and morphometry. This project extends it with a different set of compounds, StarDist, Cellpose grid searches, treatment classifiers and a dose-response analysis.

## What this project does

- compares classical watershed, StarDist-guided watershed and Cellpose `cyto3` for whole-cell segmentation;
- preprocessing for three-channel fluorescence microscopy;
- tunes Cellpose parameters (diameter, cell probability threshold, flow threshold, channels)
- extracts 11 interpretable size, shape and intensity features from individual cells;
- applies quality control and retains 3,179 cells for the main analysis;
- train and test classifiers.

## Repository structure

```text
notebooks/
  cell_segmentation_morphological_profiling.ipynb
assets/
  ...
  images.png
  ...
README.md
REPORT.md
Full_report.pdf
Slides.pdf
requirements.txt
```

The notebook is committed without cell outputs. The original executed notebook exceeded GitHub's file limit and can be seen on Google Colab.

[Google Colab](https://colab.research.google.com/drive/1EOPU8AgNrdOFhd61035fZIoDfvqkdfvW) is the recommended environment because Cellpose, StarDist and their dependencies are computationally demanding.

The notebook downloads the selected BBBC021 image plates during execution.

## Tools

Python, Cellpose, StarDist, scikit-image, scikit-learn, PyTorch, TensorFlow, pandas, NumPy, Matplotlib, Seaborn and Plotly.
