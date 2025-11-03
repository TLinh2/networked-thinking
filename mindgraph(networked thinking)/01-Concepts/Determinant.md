#linear-algebra
**Determinant**(det) of **2** vectors such as $$
\begin{bmatrix}
1 & 3 \\
-2 & 4
\end{bmatrix}
$$is the area that 2 vectors made in space. 

Similarly, **determinant** of **3** vectors such as
$$
\begin{bmatrix}
1 & 3 & 2 \\
-2 & 4 & 1 \\
0 & 2 & 3
\end{bmatrix}
$$is the volume that 3 vectors made in space.

> What if $det < 0$?

In this case, it happens when two vectors flipped on the other side.
![[negative-det.mp4]]
So how can we know in 3d dimension, the volume has been created by 3 vectors is negative or not?
=> **Right hand rule.**
![[det-right-hand-rule.png]]


> Okay, how can we calculate the determinant now?

Cho hai vector  
$\vec{v_1} = \begin{bmatrix} a \\ b \end{bmatrix}, \quad \vec{v_2} = \begin{bmatrix} c \\ d \end{bmatrix}$  
Định thức của ma trận tạo bởi hai vector này là:  

$\det \begin{bmatrix} a & c \\ b & d \end{bmatrix} = ad - bc$
> Why do we have this formula? Where does it come from? Why **a** have to multiply with **d** and have to "**- bc**"?

![[determinant-proof.png]]




