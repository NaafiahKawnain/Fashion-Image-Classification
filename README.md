# Fashion-MNIST Image Classification using CNN

An end-to-end Deep Learning image classification project built with **TensorFlow** and **Keras** to classify grayscale apparel images from the **Fashion-MNIST** dataset into 10 distinct clothing categories.

## Project Overview
This project implements a Convolutional Neural Network (CNN) to recognize fashion items from 28x28 grayscale images. It includes exploratory data analysis (EDA) of class distributions, visual inspection of raw sample images per label, model training, and performance evaluation using accuracy metrics and a confusion matrix.

## Dataset
- **Source:** `keras.datasets.fashion_mnist`
- **Training Set:** 60,000 images (6,000 images per class across 10 balanced classes)
- **Test Set:** 10,000 images
- **Image Dimensions:** 28 × 28 grayscale pixels

### Class Labels
| Label ID | Category |
| :--- | :--- |
| `0` | T-shirt/top |
| `1` | Trouser |
| `2` | Pullover |
| `3` | Dress |
| `4` | Coat |
| `5` | Sandal |
| `6` | Shirt |
| `7` | Sneakers |
| `8` | Bag |
| `9` | Ankle boot |

## Tech Stack
- **Language:** Python 3
- **Deep Learning:** TensorFlow, Keras (`tensorflow.keras.layers`)
- **Data Manipulation:** NumPy
- **Visualization:** Matplotlib, Seaborn
- **Evaluation:** Scikit-learn (`confusion_matrix`, `accuracy_score`)
- **Environment:** Jupyter Notebook

## Workflow & Key Steps
1. **Data Loading & Inspection:** Loaded the Fashion-MNIST dataset directly via Keras and verified dataset types, unique class counts, and balanced class distributions (6,000 samples per class).
2. **Visual Exploration:** Mapped numeric label IDs (`0–9`) to human-readable apparel names and visualized sample images for each category using Matplotlib.
3. **Preprocessing & Model Architecture:** Normalized pixel values and trained a Convolutional Neural Network (CNN) using `tensorflow.keras.layers`.
4. **Evaluation:** Assessed generalization on the test set (~90.69% test accuracy), plotted training/validation curves, and analyzed misclassifications (such as visually similar upper-body garments like *Shirt*, *T-shirt/top*, and *Pullover*) via a Seaborn confusion matrix heatmap.

## Getting Started

### Prerequisites
Install the required dependencies:
```bash
pip install numpy matplotlib seaborn scikit-learn tensorflow jupyter