# Autonomous Racing Car – Computer Vision & Lane Detection

Computer vision components developed as part of the Perception Team for an autonomous racing car. The project explores traditional image processing and deep learning approaches to detect track boundaries, lane markings, and racing track features.

## Overview

The repository contains two computer vision approaches:

1. **Traditional Image Processing:** Detecting track lines and colored track markings using OpenCV, HSV color segmentation, morphological operations, and contour-based geometric filtering.
2. **Deep Learning-Based Lane Detection:** Implementing Ultra-Fast Lane Detection (UFLD) with PyTorch to identify lane boundaries from driving video frames using GPU inference.

## Approaches

### 1. Traditional Track-Line Detection

Implemented an image-processing pipeline to identify straight track markings, particularly yellow and orange lines.

**Processing pipeline:**
- Image resizing and Gaussian blurring.
- HSV color space conversion and color thresholding.
- Green-region exclusion to reduce background interference.
- Morphological operations to emphasize horizontal markings.
- Contour detection and geometric filtering using area, aspect ratio, and solidity.
- Candidate ranking and selection based on area and position.
- Visualization of detected track markings using OpenCV.

**Technologies:** Python, OpenCV, NumPy.

### 2. Deep Learning-Based Lane Detection (UFLD)

Implemented video-based lane detection using the Ultra-Fast Lane Detection (UFLD) architecture with a ResNet-18 backbone and a CULane-compatible configuration.

**Processing pipeline:**
- Load the pretrained UFLD model architecture and weights.
- Resize and normalize input video frames.
- Perform GPU-accelerated inference using PyTorch.
- Apply softmax and probability-based coordinate estimation to interpret model outputs.
- Recover lane boundary coordinates and map them to the original frame dimensions.
- Visualize detected lane points using OpenCV.
- Process video frames and export the resulting annotated video.

**Technologies:** Python, PyTorch, OpenCV, NumPy, SciPy, CUDA-enabled GPU.

## Technologies & Tools

- **Programming:** Python
- **Computer Vision:** OpenCV, Image Processing, HSV Color Segmentation, Contour Detection
- **Deep Learning:** PyTorch, Ultra-Fast Lane Detection (UFLD), CNNs
- **Numerical Computing:** NumPy, SciPy
- **Hardware Acceleration:** CUDA / GPU Inference
- **Environment:** Google Colab, Jupyter Notebook

## Repository Structure

```text
perception-team/
│
├── UFLD_Model.ipynb
│   └── Deep learning-based lane detection
│
├── detect lines.ipynb
│   └── Traditional image processing
│       for track-line detection
│
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x
- OpenCV
- PyTorch
- NumPy
- SciPy
- Matplotlib / Jupyter Notebook

### Running the Notebooks

1. Clone this repository:

```bash
git clone https://github.com/MohamedHussienMansour/perception-team.git
cd perception-team
```

2. Open the notebooks using Jupyter Notebook or Google Colab.

3. For the UFLD notebook:
   - Install the required dependencies.
   - Obtain the compatible pretrained CULane ResNet-18 checkpoint.
   - Update the checkpoint path in the notebook.
   - Provide the input driving video.
   - Run the notebook using a CUDA-enabled GPU environment.

4. For traditional track-line detection:
   - Provide a racing track image.
   - Update the image path in the notebook.
   - Run the detection pipeline to visualize the detected markings.

## Applications

- Autonomous racing car perception.
- Lane and track-boundary detection.
- Computer vision-based track feature recognition.
- Deep learning inference on driving video frames.

## Author

**Mohamed Hussien Mansour**

[GitHub Repository](https://github.com/MohamedHussienMansour/perception-team)
