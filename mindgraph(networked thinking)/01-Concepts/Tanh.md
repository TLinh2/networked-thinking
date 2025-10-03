---
cssclasses:
  - machine-learning
---
Tanh is an activation function.
$$
\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}
$$
![[tanh.png]]

**Advantages**
- With output ranging between (-1, 1) -> **zero centered** helps gradient more balancing -> reduces vanishing gradient.
**Disadvantages**
- Still suffer from [[Gradient vanishing]]. (when |x| is large)
- More computationally expensive than ReLU.

**Tag**: #activation-function 