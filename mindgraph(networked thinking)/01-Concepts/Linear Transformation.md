#linear-algebra 
First, A transformation is simply a **function**.
And a transformation which is regarded as linear transformation when :
- Lines remain lines.
- Origin remains fixed.
![[linear-transformation.png]]

We can say,
A transformation T is said to be linear if the following two properties are true for any scalar $k$, and any input vectors $\vec{u}$ and $\vec{v}$.
1. $T(k\vec{v}) = kT(\vec{v})$
2. $T(\vec{u} + \vec{v}) = T(\vec{u}) + T(\vec{v})$

For example, remember when define a vector $\vec{v}\begin{bmatrix}1 \\ 2\end{bmatrix}$ . What does it mean?

It means $\vec{v}=1.\begin{bmatrix}1 \\ 0\end{bmatrix}+2.\begin{bmatrix}0 \\ 1\end{bmatrix}$ since we take $\begin{bmatrix}1 \\ 0\end{bmatrix}$ and $\begin{bmatrix}0 \\ 1\end{bmatrix}$ as two basis vector in 2d dimensional space.
If for some reasons, you don't like these basis vectors anymore, and now new vectors are,
$\begin{bmatrix}1 \\ 0\end{bmatrix}$ -> $\begin{bmatrix}1 \\ -2\end{bmatrix}$
$\begin{bmatrix}0 \\ 1\end{bmatrix}$ -> $\begin{bmatrix}3 \\ 4\end{bmatrix}$

> So what is the new position of $\vec{v}$? Or what are **new** positions of **all** vector (or in this case, you can think of it as points) in this new basis vector space? Is there a function that can take input **old** position and output is **new** position?

The new position of $\vec{v}$ is $\vec{v}=1.\begin{bmatrix}1 \\ -2\end{bmatrix}+2.\begin{bmatrix}3 \\ 4\end{bmatrix}=\begin{bmatrix}7 \\ 6\end{bmatrix}$ 
Or the new postions of all points are $x.\begin{bmatrix}1 \\ -2\end{bmatrix}+y.\begin{bmatrix}3 \\ 4\end{bmatrix}$ 
And from $\vec{v}\begin{bmatrix}1 \\ 2\end{bmatrix}$ to $\begin{bmatrix}7 \\ 6\end{bmatrix}$ is called **Linear Transformation.**

And, they combine two basis vectors into $$
\begin{bmatrix}
1 & 3 \\
-2 & 4
\end{bmatrix}
$$
This is called a **Matrix**. So basically, **Linear Transformation** is **Matrix**, but a matrix is not always **linear transformation**.
In general,
$$
L(\vec{v})=
\begin{bmatrix}
1 & 3 \\
-2 & 4
\end{bmatrix}
.\begin{bmatrix}x \\ y\end{bmatrix}
=x.\begin{bmatrix}1 \\ -2\end{bmatrix}+y.\begin{bmatrix}3 \\ 4\end{bmatrix}
$$
We can plug any old positions(x, y) into this formula and get the new postions in the new space.




---
