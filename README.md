# Capsule Network for MNIST Digit Recognition

This repository contains a Capsule Network (CapsNet) implementation using TensorFlow and Keras, trained on the MNIST dataset. The project is split into two main parts: a training script and a feature visualization notebook.

---

## 🚀 Getting Started

The project is designed to be run in a Google Colab environment, leveraging GPU acceleration for training. The notebooks are self-contained and include all the necessary library imports and data loading steps.

### Prerequisites

-   A Google Colab environment with GPU enabled.
-   Python 3.6+
-   TensorFlow 2.x

---

## 📁 Files in This Repository

-   `CapsuleNetwork-50-epochs.ipynb`: This Jupyter notebook contains the code for building, training, and evaluating the Capsule Network. It trains the model on the MNIST dataset for 50 epochs and saves the trained weights.
-   `VisualizingCapsnetFeatures.ipynb`: This notebook loads the trained model and demonstrates the unique capabilities of Capsule Networks by visualizing how small changes to the learned feature vectors affect the reconstructed image.

---

## 🧠 What is a Capsule Network?

Capsule Networks (CapsNets) are a type of artificial neural network that address some of the limitations of traditional Convolutional Neural Networks (CNNs). Instead of using scalar neurons that output a single value, CapsNets use **capsules**, which are groups of neurons that output a vector.

A capsule's output vector contains two key pieces of information:
-   **Length**: The length of the vector represents the probability that a specific entity (e.g., an object or a part of an object) is present.
-   **Orientation**: The orientation or direction of the vector encodes the entity's properties, such as its pose, position, scale, or orientation.

CapsNets use a process called **"dynamic routing"** to retain spatial and hierarchical relationships in the data, a feature that is often lost in CNNs due to pooling layers. This allows CapsNets to recognize objects from various viewpoints, even if they haven't seen that specific viewpoint during training, as they learn the internal structure and part-to-whole relationships of an object.

| Feature | Capsule Network (CapsNet) | Convolutional Neural Network (CNN) |
| :--- | :--- | :--- |
| **Output** | A vector representing both the presence (length) and properties (orientation) of a feature. | A single scalar value representing feature presence. |
| **Spatial Info** | Retains spatial relationships using dynamic routing. | Loses spatial hierarchy due to pooling layers. |
| **Generalization** | Can recognize objects from various viewpoints with less training data. | Requires a large amount of training data to learn how to recognize objects in different viewpoints. |
| **Computational Cost** | Computationally more intensive due to dynamic routing. | Generally more computationally efficient. |

---

## 🛠️ How to Use the Notebooks

1.  **Open `CapsuleNetwork-50-epochs.ipynb` in Google Colab**.
2.  Follow the instructions in the notebook to set up the environment and run the training. The notebook will save the model's weights to a checkpoint directory.
3.  **Open `VisualizingCapsnetFeatures.ipynb` in Google Colab**.
4.  Ensure that the checkpoint directory from the training notebook is accessible.
5.  Run the cells to load the model and visualize the feature manipulations. This notebook provides an interactive way to explore what the Capsule Network has learned.
