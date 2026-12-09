# Optimiser Dynamics, High-Accuracy Convolutional Networks, and Adversarial Robustness on CIFAR-10: A Systematic Empirical Study

**Samuel Inman-Altass** · Research project, 2026 · [Read the report (PDF)](https://drive.google.com/file/d/1ogGn8cNhQEj5-UIcvSsZ_8XooYRXpU-R/view)

## In brief

A three-part study of image classification on CIFAR-10 (60,000 small photos in 10 classes). It asks how quickly different optimisers train a network, how three very different networks trade accuracy against computing time, and how easily a highly accurate network can be fooled by tiny, deliberate changes to an image, and what it takes to make it harder to fool.

## Approach

- **Part I, optimisers:** SGD, AdaGrad, RMSProp, Nesterov momentum and Adam on one fixed convolutional network, with and without dropout.
- **Part II, accuracy:** DenseNet-BC-190-40 and Wide ResNet WRN-28-10 trained from scratch, against EfficientNet-B0 fine-tuned from ImageNet.
- **Part III, robustness:** on WRN-28-10 (as accurate as DenseNet-BC within 0.03 points, and about seven times faster per epoch), projected gradient descent (PGD) attacks across attack sizes, step sizes and step counts; architecture and training ablations; then Madry-style adversarial training.

## Results

- Best top-1 test error of 2.98% (DenseNet-BC). WRN-28-10 came within 0.03 percentage points while training about seven times faster per epoch, and EfficientNet-B0 passed 96% accuracy within about 25 epochs.
- Adversarial training raised accuracy under a 20-step PGD attack (ε = 8/255) from 13.97% to 46.38%, at a cost of about 12.7 points of accuracy on clean images.
- Changing the architecture or the training settings alone gave no meaningful robustness: it has to be trained for directly.

## Files

| File | What it is |
|---|---|
| `Code.ipynb` | The whole study in TensorFlow/Keras: all three parts, with their outputs |

## Running it

Open `Code.ipynb` in Google Colab with a GPU and run it from the top. It mounts Google Drive to save model checkpoints.

## Licence and citation

© 2026 Samuel Inman-Altass. All rights reserved: you may read and cite this work, but not copy, reuse or republish it without permission (see [`LICENSE`](LICENSE)). To cite it, use **Cite this repository** on this page.
