---
cssclasses:
  - machine-learning
aliases:
  - LeNet-5
---

LeNet is a convolutional neural network architecture developed by [[Yann LeCun]] and his team in the late 1980s and early 1990s.

## History
Yann LeCun and others experimented [[Neocognitron]], and created LeNet family (from LeNet-1 to LeNet-5).

The LeNet-5, the most famous and the first successful CNN architecture, was created in **1998**.
It is considered as the first CNN architecture because,
- **The first CNN to use backpropagation** was LeNet.
- Its first real-world application was in the 1990s, where it was used by banks to automatically recognize handwritten ZIP codes on checks.

### Tragedy
The first successful **CNN** architecture, **LeNet-5**, was introduced in 1998, but it had to compete with Support Vector Machines ([[Support Vector Machine|SVM]]), which were too powerful at the time. 
Moreover, LeNet-5 appeared when hardware **was not yet capable of** supporting large-scale deep learning, so it did not attract much attention. 
Instead, SVMs combined with hand-crafted features such as SIFT and HOG prevailed. This dominance lasted until 2012, when AlexNet marked the **beginning** of the **CNN** era and effectively **ended** the reign of **SVMs**.


### Architecture of LeNet-5
![[lenet-alexnet.png]]
- **Input:** 32×32 grayscale image (MNIST digit).
- **C1 (conv layer):** small kernels, local patches → extracts edges (locality).
- **S2 (subsampling/pooling):** reduces resolution → adds small translation invariance.
    
- **C3 (conv layer):** combines local edges → more complex shapes.
- **S4 (subsampling):** same pooling idea → more invariance.
    
- **C5 & F6 (fully connected):** high-level feature combinations → classify digits.

Total parameters of **LeNet-5** : ~60,000 parameters.
Total parameters of **AlexNet** : ~60,000,000 parameters.
#### Related
[[Neocognitron]],
[[Support Vector Machine|SVM]],
[[Convolutional Neural Network|CNN]],




**Tag**: #deep-learning #CNN-evolution