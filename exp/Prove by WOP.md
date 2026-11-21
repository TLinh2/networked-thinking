### Well ordering principle
```
Well-ordering principle (WOP) states that for any nonegative set, there exists an element c such that c is the smallest one.
```
---
### Method

> **Note**: **WOP** is only used for **nonnegative** **integer** sets.

Prove $\forall x \in N^* (P(x))$ is **True**.
- Assume for contradiction, $P(x)$ is **False** for some $x$ (counterexamples). 
- Let $C$ be the set containing all that counterexamples.
- Then, by WOP, there exists the smallest element $c$ such that $P(c)$ is **False**.
- Finding contradiction, often by finding that there exists a number $n \in C|n < c$.
- But $c$ is the smallest element in $C$, this is contradiction. Hence, $C$ is empty.
- Therefore, $\forall x \in N^* (P(x))$ is **True**.

