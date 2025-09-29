But what exactly is **matrices multiplication**?
> Eg,
> $\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$$\begin{bmatrix}1 & -2 \\1 & 0\end{bmatrix}$ = ?

In this example, matrix multiplication is just linear transformation. **Remember we need to read from right to left.**
First, we transform two basis vectors  $\begin{bmatrix}0 & 1 \\1 & 0\end{bmatrix}$ into $\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$. We have a new space with two new basis vectors.
Second, we need to find the new position of $\vec{v_1}\begin{bmatrix}1 \\ 1\end{bmatrix}$ and $\vec{v_2}\begin{bmatrix}-2 \\ 0\end{bmatrix}$ in that new space.
Linear transformation,
new $\vec{v_1}\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$$\begin{bmatrix}1 \\1 \end{bmatrix}$ = $1.\begin{bmatrix}0 \\1 \end{bmatrix}+1.\begin{bmatrix}2 \\0 \end{bmatrix}$ = $\begin{bmatrix}2 \\1 \end{bmatrix}$
new $\vec{v_2}\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$$\begin{bmatrix}-2 \\0 \end{bmatrix}$ = $(-2).\begin{bmatrix}0 \\1 \end{bmatrix}+0.\begin{bmatrix}2 \\0 \end{bmatrix}$ = $\begin{bmatrix}0 \\-2 \end{bmatrix}$
So our result is,

$\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$$\begin{bmatrix}1 & -2 \\1 & 0\end{bmatrix}$ =$\begin{bmatrix}2 & 0 \\1 & -2\end{bmatrix}$

We do **exactly** **the same** with **3x3** matrix or **nxn** matrix multiplication.

> But what if **mxn** matrices (or non-square matrices) multiplication?
	For example,
$$ \begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6
\end{bmatrix}
\cdot
\begin{bmatrix}
7 & 8 \\
9 & 10 \\
11 & 12
\end{bmatrix}
=
\begin{bmatrix}
58 & 64 \\
139 & 154
\end{bmatrix} $$
