# OpenCV Face Glasses Overlay

## Overview
This project is a computer vision application built using Python and OpenCV. It overlays virtual glasses onto a human face by performing image processing techniques such as region of interest (ROI) extraction, alpha blending, and masking. The project demonstrates how basic computer vision methods can be used to achieve realistic image augmentation without deep learning models.

## Features
- Detects face region and overlays sunglasses on it  
- Supports transparent PNG images with alpha channel  
- Automatically resizes glasses to fit the face area  
- Uses mask-based blending for realistic overlay effect  
- Lightweight implementation without machine learning or deep learning models  

## Technologies Used
- Python  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  
- Jupyter Notebook  
- Miniconda  

## Demo

### Input and Output
<img width="1090" height="524" alt="Face Glasses Overlay Result" src="https://github.com/user-attachments/assets/eebab0d7-d6de-4724-94f7-c6660fb22292" />

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/bsuryaprakash06/OpenCV-Face-Glasses-Overlay.git
cd OpenCV-Face-Glasses-Overlay
```

### 2. Create and Activate Environment (Optional but Recommended)
```bash
conda create -n OpenCV python=3.10
conda activate OpenCV
```
### 3. Install Required Dependencies
```
conda install opencv numpy matplotlib notebook ipykernel
```
### 4. Register Environment in Jupyter
```bash
python -m ipykernel install --user --name OpenCV --display-name "Python (OpenCV)"
```
### Usage

- Run Jupyter Notebook
- Open the project notebook file
- Select the kernel: Python (OpenCV)
- Run the cells sequentially to execute the program


### Project Description

The project reads a face image and a transparent glasses image, then identifies the region of interest on the face. The glasses are resized and positioned over the eyes using coordinate mapping. Alpha blending is applied to ensure smooth overlay and realistic output.
