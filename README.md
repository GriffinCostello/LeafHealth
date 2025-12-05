# LeafHealth
A deep-learning model trained to classify apple leaf images as healthy or diseased. Uses convolutional neural networks to learn features from 128×128 images and predicts disease type to support automated plant health diagnosis.

## Project Summary

Dataset: TensorFlow Datasets - PlantVillage
Classes used:
- Apple___Apple_scab → Diseased (label = 1)
- Apple___healthy → Healthy (label = 0)
The model processes, filters, and trains only on these two categories.

## Requirements

Install dependencies before running:
    pip install tensorflow tensorflow-datasets numpy matplotlib