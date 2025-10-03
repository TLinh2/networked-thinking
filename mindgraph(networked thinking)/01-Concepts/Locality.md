---
cssclasses:
  - machine-learning
---

Take an example,  
Suppose we have an image of _8_.  
In this image, there are many pixels that the model does not need to learn (pixels that do not belong to the _8_) → [[Free parameters]].  
So, we force the model to only focus on the pixels that actually form the _8_, and those are the groups of pixels the model has to learn. The group is definition of **locality**.
In this way, we **reduce** the number of parameters in the neural network.

But, locality is just an assumption. 
Locality is the assumption that we do not need to consider every pixel individually, but rather groups of pixels that form an object and are **spatially close** to each other. This is why Yann LeCun introduced a **kernel** (e.g., 3×3, 5×5) to detect these local patterns.

#### Related
[[LeNet]],
[[Convolutional Neural Network|CNN]],


**Tag**: 