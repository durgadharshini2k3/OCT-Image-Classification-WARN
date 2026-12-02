# OCT Image Classification Using WARN Architecture

## Project Overview
This project focuses on classifying Optical Coherence Tomography (OCT) images into seven retinal disease categories using a deep learning architecture called WARN.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- OpenCV

## Model Architecture
The WARN architecture integrates:
- ResNet-18 as the backbone network
- Convolutional Block Attention Module (CBAM)
- Wavelet Convolution (WTConv2d)
- Grad-CAM++ for model explainability

## Dataset
OCTDL (Optical Coherence Tomography Dataset).

Dataset source: https://www.kaggle.com/datasets/orvile/octdl-optical-coherence-tomography-dataset

## Classification Categories
1. AMD
2. DME
3. ERM
4. NO
5. RAO
6. RVO
7. VID

## Methodology
1. Dataset collection and preprocessing
2. Patient-level training, validation and testing split
3. Image augmentation
4. WARN model implementation
5. Model training and evaluation
6. Performance analysis and visualization
7. Grad-CAM++ based explainability

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- AUC
- Confusion Matrix

## How to Run
1. Open the notebook using Google Colab.
2. Run the installation and import cells.
3. Download or provide access to the OCTDL dataset.
4. Execute the notebook cells sequentially.

## Disclaimer
This project is intended for educational and research purposes only. It is not intended to replace professional medical diagnosis.
