---
cssclasses:
  - machine-learning
---

To put it simple, offset of a bounding box is how much we shift the bounding box (model predicts) to the real bounding box (**ground truth**).

🔹 **Offset Formula (R-CNN family)**

Suppose a **region proposal box** has:  
Center $(x_p, y_p)$, width $w_p$, height $h_p$.  

Ground-truth box has:  
Center $(x_{gt}, y_{gt})$, width $w_{gt}$, height $h_{gt}$.  

Then the **offset targets** $(t^*_x, t^*_y, t^*_w, t^*_h)$ are defined as:

$$
t^*_x = \frac{x_{gt} - x_p}{w_p}, 
\quad
t^*_y = \frac{y_{gt} - y_p}{h_p}
$$

$$
t^*_w = \log\!\left(\frac{w_{gt}}{w_p}\right), 
\quad
t^*_h = \log\!\left(\frac{h_{gt}}{h_p}\right)
$$

The model predicts offsets $(t_x, t_y, t_w, t_h)$.  
During training, it minimizes the difference between predicted offsets and targets:

$$
(t_x, t_y, t_w, t_h) \quad \text{vs.} \quad (t^*_x, t^*_y, t^*_w, t^*_h)
$$
---
🔹 **Intuition**

- $t_x, t_y$: how much to **shift** the proposal box center.  
- $t_w, t_h$: how much to **scale** (expand/shrink) the proposal box.  

Offsets are **normalized relative to the proposal size**,  
so that the network can learn more easily and generalize better.
