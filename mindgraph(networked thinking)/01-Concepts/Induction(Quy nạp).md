Induction (Quy nạp) is the useful method to prove an infinite case is true. 
Idea:
- Prove the base case ($n=0$ or $n=1$)
- Then show that if it's true for k then n is true.

For example:
	Prove that $1 + 2 + 3 + ... + n = \frac{n(n+1)}{2}$ is true.
	**First**, prove the base case ($n=1$)
		$1=\frac{1(1+1)}{2}$, the formula is true.
	**Second**, we prove it's true for k.
		Suppose the formula is true for $n=k$ .
		$1+2+...+k=\frac{k(k+1)}{2}​$
	**Third**, prove that it's true for n = k + 1.
		We have $1 + 2 + 3 + ... + k = \frac{k(k+1)}{2}$ and $1+2+3+...+n$ and $n=k+1$ mean:
			$1+2+3+...+k+k+1$ 
			$=\frac{k(k+1)}{2}+k+1$
			$=\frac{(k+1)(k+2)}{2}$
		Oh n = k + 1. So 
			$=\frac{n(n+1)}{2}$
		There it is.


---
**Tag**: #logic 