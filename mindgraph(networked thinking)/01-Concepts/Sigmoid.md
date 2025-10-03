---
cssclasses:
  - machine-learning
---

Sigmoid is an activation function.
![[sigmoid.png]]

$$
\frac{1}{1 + e^{-x}}
$$
**Advantages**
- Easy to interpret, with output ranging between (0, 1), which makes it suitable for representing probabilities.
- Continuous and differentiable, providing useful gradients.

**Disadvantages**
- More computationally expensive than ReLU (due to the exponential function).
- Suffers from the [[Gradient vanishing]](when |x| is large, the gradient becomes very close to 0).

**Tag**: #activation-function 