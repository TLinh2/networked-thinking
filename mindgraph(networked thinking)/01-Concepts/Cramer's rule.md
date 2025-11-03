Cramer's rule is that when we **change** the vector basis, the **area** made by them **also changed**, and 
we say it scaled by a **scalar**, and **every area, geometry** in the original will also be scaled by this scalar.
And we can use Cramer's rule to calculate the **transformed** vector, or the **original** one.

In 2D space, the determinant of two vectors represents the **area of the parallelogram** formed by those vectors.  

For example, with the standard basis vectors  
$\begin{bmatrix}1 \\ 0\end{bmatrix}$ and $\begin{bmatrix}0 \\ 1\end{bmatrix}$,  

the area is:  
$$
\det\!\Bigg(\begin{bmatrix}1 & 0 \\ 0 & 1\end{bmatrix}\Bigg) = 1
$$  
---

Now, suppose we transform the basis vectors:  

- From $\begin{bmatrix}1 \\ 0\end{bmatrix}$ to $\begin{bmatrix}2 \\ 1\end{bmatrix}$,  
- From $\begin{bmatrix}0 \\ 1\end{bmatrix}$ to $\begin{bmatrix}1 \\ -1\end{bmatrix}$.  

The area of the parallelogram also changes. We say it is scaled by a scalar.  
All other parallelograms in that space are scaled by the same scalar too.  

So we calculate:  
$$
\det\!\Bigg(\begin{bmatrix}2 & 1 \\ 1 & -1\end{bmatrix}\Bigg) = -3
$$  

Hence, the scaling factor is $-3$.  

---

> If we only know the transformed version of a vector, how can we recover the original one?  

We can use the **Cramer's rule**.  

Let vector $A = \begin{bmatrix}x_A \\ y_A\end{bmatrix}$.  
We can compute its coordinates using determinants with respect to the basis.  

- With the $x$-axis:  
$$
\det\!\Bigg(\begin{bmatrix}1 & x_A \\ 0 & y_A\end{bmatrix}\Bigg) = y_A
$$  

- With the $y$-axis:  
$$
\det\!\Bigg(\begin{bmatrix}x_A & 0 \\ y_A & 1\end{bmatrix}\Bigg) = x_A
$$  

---

We already know the tranformed version of the vector A, for example, $\begin{bmatrix}5 \\ 1 \end{bmatrix}$.
We compute the area after transformation,

- With the $x$-axis:  
$$
\det\!\Bigg(\begin{bmatrix}2 & 5 \\ 1 & 1\end{bmatrix}\Bigg) = -3
$$  

- With the $y$-axis:  
$$
\det\!\Bigg(\begin{bmatrix}5 & 1 \\ 1 & -1\end{bmatrix}\Bigg) = -6
$$
Then,
$$\frac{\det\!\Bigg(\begin{bmatrix}1 & x_A \\ 0 & y_A\end{bmatrix}\Bigg)}{\det\!\Bigg(\begin{bmatrix}2 & 5 \\ 1 & 1\end{bmatrix}\Bigg)} = \frac{y_A}{-3}=-3$$
$$\frac{\det\!\Bigg(\begin{bmatrix}x_A & 0 \\ y_A & 1\end{bmatrix}\Bigg))}{\det\!\Bigg(\begin{bmatrix}5 & 1 \\ 1 & -1\end{bmatrix}\Bigg))} = \frac{x_A}{-6}=-3$$

=> $x_A=2\text{ and }y_A=1$


#### Related : 


---
**Tag**: #linear-algebra 