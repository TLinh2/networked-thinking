> What is linear? Why is it related to vector?

![[linear-combination.mp4]]
If we fix one of the scalar, and the other value can change freely, the way it created will be a straight **line**. And that's **linear**.

Consider two vectors in $\mathbb{R}^2$:

$$
v_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, \quad
v_2 = \begin{bmatrix} 3 \\ 4 \end{bmatrix}
$$

A linear combination of $v_1$ and $v_2$ would be:

$$
w = c_1 v_1 + c_2 v_2
= c_1 \begin{bmatrix} 1 \\ 2 \end{bmatrix}
+ c_2 \begin{bmatrix} 3 \\ 4 \end{bmatrix}
= \begin{bmatrix} c_1 + 3c_2 \\ 2c_1 + 4c_2 \end{bmatrix}
$$
All of these linear combinations that the vectors can create is called **Span** or [[Column Space]].

---
**Tag**: #linear-algebra 