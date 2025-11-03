---
cssclasses:
  - machine-learning
---

Softmax is an activation function, suitable for problem containing multi classes.

$$
\text{softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

Sum of output will be equal to 1.
For example, the model give the result of an image (containing dog)
Dog - 80%
Cat - 19%
Mouse - 1%

**Disadvantages**
Suffer from gradient saturation (when one class probability dominates, the gradients for other classes become very small).


**Tag**: #activation-function
