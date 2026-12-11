# Scene Classification using CNN and ResNet50

## Project Overview

This project presents a comparative analysis of a Custom Convolutional Neural Network (CNN) trained from scratch and a pretrained ResNet50 model using transfer learning for multi-class scene classification.

The objective is to evaluate the effectiveness of pretrained feature extraction compared to a custom deep learning architecture using the Intel Image Classification dataset.

ResNet50 achieved a test accuracy of **92.13%** and a multiclass ROC-AUC score of **0.9930**.

## Dataset

**Intel Image Classification Dataset**

[Dataset on Kaggle](https://www.kaggle.com/datasets/puneet6060/intel-image-classification)

The dataset contains images belonging to six scene categories:

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

### Dataset Distribution

| Dataset | Number of Images |
|---|---:|
| Training | 11,227 |
| Validation | 2,807 |
| Testing | 3,000 |
| Total labelled images | 17,034 |

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- Kaggle Notebooks

## Model Architectures

### 1. Custom CNN

A convolutional neural network developed from scratch using PyTorch.

Architecture:

- Input: RGB images (224 × 224)
- Convolutional Layer (16 filters) + ReLU
- Max Pooling
- Convolutional Layer (32 filters) + ReLU
- Max Pooling
- Convolutional Layer (64 filters) + ReLU
- Flatten Layer
- Fully Connected Layer (6 output classes)

Softmax is applied during evaluation to obtain class probabilities.

### 2. Pretrained ResNet50

Transfer learning is implemented using ResNet50 pretrained on ImageNet.

- Pretrained parameters are frozen.
- ResNet50 is used as a feature extractor.
- The original fully connected layer is replaced with a new classification layer containing six output neurons.
- Only the final classification layer is trained.
- ImageNet-specific preprocessing and normalization are applied.

## Training Configuration

| Hyperparameter | Value |
|---|---|
| Epochs | 20 |
| Batch Size | 32 |
| Learning Rate | 0.001 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Input Dimensions | 224 × 224 × 3 |

## Model Performance Comparison

| Evaluation Metric | Custom CNN | ResNet50 |
|---|---:|---:|
| Test Loss | 0.8601 | **0.2113** |
| Accuracy | 67.90% | **92.13%** |
| Precision (Macro) | 69.34% | **92.28%** |
| Recall (Macro) | 67.89% | **92.38%** |
| F1 Score (Macro) | 67.41% | **92.32%** |
| ROC-AUC | 0.9245 | **0.9930** |

ResNet50 achieved an improvement of **24.23 percentage points in test accuracy** compared to the Custom CNN.

## Evaluation and Visualization

The models are evaluated using:

- Training and validation loss curves
- Training and validation accuracy curves
- Confusion matrices
- Classification reports
- Multiclass ROC curves
- Overall performance comparison
- Class-wise F1 score comparison
- Comparative error analysis

## Key Findings

- ResNet50 outperformed the Custom CNN across all evaluation metrics.
- Transfer learning enabled effective classification with only 12,294 trainable parameters in ResNet50.
- ResNet50 demonstrated good generalization with a small gap between training, validation and testing performance.
- The Sea category showed the largest improvement in class-wise F1 score.
- Glacier and Mountain remained challenging categories due to potential visual similarities.

## Repository Structure

| Notebook | Description |
|---|---|
| [Custom_CNN.ipynb](Custom_CNN.ipynb) | Custom CNN architecture, training and evaluation |
| [ResNet50.ipynb](ResNet50.ipynb) | Transfer learning, feature extraction and evaluation |
| [Model_Comparison.ipynb](Model_Comparison.ipynb) | Comparative performance visualization and error analysis |

## How to Run

1. Clone or download this repository.
2. Open the notebooks using Google Colab, Kaggle or Jupyter Notebook.
3. Install the required Python libraries.
4. Download or attach the Intel Image Classification dataset.
5. Update the dataset paths according to your environment.
6. Execute the model notebooks and explore the comparison notebook.

A GPU is recommended for model training.


## Conclusion

The experimental results demonstrate the effectiveness of transfer learning for scene classification. Pretrained ResNet50 achieved substantially higher classification accuracy and lower test loss compared to the Custom CNN, highlighting the benefits of pretrained visual feature representations.

## Author

**Vanshika Sharma**
