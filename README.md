# CosmiClean – Deep Learning-Based Cosmic Ray Detection and Removal

## Overview

CosmiClean is a deep learning-based project focused on detecting and removing cosmic rays from astronomical images captured by ground-based and space-based telescopes.

Cosmic rays are high-energy particles that interact with a telescope's imaging sensor and create unwanted bright spots, streaks, and distortions in astronomical images. These artifacts can affect image quality and interfere with scientific observations.

The goal of CosmiClean is to explore how deep learning and computer vision can automate cosmic ray detection, generate accurate pixel-level masks, and help produce cleaner astronomical images for further analysis.

## Problem Statement

Astronomical images often contain unwanted cosmic ray artifacts that can be mistaken for real astronomical objects or interfere with the analysis of stars, galaxies, and other celestial objects.

Traditional removal techniques may struggle with cosmic rays that have different shapes, sizes, and intensities.

CosmiClean explores deep learning-based image segmentation techniques to identify these artifacts more accurately and make astronomical image processing more efficient.

## Project Objectives

- Detect cosmic ray artifacts in astronomical images.
- Apply deep learning techniques for pixel-level cosmic ray segmentation.
- Generate binary masks highlighting detected cosmic ray regions.
- Explore automated image cleaning and artifact removal.
- Evaluate detection performance across different astronomical observations.
- Support the preprocessing of astronomical images for scientific analysis.

## How It Works

1. **Image Input:** Load astronomical images, particularly FITS files used in astronomy.
2. **Preprocessing:** Prepare images for model inference by handling image dimensions, intensity variations, and data formats.
3. **Cosmic Ray Detection:** Apply deep learning models to identify pixels affected by cosmic ray artifacts.
4. **Mask Generation:** Generate probability maps and binary masks representing detected cosmic ray regions.
5. **Image Cleaning:** Use the generated masks to support the removal or correction of detected artifacts.
6. **Visualization:** Compare original images, detected cosmic ray regions, and processed outputs.

## Technologies Used

- Python
- PyTorch
- Deep Learning
- Computer Vision
- NumPy
- Astropy
- FITS Image Processing
- Image Segmentation
- Matplotlib

## Dataset

The project draws inspiration from publicly available astronomical datasets, including:

- Las Cumbres Observatory (LCO) Cosmic Ray Dataset.
- Astronomical CCD images.
- Ground-based telescope observations.
- Spectroscopic astronomical observations.

## Expected Outcome

CosmiClean aims to provide an automated approach to identifying cosmic ray artifacts in astronomical images using deep learning.

By combining image processing and neural network-based segmentation, the project explores ways to improve astronomical image quality and reduce the effort required for manual artifact identification.

## Research Reference

This project is inspired by the research:

**Cosmic-CoNN: A Cosmic-Ray Detection Deep-learning Framework, Data Set, and Toolkit (2023)**

Authors: Chengyuan Xu, Curtis McCully, Boning Dong, D. Andrew Howell, and Pradeep Sen.

Published in The Astrophysical Journal.

Research Paper: https://doi.org/10.3847/1538-4357/ac9d91

Original Dataset: https://doi.org/10.5281/zenodo.5034763

## Acknowledgements

Credit to the original Cosmic-CoNN researchers for their contributions to deep learning-based cosmic ray detection, astronomical datasets, and image processing tools.

CosmiClean is an independent project inspired by this research.
