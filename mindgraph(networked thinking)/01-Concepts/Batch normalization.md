---
cssclasses:
  - machine-learning
---


Training becomes slower and slower due to deeper networks. (AlexNet -> VGG-19)
Researchers noticed that the weights **shifted** during training. [[Internal Covariate shift]]

People knew normalizing input helps training, but how about **normalizing the intermediate activations** of each layer during training?

Normalizes activations mini-batch (***Batch normalization***).


### Related
[[Machine Learning]],



**Tag**: 