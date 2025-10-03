---
aliases:
  - RNN
cssclasses:
  - machine-learning
---

If [[Neural Network]] is
$$
h = f(XW + b)
$$
then **Recurrent Neural Network** is a bit different.

First of all, we need to find out what are disadvantages of Neural Network, and how can Recurrent Neural Network fix that.
### Disadvantages of Neural Network
Suppose we have a video (a sequence of images) we need to classify whether in that video **A** kills **B** or not.
If we use Neural Network or CNN, it will be equivalent that you use it for each image. Why? Because it **cannot** remember previous information.
A video starts with A holds a gun towards B, then the model might label it as "A kills B".
But what if A just wants to give that gun to B? And here the RNN come into picture.

### How RNN solve this
Formula to calculate hidden nodes $h$,
$$
h_t = f\big( W_{xh} x_t + W_{hh} h_{t-1} + b_h \big)
$$

Formula to calculate output $y$,
$$
y_t = g\big( W_{hy} h_t + b_y \big)
$$
We see that it appears new challengers,
- $W_{xh}$ : ma trận kết nối từ **input** $x_t \;\to\;$ **hidden state** $h_t$
- $W_{hh}$ : ma trận kết nối từ **hidden state trước** $h_{t-1} \;\to\;$ **hidden state hiện tại** $h_t$ (**trí nhớ** của RNN)
- $W_{hy}$ : ma trận kết nối từ **hidden state** $h_t \;\to\;$ **output** $y_t$
![[RNN.png]]



### But it has disadvantages, too
No model is universally the best.  
**RNNs** have sequential characteristics, while **CNNs** and **Transformers** can be parallelized.  
As a result, **RNNs** have been gradually replaced.  
Moreover, they tend to *forget* information over time due to the ***vanishing gradient*** problem.



#### Related
[[Neural Network]],


**Tag** : 