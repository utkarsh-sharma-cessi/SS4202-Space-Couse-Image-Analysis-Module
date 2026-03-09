# Solar Flare Image Analysis with Python

This repository contains a **Jupyter notebook tutorial for solar image analysis** using data from the **Solar Dynamics Observatory (SDO)**.  
The notebook is designed as a teaching exercise to introduce students to basic techniques used in **astronomical image processing and time-series analysis**.

The tutorial focuses on analyzing **Extreme Ultraviolet (EUV) images of the Sun** obtained by the **Atmospheric Imaging Assembly (AIA)** instrument at **94 Å wavelength**, which is sensitive to hot plasma associated with solar flares.

---

## Objectives

The notebook introduces the fundamental workflow used in solar image analysis. Students will learn how to:

- Load solar images stored in **FITS format**
- Inspect FITS headers and image metadata
- Clean and preprocess image data
- Compute basic image statistics
  - Brightest pixel
  - Average intensity
- Visualize solar images in **2D and 3D**
- Understand **intensity vs contrast** in image display
- Detect bright regions using **contour techniques**
- Compute the **total flare intensity** in a sequence of images
- Construct a **flare light curve**
- Fit mathematical models to the light curve

---

## Light Curve Modeling

To study the temporal evolution of the flare, the notebook constructs a **flare light curve** by summing the intensities of each image in a time series.

Students can experiment with fitting different models to the observed light curve, including:

- Gaussian model
- Exponential decay
- Lorentzian profile
- Power-law model

This allows exploration of how different mathematical models describe flare evolution.

---

## Dataset

The data used in this tutorial come from:

**Solar Dynamics Observatory (SDO)**  
**Atmospheric Imaging Assembly (AIA)**  
Wavelength: **94 Å**

Images are stored in the **FITS (Flexible Image Transport System)** format, which is the standard format used in astronomy for storing image data and associated metadata.

## Dataset

The FITS dataset is too large to store directly in the GitHub repository.

You can download the dataset here:

[Download Dataset](https://drive.google.com/file/d/1wYpp3aAssP9x-RZlWN-aW2UlfAUwHvJ0/view?usp=sharing)

After downloading, place the files in:

Image_analysis/data/

---

## Repository Contents

```
.
├── ImageAnalysis_classnotes.ipynb   # Main tutorial notebook 
├── ImageAnalysis_classnotes.html    # Rendered HTML version
├── ImageAnalysis_classnotes.pdf     # Static PDF version 
├── Data                             # Extracted Data File
      ├── Data
            ├── all of the fits file
```

---

## Requirements

The notebook uses the following Python packages:

- numpy
- matplotlib
- astropy
- scipy
- scikit-image

You can install the required packages with:

```bash
pip install numpy matplotlib astropy scipy scikit-image
```

---

## Running the Notebook

1. Clone the repository

```bash
git clone https://github.com/utkarsh-sharma-cessi/SS4202-Space-Couse-Image-Analysis-Module.git
```

2. Navigate to the repository directory

```bash
cd SS4202-Space-Couse-Image-Analysis-Module
```

3. Launch Jupyter

```bash
jupyter notebook
```

4. Open the notebook

```
ImageAnalysis_classnotes.ipynb
```

---

## Learning Goals

This tutorial is intended to introduce students to:

- Basic astronomical data formats
- Image processing techniques
- Statistical analysis of image data
- Time-series analysis of astrophysical phenomena

using real observational solar data.

---

## Author

## Authors

**Utkarsh Sharma**  
Teaching Assistant  
Notebook development and tutorial preparation

**Nikita Yadav**  
Teaching Assistant  
Notebook development and tutorial preparation

## Course Instructor

**Prof. Dibyendu Nandi** 
Centre of Excellence in Space Sciences India (CESSI)

## Acknowledgements

This notebook was prepared as part of the **solar image analysis tutorial** for the course.
