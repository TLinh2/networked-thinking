![[Pasted image 20261005151202.png]]
### Key idea
Prove by case analysis.
Let $F = P \lor Q \lor R$
Let $G = (P \land \lnot (Q)) \lor (Q \land \lnot (R)) \lor (R \land \lnot (P)) \lor (P \land Q \land R)$
We prove $F \rightarrow G$ and $G \rightarrow F$.
($F \rightarrow G$)
	If $F$ is true, then at least $P$, $Q$ or $R$ is true.
		Case ($P$ is true,  $Q$ is false):
			Prove $G$ is true.
		Case ($Q$ is true,  $R$ is false):
			Prove $G$ is true.
		Case ($R$ is true,  $P$ is false):
			Prove $G$ is true.
		Case ($P$ is true, $Q$ is true, $R$ is true)
			Prove $G$ is true.
	Hence, $F \rightarrow G$.
($G \rightarrow F$)
	If G is true, since G is disjunction, at least one of its four terms is true.
		Case ($P \land \lnot (Q)$): then $P$ must be true.
			Prove $F$ is true.
		Case ($Q \land \lnot (R)$): then $Q$ must be true.
			Prove $F$ is true.
		Case ($R \land \lnot (P)$): then $R$ must be true.
			Prove $F$ is true.
		Case ($P \land Q \land R$):
			Prove $F$ is true.
	Hence, $G \rightarrow F$.
Therefore, $F \iff G$.
### What I learned
[[Prove an if]]
[[Prove an iff]]