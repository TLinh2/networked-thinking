---
cssclasses:
  - machine-learning
---
AlexNet was used for **classification**.
### Overview
**AlexNet**, introduced in 2012 when it won the ImageNet challenge, marked a big milestone where CNNs prevailed.
And, it was developed by **Alex Krizhevsky** in collaboration with **Ilya Sutskever** and his Ph.D. advisor [[Geoffrey Hinton]] at the [University of Toronto](https://en.wikipedia.org/wiki/University_of_Toronto "University of Toronto")

### Why AlexNet is a breakthrough?
In fact, the Architecture of **AlexNet** was not much different from **LeNet-5** (**lastest** CNNs family member at that time). It just had some improvements.
![[lenet-alexnet.png]]
There are a few factors that made **AlexNet** a true breakthrough,

- **GPU** : [[LeNet|LeNet-5]] (introduced in 1998) came before the first [[Graphics Processing Unit|GPU]], the GeForce 256, which was released in 1999. At that time, people also underestimated the power of CNNs, even though they could have been very effective if trained with millions of parameters. In 2012, **AlexNet** was trained on 2 **NVIDIA GTX 580** GPUs, enabling the training of ~**60,000,000 parameters** in just a couple of days.
    
- **ImageNet dataset** : CNNs could only demonstrate their strengths when a dataset was large enough. [[LeNet|LeNet-5]]  was trained on [[MNIST]], which contained only 70,000 handwritten digit images. By contrast, the [[ImageNet Large Scale Visual Recognition Challenge|ImageNet Dataset]] had 1.2 million images across 1,000 classes.
    
- **ReLU activation** : Before AlexNet, activation functions like [[Sigmoid]] and [[Tanh]] were common, but they suffered from the [[Gradient vanishing]] problem. With **ReLU** activation, training became about six times faster.
    
- **Regularization & Augmentation** :  
    _Dropout_ : applied for the first time at large scale, helping to avoid overfitting.  
    _Data Augmentation_ : techniques such as cropping and flipping were used to increase dataset diversity.

-> **NOT** 3 convolutional layers that made AlexNet became a big breakthrough (jump 11% top-5 error), these **factors** did.

### Related



**Tag**: #deep-learning #CNN-evolution 