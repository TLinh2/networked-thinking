### Description
Ripple carry is $O(n)$.
But parralel design add1 module is much more efficient.
Given double sized of add1-module looks like picture below.
![[image-P.3.1.png]]
a. Formula for $c$.
b. Formula for $p_{n+i}$
c. Formulas for a single sized add1-module.
d. Why add1-module is exponentially faster than ripple carry? Why add1-module is $O(log(n))$? 
### Key idea
a. c(1), c(2) is the carry output of add1-module1. Meaning their blocks are always added 1.
b. $p_{n+i}$  can be calculated by a formula that:
	if real carry output of previous block is *1*: $p_{n+i} = r_{i-1}$
	if real carry output of previous block is *0*: $p_{n+i} = a_{n+i}$
c. The same as part b.
d. Not done yet.

### What I learned
I learned how to construct a formula for my algorithm, my logic gates.
I learned how to calculate complexity O for that formula:
	Using calculus, I find optimal point.
	Plug the optimal point into original equation. We have the optimal values of it. And it can tell us the complexity of the algorithm.
	
Ex: Suppose $L(n) = 4 \sqrt{(2n)} - 4$.
Then it tells us, if $n$ grows, how $L(n)$ grows.
In this case, it is $O(\sqrt{n})$.

But it's not done yet. Because the best case is $O(log(n))$. My formula has a problem that the carry has **dependency** on each other. $$c_1 \rightarrow c_2 \rightarrow c_3 \rightarrow ...\rightarrow c_n $$
The best formula **parallelize** the carry, which I have not found yet.


