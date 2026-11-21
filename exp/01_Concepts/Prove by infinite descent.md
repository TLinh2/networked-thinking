## Idea
1. Assume that a positive integer solution exists. 
2. Among all such solutions, choose the **smallest** one. 
3. Construct another solution with the same property but **strictly smaller**. 
4. This contradicts the minimality of the chosen solution. 
5. Therefore, the original assumption is false.


### Example
Prove that $\sqrt{2}$ is irrational.
**Proof**
Suppose, for the sake of contradiction, that $\sqrt{2}$ is rational.
Choose the least positive integer $q$ such that $(\sqrt{2}-1)q$ is a nonnegative integer.
Define
$$
q' = (\sqrt{2}-1)q.
$$
Since $0 < \sqrt{2}-1 < 1$ and $q>0$, multiplying the inequality by $q$ yields $0 < (\sqrt{2}-1)q < q,$
that is,
$$
0 < q' < q.
$$
Next, observe that
$$
\begin{aligned}
(\sqrt{2}-1)q'
&= (\sqrt{2}-1)^2q \\
&= (3-2\sqrt{2})q \\
&= q - 2(\sqrt{2}-1)q \\
&= q - 2q'.
\end{aligned}
$$
Since $q$ and $q'$ are integers, $q-2q'$ is an integer.
Moreover, because $q'>0$ and $\sqrt{2}-1>0$, $(\sqrt{2}-1)q' > 0.$
Hence, $(\sqrt{2}-1)q'$is a nonnegative integer.
Therefore, $q'$ is a positive integer satisfying the same property as $q$, but $q' < q,$
contradicting the minimality of $q$. Hence our assumption was false, and $\sqrt{2}$ is irrational.