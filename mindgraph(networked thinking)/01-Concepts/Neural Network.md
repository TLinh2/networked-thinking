---
aliases:
  - NN
cssclasses:
  - machine-learning
---


![[neural-network-visualization.png]]Suppose we have
- Input : $x1, x2, x3$
- A hidden layer with two nodes : $h1, h2$
- Output :$y$

This is neural network. And between two layers, we have a **weight matrix**,
- Between *Input - Hidden layer*
	$$W = \begin{bmatrix}
	w_{11} & w_{12} \\
	w_{21} & w_{22} \\
	w_{31} & w_{32}
	\end{bmatrix}$$
- Between *Hidden layer - Output*
	$$W(2) = \begin{bmatrix} w_{41} \\ w_{42} \end{bmatrix}$$

**Notes**, <u>RNN</u> will use **more than one** matrix between 2 layers.

And we have formulas for $h1$, $h2$
$h_1 = w_{11}x_1 + w_{21}x_2 + w_{31}x_3 + b_1$
$h_2 = w_{12}x_1 + w_{22}x_2 + w_{32}x_3 + b_2$

$$
\mathbf{x} =
\begin{bmatrix}
x_1 & x_2 & x_3
\end{bmatrix},\quad
W =
\begin{bmatrix}
w_{11} & w_{12}\\
w_{21} & w_{22}\\
w_{31} & w_{32}
\end{bmatrix},\quad
\mathbf{b} =
\begin{bmatrix}
b_1 & b_2
\end{bmatrix}.
$$
In general, we have formulas for $h$
$$
\mathbf{h} =
\begin{bmatrix}
x_1 & x_2 & x_3
\end{bmatrix}
\begin{bmatrix}
w_{11} & w_{12}\\
w_{21} & w_{22}\\
w_{31} & w_{32}
\end{bmatrix}
+
\begin{bmatrix}
b_1 & b_2
\end{bmatrix}.
$$

$$
\mathbf{h} = \mathbf{x}W + \mathbf{b}.
$$
**equivalent** to  $\mathbf{h} = W^\top \mathbf{x} + \mathbf{b}$
Or more precise,
$$
h = f(XW + b)
$$
Because it needs **activation function.**
**Notes**, activation function appears on **all** hidden layers.


#### Disadvantages
There are too many [[Free parameters]], which are not important that we feed to neural networks. Making it more slowly.


### Related
[[Machine Learning]],
[[Deep Learning]],


**Tag**: #deep-learning 