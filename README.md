# BrainScope

### An Interactive MRI Analysis and Segmentation Evaluation Tool for Brain Tumour Research

**Author:** Akniyet Nabidullayeva

**Institution:** SDU University

**Project:** Independent Biomedical Engineering Portfolio Project

**Date:** December 2026

## Project Overview

BrainScope is an interactive Python-based research prototype exploring computational approaches to brain MRI analysis and segmentation.

## Research Objective

To compare two intensity-based segmentation methods:

- Percentile Thresholding
- Otsu Thresholding

## Dataset and Methodology

- LGG MRI Segmentation Dataset
- Total sample: 36 MRI slices from 12 patients
- Development set: 12 slices from 4 patients
- Evaluation set: 24 slices from 8 patients
- Patient-level separation
- FLAIR image preprocessing
- Intensity normalization
- Dice and IoU evaluation metrics

## Results

| Method | Mean Dice | Mean IoU |
|---|---:|---:|
| Otsu Thresholding | 0.2237 | 0.1335 |
| Percentile Thresholding | 0.4104 | 0.2899 |

Percentile thresholding demonstrated better average agreement with reference masks in this pilot evaluation.

## Interactive Features

- Patient and MRI slice selection
- Segmentation method selection
- MRI visualization
- Reference and predicted mask comparison
- Comparative contour visualization
- Quantitative performance evaluation

## Project Visualizations

### Figure 1. FLAIR MRI and Reference Mask

![MRI Reference Overlay](mri_reference_overlay.png)

Original FLAIR MRI, reference segmentation mask, and reference mask overlay.

### Figure 2. Segmentation Method Comparison

![Segmentation Comparison](segmentation_comparison.png)

Comparison of the reference mask, percentile thresholding, and Otsu thresholding.

### Figure 3. Interactive BrainScope Interface

![BrainScope Interface](brainscope_interface.png)

Interactive MRI analysis with patient and slice selection, segmentation method selection, contour comparison, and quantitative evaluation using Dice and IoU metrics.

## Technologies

- Python
- Google Colab
- Jupyter Notebook
- ipywidgets

## Project Files

- [Python Notebook](BrainScope_MRI_Segmentation.ipynb)
- [Research Report](BrainScope_Research_Report%20%281%29.pdf)

## Limitations

The project uses a small pilot sample and has not undergone external or clinical validation.

This prototype is intended for educational research, not clinical diagnosis.

## Future Development

- Larger evaluation datasets
- Anatomical preprocessing
- Morphological operations
- U-Net architecture

## References

- [LGG MRI Segmentation Dataset](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation)
- [Buda et al. (2019)](https://doi.org/10.1016/j.compbiomed.2019.05.002)

## Acknowledgements

ChatGPT and Gemini assisted with code development, debugging, and methodological guidance.
