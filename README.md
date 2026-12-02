# Automated Hippocampal Volume Quantification from 3D Brain MRI Using U-Net

### Medical Image Segmentation for Alzheimer's Disease Progression Assessment

**Ting Lu | Biomedical Data Science & Medical Imaging AI | 2024**

![Python](https://img.shields.io/badge/Python-386DA8?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-386DA8?style=flat-square)
![U-Net](https://img.shields.io/badge/U--Net-386DA8?style=flat-square)
![MRI](https://img.shields.io/badge/MRI-386DA8?style=flat-square)
![DICOM](https://img.shields.io/badge/DICOM-386DA8?style=flat-square)
![PACS](https://img.shields.io/badge/PACS-386DA8?style=flat-square)

## 1. Project Overview

Hippocampal atrophy is an important neuroimaging biomarker associated with Alzheimer's disease and cognitive decline. Manual segmentation and volumetric measurement of the hippocampus from MRI scans can be time-consuming and labor-intensive.

This project implements an end-to-end medical imaging AI pipeline for automated hippocampal segmentation and volume quantification, integrating deep learning, quantitative model evaluation, and simulated clinical imaging workflows.

<div align="center">
  <img src="readme_img/Alzheimer.gif" width="500">
</div>

**Project Objectives**

- Automated hippocampal segmentation from volumetric brain MRI.
- Deep learning-based anatomical structure identification using U-Net.
- Quantitative evaluation of segmentation accuracy.
- Integration with a simulated clinical PACS and radiology viewer.
- Development of a clinical validation plan.

## 2. Data & Exploratory Analysis

Data source: [Medical Segmentation Decathlon — Hippocampus Dataset](http://medicaldecathlon.com/)

The dataset contains cropped T2-weighted brain MRI volumes and corresponding expert-annotated segmentation masks in NIfTI format.

Data exploration and preprocessing include:

- MRI volume and voxel dimension analysis.
- Anatomical structure and segmentation mask visualization.
- Image intensity normalization and spatial padding.
- Volume-level training, validation, and testing partition.

<div align="center">
  <img src="readme_img/Slicer.png" width="750">
</div>

[Exploratory Data Analysis](section1-EDA/Final%20Project%20EDA.ipynb)

## 3. Deep Learning Methodology

A recursive U-Net convolutional neural network was implemented in PyTorch to segment hippocampal structures from individual MRI slices. Slice-level predictions were subsequently reconstructed into volumetric segmentation masks.

The hippocampal volume is estimated from the segmented voxel count and physical voxel dimensions.

| Parameter | Configuration |
|---|---|
| Architecture | Recursive 2D U-Net |
| Input | Slices from 3D MRI volumes |
| Output | Background, anterior and posterior hippocampal regions |
| Patch Size | 64 |
| Loss Function | Cross-Entropy Loss |
| Optimizer | Adam |
| Learning Rate | 0.0002 |
| Batch Size | 8 |
| Training Epochs | 8 |
| Framework | PyTorch |

[Model Implementation](section2-UnetModel/src)

## 4. Model Performance

Segmentation performance was evaluated across 52 held-out MRI volumes using volumetric overlap and voxel-level classification metrics.

| Evaluation Metric | Mean Performance |
|---|---:|
| Dice Similarity Coefficient | **0.8967** |
| Jaccard Index (IoU) | **0.8139** |
| Sensitivity | **93.85%** |
| Specificity | **99.64%** |

### Training and Validation

<div align="center">
  <img src="section2-UnetModel/out/loss_tensorboard.png" width="850">
</div>

[Detailed Evaluation Results](section2-UnetModel/out/results/2024-03-20_0448_Basic_unet/results.json)

## 5. Clinical Imaging Workflow

The segmentation model was integrated into a simulated radiology network to automate MRI processing, hippocampal volume estimation, and clinical report generation.

<div align="center">
  <img src="readme_img/network_setup.png" width="750">
</div>

The workflow incorporates:

- **DICOM:** Medical image communication and processing.
- **Orthanc:** PACS server and image routing.
- **U-Net:** Automated segmentation and volume estimation.
- **OHIF:** Visualization of medical images and quantitative reports.

### MRI Visualization

<div align="center">
  <img src="section3-ClinicalNetwork/out/hippo-ohif-image.png" width="850">
</div>

### Automated Volumetric Report

<div align="center">
  <img src="section3-ClinicalNetwork/out/hippo-ohif-reports.png" width="850">
</div>

[Clinical Network Implementation](section3-ClinicalNetwork)

## 6. Clinical Validation & Limitations

A draft clinical validation plan was developed to address:

- Reference standard and expert annotation reliability.
- Segmentation and volumetric measurement accuracy.
- Generalizability across patient populations and imaging protocols.
- Clinical applicability and model limitations.

The current model is designed for cropped hippocampal MRI volumes. Further external validation is required before clinical application.

[FDA-Oriented Clinical Validation Plan](FDA%20Validation%20Plan.md)

## 7. Repository Structure

```text
├── readme_img/                  # Medical imaging and workflow figures
├── section1-EDA/                # MRI exploration and preprocessing
├── section2-UnetModel/          # U-Net training, inference and evaluation
├── section3-ClinicalNetwork/    # DICOM, PACS and OHIF integration
├── FDA Validation Plan.md       # Draft clinical validation plan
└── README.md
```

## 8. References & Acknowledgments

- Ronneberger et al. (2015). [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597).
- [Medical Segmentation Decathlon](http://medicaldecathlon.com/).
- [Orthanc DICOM Server](https://www.orthanc-server.com/).
- [OHIF Medical Imaging Viewer](https://ohif.org/).

This project was completed in 2024 using the
[Udacity Medical Imaging AI Project Framework](https://github.com/udacity/nd320-c3-3d-imaging-starter).
The recursive U-Net implementation is adapted from the DKFZ implementation.
