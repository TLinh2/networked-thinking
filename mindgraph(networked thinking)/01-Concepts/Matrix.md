A matrix, basically is **composition** of some **vectors**.
For example,
	$\vec{v_1}\begin{bmatrix}0 \\ 1\end{bmatrix}$ and $\vec{v_2}\begin{bmatrix}2 \\ 0\end{bmatrix}$ combined and made the matrix $\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$.

### Matrices Multiplication
But what exactly is **matrices multiplication**?
> Eg,
> $\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$$\begin{bmatrix}1 & -2 \\1 & 0\end{bmatrix}$ = ?

To put it simple, it is the **transformation**.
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

### Multiplication with variables
We have seen a lot of these,
$$
\begin{cases}
2x + 5y + 3z = -3 \\
4x + 0y + 8z = 0 \\
1x + 3y + 0z = 2
\end{cases}
$$

What does it mean?

We have seen a lot of these,
$$
\begin{cases}
2x + 5y + 3z = -3 \\
4x + 0y + 8z = 0 \\
1x + 3y + 0z = 2
\end{cases}
$$

What does it mean?
We have known that it's **combined** from
$$
\begin{bmatrix}
2 & 5 & 3 \\
4 & 0 & 8 \\
1 & 3 & 0
\end{bmatrix}
\begin{bmatrix}
x \\ y \\ z
\end{bmatrix}
=
\begin{bmatrix}
-3 \\ 0 \\ 2
\end{bmatrix}
$$

And it means,
***First***, convert 3 basis vectors $\begin{bmatrix}1 & 0 & 0 \\0 & 1 & 0 \\0 & 0 & 1\end{bmatrix}$ into $\begin{bmatrix}2 & 5 & 3 \\4 & 0 & 8 \\1 & 3 & 0 \end{bmatrix}$. This will create a new space.
***Second***, you will convert $\begin{bmatrix} x \\ y \\ z\end{bmatrix}$ from $\begin{bmatrix}1 & 0 & 0 \\0 & 1 & 0 \\0 & 0 & 1\end{bmatrix}$ space into the new created space. But it's variables, how can we convert it?
And here come the ***final*** step,
$\begin{bmatrix}-3 \\ 0 \\ 2\end{bmatrix}$, this is the **vector** that we need to **convert** $\begin{bmatrix} x \\ y \\ z\end{bmatrix}$ into, in the other ways, it's the **new** vector of $\begin{bmatrix} x \\ y \\ z\end{bmatrix}$ in the new space. So basically, we just need to find the **origin** in the **old** space.
That's the meaning of it.


### Rank of matrices
$\begin{bmatrix}0 & 2 \\1 & 0\end{bmatrix}$ has a rank of 2,
But $\begin{bmatrix}0 & 2 \\0 & 1\end{bmatrix}$ has a rank of 1, why?
[[Rank of Matrices]]


[[Diagonal Matrix]]

---
**Tag**: #linear-algebra 