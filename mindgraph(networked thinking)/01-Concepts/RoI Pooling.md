---
cssclasses:
  - machine-learning
---

To put it simply, RoI Pooling is just max or average pooling layer, but whatever the size input is, it will return a fixed size output as you want.

> How it works?

Suppose we have an input feature map of size $10×10$, and we want to obtain a fixed size of **3×3**.  
The feature map will be divided into a $3×3$ grid of blocks. If there are **extra** pixels that **don’t fit evenly**, the **last block** in each **row** or **column** will take them.

---

👉 After splitting, RoI Pooling applies an operation (usually **max pooling**) inside each block, so that each block becomes **one value**. This produces the fixed $3×3$.

![[roi-pooling.png]]
