# CNN (Convolutional Neural Networks) Learning Repository

A PyTorch implementation for understanding Convolutional Neural Networks (CNNs). This repository contains practical examples demonstrating CNN architecture for image classification tasks.

## 📚 Overview

This repository is focused on learning CNNs through hands-on implementations. Convolutional Neural Networks are specialized neural networks designed for processing grid-structured data, particularly images. They use convolutional layers to extract spatial features from images.

## 🗂️ Repository Contents

### Notebooks

#### `cnn.ipynb`
A **basic CNN implementation** for image classification from scratch.

**Features:**
- Custom CNN architecture with multiple convolutional layers
- Batch normalization for improved training stability
- MaxPooling for dimensionality reduction
- Training on image folder datasets
- Model evaluation and accuracy calculation

**Model Architecture:**
```
Input (1 channel, 28×28)
    ↓
Conv2d (1→32, kernel=3) + BatchNorm2d(32) + ReLU + MaxPool2d(2)
    ↓
Conv2d (32→64, kernel=3) + ReLU + MaxPool2d(2)
    ↓
Conv2d (64→128, kernel=3) + ReLU + MaxPool2d(2)
    ↓
Flatten
    ↓
Linear (128×3×3 → 10) + ReLU
    ↓
Linear (10 → 10) [Output]
```

**Training Details:**
- Loss Function: Cross-Entropy Loss
- Optimizer: Adam (lr=0.001)
- Epochs: 1000
- Batch Size: 10
- Device: CPU/GPU

**Performance:**
- Achieved ~66% accuracy with BatchNorm2d (improvement from 63%)

#### `tuned_cnn.ipynb`
A **transfer learning approach** using pre-trained ResNet18.

**Features:**
- Transfer learning with pre-trained ResNet18 weights
- Fine-tuning strategy (freeze base, train only FC layer)
- Support for grayscale-to-RGB conversion
- Adapted input size (224×224) for ResNet
- Efficient training with frozen backbone

**Model Architecture:**
```
Pre-trained ResNet18
    ↓
Replace final FC layer: Linear(512 → 10)
    ↓
Fine-tune only the FC layer
```

**Training Details:**
- Base Model: ResNet18 (ImageNet pre-trained)
- Loss Function: Cross-Entropy Loss
- Optimizer: Adam (lr=0.001)
- Epochs: 100
- Batch Size: 10
- Strategy: Feature extraction with fine-tuning

### Data Structure

```
├── data/
├── train/
│   ├── class_0/
│   ├── class_1/
│   └── ...
└── test/
    ├── class_0/
    ├── class_1/
    └── ...
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install torch torchvision
pip install matplotlib
pip install numpy
pip install rich  # For progress bars
```

### Running the Notebooks

#### Basic CNN (cnn.ipynb)
1. Organize your image data into `train/` and `test/` directories with subdirectories for each class
2. Update paths in the notebook to point to your data
3. Run cells sequentially:
   - Data loading and preprocessing
   - Model definition
   - Training loop
   - Evaluation

#### Transfer Learning CNN (tuned_cnn.ipynb)
1. Organize image data similarly
2. Update data paths (note: expects Google Drive paths for Google Colab)
3. Run cells:
   - Load pre-trained ResNet18
   - Modify for grayscale input and 10 classes
   - Fine-tune the model
   - Evaluate performance

## 🔧 Key Techniques

### 1. Convolutional Layer
- Applies learnable filters to extract features
- Kernel size: 3×3 (local receptive field)
- Padding: 1 (maintains spatial dimensions)
- Stride: 1 (slide filter by 1 pixel)

### 2. Batch Normalization
- Normalizes layer inputs during training
- Improves training stability and convergence
- Reduces internal covariate shift
- **Impact:** Improved accuracy from 63% → 66%

### 3. Activation Functions
- **ReLU (Rectified Linear Unit):** max(0, x)
- Introduces non-linearity
- Helps network learn complex patterns

### 4. MaxPooling
- Downsamples feature maps
- Reduces spatial dimensions
- Keeps most important features (max values)
- Reduces parameters and computation

### 5. Transfer Learning
- Leverages pre-trained weights from ImageNet
- Faster training with less data
- Better generalization
- Freeze backbone, fine-tune FC layer

## 📊 Model Performance

**Basic CNN:**
- Accuracy: ~66% on test dataset
- Improvement achieved by adding BatchNorm2d

**Transfer Learning CNN:**
- Baseline: ResNet18 pre-trained on ImageNet
- Fine-tuned on custom 10-class dataset
- Significantly faster convergence due to pre-trained features

## 💡 Learning Objectives

- Understand CNN architecture and layers
- Implement convolutional and pooling operations
- Apply batch normalization for better training
- Build custom image classification models
- Understand transfer learning concepts
- Evaluate model performance

## 📊 Visualization

The notebooks include:
- Training progress tracking with progress bars
- Batch-wise predictions
- Accuracy calculations
- Class predictions with probabilities

## 🎯 Improvements & Enhancements

- Data augmentation (rotation, flip, crop)
- Learning rate scheduling
- Model checkpointing
- Different architectures (VGG, AlexNet, MobileNet)
- Multi-class classification metrics (precision, recall, F1)
- Confusion matrix visualization

## 🔗 Resources

- [CNN Papers](https://arxiv.org/abs/1512.03385) - ResNet: Deep Residual Learning
- [PyTorch CNN Documentation](https://pytorch.org/docs/stable/nn.html#convolution-layers)
- [Understanding CNNs](http://cs231n.github.io/convolutional-networks/)
- [Transfer Learning Guide](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)

---

**Status:** Educational repository for personal learning  
**Framework:** PyTorch  
**Python Version:** 3.x  
**GPU Support:** Yes (CUDA)  
**Primary Task:** Image Classification
