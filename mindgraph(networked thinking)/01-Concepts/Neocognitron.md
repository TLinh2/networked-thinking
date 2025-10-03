---
cssclasses:
  - machine-learning
---
**Neocognitron**: often called _a baby that didn’t want to grow up_.

Neocognitron is the precedent of CNN, and it inspires **Yann LeCun** and his teams made CNN after. Neocognitron was created by Kunihiko Fukushima in **1979**.
![[neocognitron.png]]
### Architecture
- **Simple Cell (S-cell)**
    - This layer detects basic features such as **edges**, **corners**, and **small curves**.
    - In CNNs, it is roughly analogous to a **convolutional layer + activation function**.
        
- **Complex Cell (C-cell)**
    - Applies pooling across multiple S-cells.
    - Provides the model with [[Shift variance]]: even if features move or shift slightly, they can still be recognized.
    - This is the inspiration for **max pooling** in CNNs.
- **Hierarchical Architecture**
    - Multiple S- and C-cell layers are stacked.
    - Higher layers detect increasingly complex patterns, building on the simpler features from earlier layers.


However, it does not have **backpropagation**, so its application is not clearly.

Source: https://www.cs.princeton.edu/courses/archive/spr08/cos598B/Readings/Fukushima1980.pdf

**Tag**: #CNN-evolution 