##### Forwarding formula
In mathematics equation, we use $$
y = w^T \cdot x + b
$$
For example,  $w =\begin{bmatrix}1 & 2 & 3 \\4 & 5 & 6\end{bmatrix}\qquad$, $w^T=\begin{bmatrix}1 & 4 \\2 & 5 \\3 & 6 \end{bmatrix}\qquad$
This is [[Transposed matrix]].

##### Loss function
The squared error
$$
l^{(i)}(\mathbf{w}, b)
=
\frac{1}{2}
\left(
\hat{y}^{(i)} - y^{(i)}
\right)^2
$$
$\frac{1}{2}$ is just convenient for derivative.
And to measure the quality of a model on the entire dataset of examples, we use
$$
L(\mathbf{w}, b)
=
\frac{1}{n}
\sum_{i=1}^{n}
l^{(i)}(\mathbf{w}, b)
=
\frac{1}{n}
\sum_{i=1}^{n}
\frac{1}{2}
\left(
\mathbf{w}^{\top}\mathbf{x}^{(i)}
+
b
-
y^{(i)}
\right)^2
$$
and we try to minimize this.


+) Vector column is considered to be a point in space (**not** row)$$
\begin{bmatrix}
1 \\
2 \\
3 \\
\vdots \\
10
\end{bmatrix}
$$
