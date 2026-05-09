# EEG-hypoxia
Project Overview
Under the guidance of Dr. Hariharan Muthuswami.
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
 Loss = (1 - e)*(CrossEntropy) + e*(DiceLoss)
 Dataset Link= https://www.bing.com/ck/a?!&&p=44651eebfbb188bda0ee8c07c18d0dce7565469922fb3f8e692048599ddf2217JmltdHM9MTc3ODI4NDgwMA&ptn=3&ver=2&hsh=4&fclid=2f822757-850e-638f-2abf-3237840862fc&u=a1aHR0cHM6Ly93d3cubmF0dXJlLmNvbS9hcnRpY2xlcy9zNDE1OTctMDI0LTA0MTAyLTU&ntb=1
