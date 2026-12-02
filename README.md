# Automated Hippocampal Volume Quantification from 3D Brain MRI Using U-Net

### Medical Image Segmentation for Alzheimer's Disease Progression Assessment

**Ting Lu | Biomedical Data Science & Medical Imaging AI | 2024**

![Python](https://img.shields.io/badge/Python-386DA8?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-386DA8?style=flat-square)
![U-Net](https://img.shields.io/badge/U--Net-386DA8?style=flat-square)
![MRI](https://img.shields.io/badge/MRI-386DA8?style=flat-square)
![NIfTI](https://img.shields.io/badge/NIfTI-386DA8?style=flat-square)
![DICOM](https://img.shields.io/badge/DICOM-386DA8?style=flat-square)
![PACS](https://img.shields.io/badge/PACS-386DA8?style=flat-square)

## 1. Clinical Background

Hippocampal atrophy is an important neuroimaging biomarker associated with Alzheimer's disease and cognitive decline. Automated segmentation and volumetric measurement of the hippocampus can support quantitative assessment of neurodegenerative disorders.

<div align="center">
  <img src="readme_img/Alzheimer.gif" width="600">
</div>

<table>
<tr>
<td width="500" align="center">
  <img src="readme_img/Hippocampus_small.gif" width="280"><br>
  <b>Hippocampal Anatomy</b>
</td>
<td width="500" align="center">
  <img src="readme_img/Hippocampus_and_seahorse_cropped.jpg" width="280"><br>
  <b>Hippocampal Morphology</b>
</td>
</tr>
<tr>
<td width="500" align="center">
  <img src="readme_img/hippocampus.png" width="380"><br>
  <b>Hippocampal Structure</b>
</td>
<td width="500" align="center">
  <img src="readme_img/nomogram_fem_right.svg" width="380"><br>
  <b>Age-Dependent Hippocampal Volume Reference</b>
</td>
</tr>
</table>

This project implements an end-to-end medical imaging AI pipeline integrating anatomical segmentation, quantitative volume estimation, model performance evaluation, and simulated clinical imaging workflows.

## 2. MRI Data & Exploratory Analysis

**Data Source:** [Medical Segmentation Decathlon — Hippocampus Dataset](http://medicaldecathlon.com/)

The dataset consists of cropped T2-weighted brain MRI volumes and corresponding expert-annotated segmentation masks in NIfTI format.

<table>
<tr>
<td width="500" align="center">
  <img src="readme_img/mri_scanner.png" width="350"><br>
  <b>Magnetic Resonance Imaging</b>
</td>
<td width="500" align="center">
  <img src="readme_img/mri.jpg" width="350"><br>
  <b>Axial Brain MRI</b>
</td>
</tr>
</table>

### Data Exploration & Preprocessing

- MRI volume dimensions and voxel spacing.
- Anatomical structure and segmentation mask visualization.
- Image intensity normalization and spatial padding.
- Volume-level training, validation, and testing partition.

<div align="center">
  <img src="readme_img/mri.png" width="750">
</div>

### Volumetric Visualization with 3D Slicer

<div align="center">
  <img src="readme_img/Slicer.png" width="850">
</div>

[Exploratory Data Analysis Notebook](section1-EDA/Final%20Project%20EDA.ipynb)

## 3. Deep Learning Methodology

A recursive U-Net convolutional neural network was implemented in PyTorch to segment individual MRI slices. Slice-level predictions were reconstructed into 3D volumetric segmentation masks.

The model distinguishes background, anterior hippocampus, and posterior hippocampus.

### Model Configuration

| Parameter | Setting |
|---|---|
| Architecture | Recursive 2D U-Net |
| Input | Slices from 3D MRI volumes |
| Output | Three-class segmentation |
| Patch Size | 64 × 64 |
| Loss Function | Cross-Entropy Loss |
| Optimizer | Adam |
| Learning Rate | 0.0002 |
| Batch Size | 8 |
| Epochs | 8 |
| Framework | PyTorch |

### Hippocampal Volume Estimation

Hippocampal volume is calculated by multiplying the number of segmented voxels by their physical voxel volume.

$$
V = N_{\text{voxels}} \times \Delta x \times \Delta y \times \Delta z
$$

[Model Architecture](section2-UnetModel/src/networks/RecursiveUNet.py) |
[Training Pipeline](section2-UnetModel/src/run_ml_pipeline.py) |
[Inference Pipeline](section2-UnetModel/src/inference/UNetInferenceAgent.py)

## 4. Model Performance

The segmentation model was evaluated across 52 held-out MRI volumes using volumetric overlap and voxel-level classification metrics.

<table>
<tr>
<th width="250">Dice Coefficient</th>
<th width="250">Jaccard Index</th>
<th width="250">Sensitivity</th>
<th width="250">Specificity</th>
</tr>
<tr>
<td align="center"><h2>0.8967</h2></td>
<td align="center"><h2>0.8139</h2></td>
<td align="center"><h2>93.85%</h2></td>
<td align="center"><h2>99.64%</h2></td>
</tr>
</table>

### Training & Validation Performance

<div align="center">
  <img src="readme_img/loss.png" width="750">
</div>

### TensorBoard Monitoring

<div align="center">
  <img src="section2-UnetModel/out/loss_tensorboard.png" width="850">
</div>

[Detailed Experimental Results](section2-UnetModel/out/results/2024-03-20_0448_Basic_unet/results.json)

## 5. Clinical Imaging Workflow

The trained segmentation model was integrated into a simulated clinical imaging network for automated MRI processing, hippocampal volume estimation, and quantitative report generation.

<div align="center">
  <img src="readme_img/network_setup.png" width="850">
</div>

| Component | Function |
|---|---|
| MRI | Volumetric medical image acquisition |
| DICOM | Medical imaging data communication |
| Orthanc | PACS server and automated image routing |
| U-Net | Hippocampal segmentation and volume estimation |
| OHIF | Medical image and report visualization |
| DCMTK | DICOM communication and network simulation |

### Clinical Network Demonstration

<div align="center">
  <img src="readme_img/ohif.png" width="750">
</div>

### MRI Study Visualization

<div align="center">
  <img src="section3-ClinicalNetwork/out/hippo-ohif-image.png" width="850">
</div>

### Automated Hippocampal Volume Report

<div align="center">
  <img src="section3-ClinicalNetwork/out/hippo-ohif-reports.png" width="850">
</div>

### Additional Experiment Monitoring

<div align="center">
  <img src="section3-ClinicalNetwork/out/loss_tensorboard.png" width="850">
</div>

[Clinical Network Implementation](section3-ClinicalNetwork) |
[DICOM Inference Pipeline](section3-ClinicalNetwork/src/inference_dcm.py)

## 6. Clinical Validation & Limitations

A draft FDA-oriented clinical validation plan was developed to address:

- Reference standards and expert annotation reliability.
- Segmentation and volumetric measurement accuracy.
- Generalizability across patient populations.
- Robustness across MRI acquisition protocols.
- Intended clinical use and algorithm limitations.

The current model is designed for cropped hippocampal MRI volumes. External validation and longitudinal clinical evaluation are required before clinical application or claims regarding disease progression.

**Clinical deployment in this project represents a simulated environment rather than a validated clinical product.**

[Clinical Validation Plan — Markdown](FDA%20Validation%20Plan.md) |
[Clinical Validation Plan — PDF](section3-ClinicalNetwork/out/FDA%20Validation%20Plan.pdf)

## 7. Repository Structure

```text
├── readme_img/
├── section1-EDA/
│   ├── Final Project EDA.ipynb
│   └── img/
├── section2-UnetModel/
│   ├── src/
│   │   ├── data_prep/
│   │   ├── experiments/
│   │   ├── inference/
│   │   ├── networks/
│   │   └── utils/
│   └── out/
├── section3-ClinicalNetwork/
│   ├── src/
│   └── out/
├── FDA Validation Plan.md
└── README.md
```

## 8. References & Acknowledgments

- Ronneberger et al. (2015). [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597).
- [Medical Segmentation Decathlon](http://medicaldecathlon.com/).
- [Hippocampal Volume Reference Study](https://www.sciencedirect.com/science/article/pii/S2213158219302542).
- [3D Slicer](https://www.slicer.org/).
- [Orthanc DICOM Server](https://www.orthanc-server.com/).
- [OHIF Medical Imaging Viewer](https://ohif.org/).

This project was completed in 2024 using the
[Udacity Medical Imaging AI Project Framework](https://github.com/udacity/nd320-c3-3d-imaging-starter).
The recursive U-Net architecture is adapted from the DKFZ implementation.
