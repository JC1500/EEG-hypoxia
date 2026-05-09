# EEG-hypoxia
Project Overview
The core objective of this project is to automate the classification of EEG states using spectral data. The model architecture is optimized for 2D spatial-frequency representations, utilizing ELU activation functions and Batch Normalization to ensure stable training and robust feature extraction.

### Key Features
Data Processing: Automated loading and concatenation of .npy files for PSD features and corresponding labels across multiple subjects.

Custom Dataset Pipeline: Implementation of a cusDataset class and DataLoader for efficient batching and memory management.

Hybrid Loss Function: A sophisticated custom loss function (myloss) that combines Categorical Cross-Entropy and Dice Loss to handle potential class imbalances and improve segmentation-like classification accuracy.

Deep Learning Architecture: A CNN featuring:

Multiple convolutional layers with padding='same'.

Dropout layers (0.5) for regularization.

Fully connected classifier layers for final 4-class categorization.
 Custom Loss Function
 The project uses a weighted combination loss:
 $$Loss = (1 - e) \cdot \text{CrossEntropy} + e \cdot \text{DiceLoss}$$
