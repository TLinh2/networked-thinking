Actually, at first we have always taken the vector $\begin{bmatrix}1 \\ 0\end{bmatrix}$ and $\begin{bmatrix}0 \\ 1\end{bmatrix}$ as two basis vector in 2d space. 
Suppose we have $\vec{v} \begin{bmatrix}3 \\ 2\end{bmatrix}$
![[vector-basis.png]]mean :
$$3.\begin{bmatrix}1 \\ 0\end{bmatrix} + 2.\begin{bmatrix}0 \\ 1\end{bmatrix}$$
**3** x vector basis (*X*).
**2** x vector basis (*Y*).

And as long as two vectors are independent we can take it as basis vectors.
For example:
$\begin{bmatrix}1 \\ 2\end{bmatrix}$ and $\begin{bmatrix}2 \\ 1\end{bmatrix}$ is also **correct**.
$\begin{bmatrix}1 \\ 2\end{bmatrix}$ and $\begin{bmatrix}2 \\ 4\end{bmatrix}$ is **incorrect** (dependently).

> Why is it incorrect? What is independently? dependently?

![[vector-dependently.png]]Like this one, in this case, 2 vectors is regarded as dependently because we cannot present all vector in 2d dimensional space through these 2 vectors. And the dimension now, is collapsed down to 1 **dimension**. That is actual **independence/dependence**.

### Standard basis
The standard basis is a set of linearly independent vectors, where each vector has exactly one entry equal to **1** and all the other entries equal to **0**.

Với $\mathbb{R}^2$:  

$$
e_1 = (1,0), \quad e_2 = (0,1)
$$  

Với $\mathbb{R}^3$:  

$$
e_1 = (1,0,0), \quad e_2 = (0,1,0), \quad e_3 = (0,0,1)
$$

---
**Tag**: #linear-algebra 