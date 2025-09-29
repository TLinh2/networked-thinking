> What about matrices multiplication with variables? 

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
(Check [[Matrix]] if you forget)
And it means,
***First***, convert 3 basis vectors $\begin{bmatrix}1 & 0 & 0 \\0 & 1 & 0 \\0 & 0 & 1\end{bmatrix}$ into $\begin{bmatrix}2 & 5 & 3 \\4 & 0 & 8 \\1 & 3 & 0 \end{bmatrix}$. This will create a new space.
***Second***, you will convert $\begin{bmatrix} x \\ y \\ z\end{bmatrix}$ from $\begin{bmatrix}1 & 0 & 0 \\0 & 1 & 0 \\0 & 0 & 1\end{bmatrix}$ space into the new created space. But it's variables, how can we convert it?
And here come the ***final*** step,
$\begin{bmatrix}-3 \\ 0 \\ 2\end{bmatrix}$, this is the **vector** that we need to **convert** $\begin{bmatrix} x \\ y \\ z\end{bmatrix}$ into, in the other ways, it's the **new** vector of $\begin{bmatrix} x \\ y \\ z\end{bmatrix}$ in the new space. So basically, we just need to find the **origin** in the **old** space.
That's the meaning of it.

> How can we **find** it?



