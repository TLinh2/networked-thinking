## Mad
### 1. Discrete Mad
#### 1.1. Logic
##### 1.1.1. Logical Formula
[[Logical Laws]]
[[Valid, satisfiable]]
##### 1.1.2. Disjunction and conjunction
**Disjunction** is the formula which contains **OR**
$$P \lor Q$$


**Disjunctive normal form (DNF)**
	A formula is disjunctive normal form when:
	- Contain **distinct** variable
	- There are **AND** terms connected by **OR**
	$P \lor (P \land Q)$
	$A \lor B \lor (C \land D)$
	But this is **not** DNF: $A \land B \land \lnot B \land C$ because B appears **twice** in **one**  AND terms.

**Full DNF**
	In each **AND** term, **all** varibles must appear once.
**Canonical DNF**
	Canonical DNF is full DNF **without** duplicates.

| **Full DNF**      | $$(\neg A \land B \land C)\lor(\neg A \land B \land \neg C)\lor(\neg A \land \neg B \land C)\lor(\neg B \land \neg A \land C)$$ |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Canonical DNF** | $$(\neg A \land B \land C)\lor(\neg A \land B \land \neg C)\lor(\neg A \land \neg B \land C)$$                                  |


**Conjunction** is the formula which contains **AND**
$$P \land Q$$
**Conjunctive normal form (CNF)**
	A formula is disjunctive normal form when:
	- Contain **distinct** variable
	- There are **OR** terms connected by **AND**
	$P \land (P \lor Q)$
	$A \land B \land (C \lor D)$
	But this is **not** CNF: $A \lor B \lor \lnot B \lor C$ because B appears **twice** in **one**  AND terms.

**Full CNF**
	In each **OR** term, **all** varibles must appear once.
**Canonical DNF**
	Canonical DNF is full CNF **without** duplicates.

| **Full DNF**      | $$(\neg A \lor B \lor C)\land(\neg A \lor B \lor \neg C)\land(\neg A \lor \neg B \lor C)\land(\neg B \lor \neg A \lor C)$$ |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Canonical DNF** | $$(\neg A \lor B \lor C)\land(\neg A \lor B \lor \neg C)\land(\neg A \lor \neg B \lor C)$$                                 |

##### 1.1.3. Statement, Proposition, Predicate
**Statement**
	Example: The earth is round.
	A statement doesn't have to be false or true.

**Proposition**
	A proposition have to be false or true.
	Example: “7 is an even number.”

**Predicate**
	Predicate is a statement is true or false depends on what value is plugged into it.
	For example,
		$x+1=2$
		if $x=1$, the statement is true.
		if $x=4$, the statement is false.

##### 1.1.5. Quantifier
[[Existential Quantifier]]
[[Universal Quantifier]]
[[Universe of Discourse]]

##### 1.1.6. Variable
[[Bound variable]]

#### 1.2. Methods of proving
- [[Prove an if]]
- [[Prove by cases]]
- [[Prove an iff]]
- [[Prove by infinite descent]]
- [[Prove by WOP]]
- [[Prove by Induction]]
- 
- Unknown method- Proving there are infinitely many ...
> 	**Không cần chứng minh điều đúng với mọi phần tử. Chỉ cần chứng minh các ngoại lệ là hữu hạn.**
	Sau đó dùng vô hạn − hữu hạn = vô hạn.
#### 1.3. Mathematical Data Types
##### 1.3.1. Set
> A **set** is a bunch of objects.

**Cardinality of a set**
The cardinality $|A|$ of $A$ is the number of elements in $A$.

[[Set]]
[[Truth set]]
[[Multiset]]
[[Index set]]
[[Indexed Family]]
[[Power set]]
[[Empty set]]

Suppose $F$ is a **famlily** of sets. 
$$\cup F = \{x | \forall A \in F (x \in A)\}= \{x | \forall A (A \in F \implies x \in A)\}$$
$$\cap F = \{x | \exists A \in F (x \in A)\}
	= \{x | \exists A (A \in F \land x \in A)\}
$$
Suppose $I = \{1, 2, 3, ..., 100\}$
$F = \{A_i|i\in I\}$
- $\cup F = \cap_{i \in I} A_i = \{x | \forall i \in I (x \in A_i)\}$    
- $\cap F = \cup_{i \in I} A_i = \{x | \exists i \in I (x \in A_i)\}$

##### 1.3.2. Sequence
> A sequence is a set but elements in one sequence can be the same.

**Properties**
1. Elements can be the **same**
	For example,
	$\{a, b, c\}$ is a **set**.
	$\{a, a, b\}$ is a **sequence**.
2. Different **order** = different sequences
	$\{a, a, b\} \neq \{a, b, a\}$ 

**Cartesian product**
A **Cartesian** product of sets is $$S_1 \times S_2 \times...\times S_n$$
a new set consisting all **sequences** that the **first** element is drawn from $S_1$, the **second** drawn from $S_2$, and so **forth**.
And $(x,y) \in S_1 \times S_2 \iff (x \in S_1) \land (y \in S_2)$ 
Example,
	$N \times {a, b} = \{(0, a), (0, b), (1, a), (1, b), ... \}$  

$S^n$ is a product of **n** copies of the set $S$.
For example,
$S = \{0, 1\}$
$S^3 = S \times S \times S = \{(0, 0, 0), (0, 0, 1), (0, 1, 0), (0, 1, 1), (1, 0, 0), (1, 0, 1), (1, 1, 0), (1, 1, 1)\}$

##### 1.3.3. Function
1. **Domain, codomain, range and image**
	If we have function $f: A \rightarrow B$,
		**A** is the set of all valid inputs ([[domain]]).
		**B** is the set of all outputs ([[codomain]]).
		For example,
		$$f : R \rightarrow R,f(x)=x^2$$
		$A = R$ (**domain**)
		$B = R$ (**codomain**) 
		Suppose $S$ is a subset of $A$. Then $f(S)$ is the set all of all values $f$ takes when it is applied to elements of $S$. 
		For example,
		$$f(x) = \frac{1}{x^2}$$
		$S = [1,2]$
		$f(S) = f([1,2]) = [\frac{1}{4}, 1]$
		$[\frac{1}{4}, 1]$ is the **image**.
		Then, the set of values that arises when applying $f$ to all possible arguments is **Range**.
		$[0, \infty)$ is the **range**.
	

2. **Total** and **partial** function
	**Every** elements in domain need **not** to be assign a value.
	A function $f$ may have $\{(x_1, undefined), (x_2, undefined), ...\}$ 
	For example,
	$$f(x) = \frac{1}{x^2}$$
	where $(0, undefined)$ appears. That function called **partial** function. The full one is **total** function.
		
3. Function **Composition**
	**Idea**
	We have $x$, then apply function $f$ to it: $f(x)$ and then apply function $g$ to $f(x)$: $g(f(x))$, it's called composition or can be written as $g \circ f$.
	**Definition**
	Function $f : A \rightarrow B$ and $g : B \rightarrow C$, the composition, $g \circ f$, of $g$ with $f$  is defined to be the function from $A$ to $C$ by the rule:$$(g \circ f)(x)::=g(f(x))$$
4. Function, total, surjective, injective and bijective

b. Some funtions: [[Logarithm]], [[Integral]]

#### 1.4. Relation
- **Relation** chỉ trả lời câu hỏi: _"Hai đối tượng này có quan hệ không?"_
- **Function** trả lời câu hỏi mạnh hơn: _"Mỗi đối tượng ở bên trái liên hệ với đúng một đối tượng ở bên phải."_
Nói cách khác:
> **Relation là khái niệm tổng quát, còn function là một trường hợp đặc biệt của relation.**

##### 1.4.1. Definition
Suppose $R$ is a relation from $A$ to $B$. 

Example,
Let $L = \{(s,r) ∈ S × R | \text{ the student s lives in the dorm room r}\}$. Then $L$ is a **relation** from $S$ to $R$.
Let $E = \{(s,c) ∈ S × C | \text{ the student s is enrolled in the course c}\}$. Then $E$ is a **relation** from $S$ to $C$.
Let $T = \{(c,p) ∈ C × P | \text{ the course c is taught by the professor p}\}$. Then $T$ is a **relation** from $C$ to $P$.

##### 1.4.2. Properties
1. **Domain** of R
$$Dom(R) = \{a \in A | \exists b \in B((a,b) \in R)\}$$
2. **Range** of R
$$Ran(R)=\{ b \in B | \exists a \in A ((a,b) \in R)\}$$
3. **Inverse** of R
$$R^{-1}=\{(b,a) \in B \times A |(a,b) \in R \}$$
**Composition**
	Suppose $R$ is a relation from $A$ to $B$ and $S$ is a relation from $B$ to $C$.
	Then the **composition** of $S$ and $R$ is $S \circ R$ from $A$ to $C$ .
	$$S \circ R = \{(a,c) \in A \times C | \exists b \in B((a,b) \in R \land{(b,c)} \in S)\}$$

##### 1.4.3.  Binary relations
Binary relations are relations between two objects.
A binary relation is:
- A **function** \[$\le 1$ out\].
- **Total** \[$\ge 1$ out].
- An **injection** \[$\le 1$ in].
- A **surjection** \[$\ge 1$ in].
- A **bijection** \[$= 1$ in and $= 1$ out].
- **Empty** \[$= 0$ out].
$$R: A \rightarrow B$$
(This image below show an example for a **graph** of R).

![[relation.png]]
```
1 out: Every point in A has at most 1 arrow point out.
1 in: Every point in B has at most 1 arrow point in.
```

#### 1.5. State Machines
> State machines are simple and abstract model of step-by-step processes.

- is **binary** relation on a set.
- The **elements** of the set are called **states**.
- An **arrow** is called a **transition**.
![[state-machines(1).png]]

![[Pasted image 20261118011128.png]]

Definitions:
An **execution** of the state machine is a sequence of states that
- begins with start state.
- if $q$ and $r$ are consecutive, $q \rightarrow r$.

**Invariant Principle**
 A preserved Invariant is property that is preserved after series of operation or steps. Similar to Induction but applied to states.
Invariant principle cho chúng ta biết một thứ có thể xảy ra hoặc không mà không cần thử hết các trường hợp.

Preserved Invariant is a predicate $P$ on **states** such that **if**:
- $P(q)$ is true
- $q \rightarrow r$
then $P(r)$ is true.

**Partial Correctness** and **Termination**
To verify a program, it needs two required properties.
#### 1.6. Graph theory
Definition of a graph
A graph $G = \{V(G), E(G)\}$
- $V(G)$: A set of **vertices** of $G$ (an element is called **vertex**)
- $E(G)$: A set of **edges** of $G$, each of its element can be represented as $\{u, v\}$ or $\langle u - v \rangle$ with 
	- $u$: start point
	- $v$: end point
Some definitions:
1. **Vertices** are said to be **adjacent** if they are endpoint of the **same** edge.
2. An **edge** is **incident** to each of its endpoints.
3. The number of **edges** incident to a vertex v is **degree** of vertex: $deg(v)$.
##### 1.6.1. Directed Graph
Directed graph is a graph **with** directed arrows.
![[digraph.png]]
##### 1.6.2. Simple Graph
Simple Graph is a graph **without** directed arrows.
##### 1.6.3. Other defintions
**Matching** - a set of edges such that no shared vertices among the edges.
For example,
$G = (V , E)$
![[graph.png]]
$M = \{C - F, A - D\}$ is a matching because every node has degree of 1.

A matching is **perfect** if it has size $\frac{|V|}{2}$. Meaning every node has its pair.

**Walks** and **Paths**
A walk is the sequence of edges. 
A path is a walk but no repeated edges.
For example,
![[digraph.png]]
- A walk: $1 \langle 1 \rightarrow 2 \rangle 2$ $2 \langle 2 \rightarrow 4 \rangle 4$  $12 \langle 12 \rightarrow 12 \rangle 12$ $12 \langle 12 \rightarrow 12 \rangle 12$
- A path: $1 \langle 1 \rightarrow 2 \rangle 2$ $2 \langle 2 \rightarrow 4 \rangle 4$  $12 \langle 12 \rightarrow 12 \rangle 12$



---


### 2. Probability
[[Law of large numbers]]

---
### 3. Linear Algebra
##### Vector
Vector is not only an instruction how to get from A to B, 
People abstract it, for example, 
$$(3,4)$$
This means: Go to right side **3** steps, and go up **4** steps.
[[Transposed matrix]]

Suppose we have a matrix A and a matrix B,
$$C=A\times B$$
Matrix mulplication is defined as: take **row** i of matrix A times with **column** j of matrix B.
![[matrix-multiplication.png]]
So in programming, 
if we have a matrix X which has shape $(16512, 13)$, which means there are $16512$ records, each has **13** features, we need W which has shape $(13, 1)$, and code is below,
y = X_train @ W + b

---
### 4. Calculus
$$\frac{dy}{dx} = \text{Instantaneous rate of change}$$
Nói cách khác là tốc độ thay đổi **tức thời** của y theo x. Hay còn được hiểu là tốc độ thay đổi của y tại điểm x đó, vì y sẽ thay đổi nếu di chuyển x.
Lấy ví dụ:
$y=x^2$,
$x = 3 \rightarrow y = 9$
$x = 4 \rightarrow y = 16$
$dy = 7$, trong khi $f'(3)$ là $2x = 2.3 = 6$
Vì thế, $\frac{dy}{dx}$ **không phải** là nếu x thay đổi 1 đơn vị thì y sẽ thay đổi một khoảng là $dx$.
**Chính xác** hơn là, $\frac{dy}{dx}$ là nếu x thay đổi một khoảng rất nhỏ thì y sẽ thay đổi một khoảng là $dx$.


**Differentiable** and **continuous**
If a function $f(x)$ is **differentiable** at $x = a$, that means we can calculate $f'(x)$.
If a function $f(x)$ is not **continuous**, that means f(x) have at least one of these conditions:
- Removable discontinuity
- Jump discontinuity
	Example: $$
	f(x) =
	\begin{cases}
	0, & x < 0 \\
	1, & x \geq 0
	\end{cases}$$
	The value of $x$ jump from 0 to 1.
- Infinite discontinuity
	Example: $\frac{1}{x}$

---
### 5. Others
[[The geometric series formula]]
$$1 + r + r^2 + ...+ r^{n-1} = \frac{r^{n} - 1}{r - 1}$$

[[e]]
[[i]]
##### Degree và Radian
Góc là gì?
Góc là lượng quay để biến một hướng thành hướng khác.
👉 Không cần hai đường thẳng — chỉ cần **một chuyển động quay**.

![[radian.png]]
[[Degree]] là một đơn vị đo góc, nhưng bản chất chỉ là tên gọi do con người quy ước.
Ví dụ, một vòng tròn có số đo góc là $360\degree$, con số này là do con người tự quy ước. Nói cách khác là, một hình tròn được chia ra **360** phần bằng nhau.
[[Radian]] cũng là đơn vị đo góc nhưng nó gần với bản chất của góc hơn. Dựa vào định nghĩa của nó, khi đi hết một vòng tròn thì ta sẽ có góc: $\alpha = 2 \pi$ (radian).
##### Sin và cos
Sin và cos thực chất chính là mô tả chuyển động quay của hình tròn.
Cụ thể hơn, $sin(\alpha)$ chính là tọa độ y, $cos(\alpha)$ là tọa độ x tại điểm đó.
![[sin-cos.png]]
![[sin-and-cos.png]]

| $\alpha$ (độ) | $\alpha$ (rad)   | $\sin(\alpha)$       | $\cos(\alpha)$       |
| ------------- | ---------------- | -------------------- | -------------------- |
| $0^\circ$     | $0$              | $0$                  | $1$                  |
| $45^\circ$    | $\frac{\pi}{4}$  | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{2}}{2}$ |
| $90^\circ$    | $\frac{\pi}{2}$  | $1$                  | $0$                  |
| $180^\circ$   | $\pi$            | $0$                  | $-1$                 |
| $270^\circ$   | $\frac{3\pi}{2}$ | $-1$                 | $0$                  |
| $360^\circ$   | $2\pi$           | $0$                  | $1$                  |
Tại điểm có góc $180^\circ$, $sin(180^\circ)=0$
Tại điểm có góc $360^\circ$, $sin(360^\circ)=0$

> Vậy sóng sin và cos thì sao?

![[sin-and-cos-wave.mp4]]
Thực chất dao động điều hòa hay sóng sin và cos chính là hình chiếu của chuyển động tròn đều. Sóng sin là hình chiếu của chuyển động quay bán kính R lên trục y, còn sóng cos là hình chiếu của nó lên trục x.
**Dạng sin**  
  
$$  
x(t)=R\sin(\omega t+\varphi)  
$$  
  
**Dạng cos**  
  
$$  
x(t)=R\cos(\omega t+\varphi)  
$$  
  
Trong đó:  
  
- $R$: biên độ dao động/ bán kính chuyển động tròn đều
- $\omega$: tần số góc $(\text{rad/s})$  
- $t$: thời gian  
- $\varphi$: pha ban đầu  
- $\omega t+\varphi$: pha dao động tại thời điểm $t$

> Tại sao có thể nói nó là **hình chiếu**?

Hình chiếu là lấy một điểm trong không gian và thả bóng của nó xuống một đường hoặc mặt phẳng theo hướng nào đó.
Đây chính là lý do:
- **Sin**: hình chiếu của chuyển dộng tròn đều lên trục **y**.
- **Cos**: hình chiếu của chuyển động tròn đều lên trục **x**.
![[projection-sin-cos.mp4]]

###### Complex plane and harmonic motion
If we want to represent a complex number by cos or sin, we have
![[cos-sin-in-complex-plane.png]]
- normal: $z=a+bi$
=> **trigonometry**: $z=Rcos(\theta)+iRsin(\theta)$ 
According to [[Euler's formula]], $e^{i\theta} = \cos \theta + i \sin \theta$ which is followed by $$R e^{i\theta} = R\cos \theta + i R \sin \theta$$
>That means any point in complex plane can be represented by rotational motion with:
>	- radius: **R**
>	- angle: $\theta$

According to formulas of **harmonic motion**, 
$\theta$ can be represented by $$\theta=wt$$
- $w$ (rad/s): speed of uniform circular motion
- $t$ (s): time rotation
We transform representation of a **point** in complex plane $\theta$ to representation of a rotational **motion** $wt$.
Therefore, we have $$R e^{i {wt}} = R\cos ({wt}) + i R \sin ({wt})$$
![[circular-motion.mp4]]


#### Fourier Transform
[[Fourier Transform]]
$$  
F(\omega)  
=  
\int_{-\infty}^{\infty}  
f(t)\,e^{-i\omega t}\,dt  
$$
- $f(t)$: tín hiệu liên tục trong miền thời gian  
- $F(\omega)$: tín hiệu trong miền tần số  
- $\omega$: tần số góc $(\text{rad/s})$  
- $e^{\pm i\omega t}$: các sóng cơ sở (sin/cos)  
  
Ý tưởng = phân tích tín hiệu thành tổng các dao động điều hòa.
According to [[Euler's formula]], we have $e^{-i\omega t} = \cos(\omega t) - i\sin(\omega t)$, and it is followed by
$$  
f(t)\,e^{-i\omega t}  
=  
f(t)\cos(\omega t) - i\,f(t)\sin(\omega t)  
$$
- $e^{-i\omega t}$: a rotating vector (uniform circular motion)
- $f(t)$: length of the vector
=> $f(t)e^{-i\omega t}$: rotating + scaling
or we can say,
- $e^{-i\omega t}$: âm chuẩn, bộ dò tần số
- $f(t)$: một hàm bất kỳ đàu vào


##### Discrete Fourier Transform
[[Discrete Fourier Transform]]
$$  
X[k]  
=  
\sum_{n=0}^{N-1}  
x[n]\,e^{-i\frac{2\pi}{N}kn}  
$$
- $x[n]$: tín hiệu rời rạc
- $X[k]$: tần số thứ k mạnh bao nhiêu
- $N$: tổng số sample
- $\frac{2\pi}{N}$: chuẩn hóa để sau N bước thì quay được một vòng tròn

- $n$: chỉ số thời gian (sample index)
- $k$: chọn tần số để kiểm tra, ví dụ,
	$k = 1$ -> sóng quay chậm
	$k = 5$ -> sóng quay nhanh hơn

#### Group, ring, field
Khi muốn xây dựng một object toán học mới, ta cần **định nghĩa nó như một cấu trúc**, bằng cách:
- chọn tập phần tử
- định nghĩa phép toán
- và quyết định các tiên đề (thường theo mẫu nhóm, vành, hoặc trường)  
    để đảm bảo hệ đó **nhất quán và tính toán được**

- Muốn đơn giản → [[Group]]
- Muốn thêm nhân → [[Ring]]
- Muốn chia được → [[Field]]

**Tính chất đóng** (Closure)
Đối với các phép cộng trừ nhân chia, trong một số tập hợp, nó thể hiện tính chất đóng, nghĩa là
$a, b \in Q$
$a + b =c, c \in Q$



#### Complex number
Complex number là mở rộng của số thực, để có thể mô tả $\sqrt{-1}$ hay $i$.
Cũng giống như,
1. **$\mathbb{N} \rightarrow \mathbb{Z}$**  
    Thêm **nghịch đảo cộng** (số âm)  
    Ví dụ: $3 + (-3) = 0$
2. **$\mathbb{Z} \rightarrow \mathbb{Q}$**  
    Thêm **phép chia** (không phải lúc nào cũng chia được trong $\mathbb{Z}$)  
    Ví dụ: $\frac{1}{2} \in \mathbb{Q}$
3. **$\mathbb{Q} \rightarrow \mathbb{R}$**  
    Lấp “lỗ hổng liên tục” (số **vô tỉ**, giới hạn)  
    Ví dụ: $\sqrt{2} \in \mathbb{R}$
4. **$\mathbb{R} \rightarrow \mathbb{C}$**  
    Giải được **mọi** phương trình đa thức  
    Ví dụ: $x^2 + 1 = 0 \Rightarrow x = i$

Như vậy, [[Complex number]] ra đời, và nó là một **Field** vì chúng ta muốn giữ lại những tính chất của Field với nó.

##### Tính chất quan trọng
Nhân complex number -> vừa **scale** vừa **quay**.

Đây chính là lý do mà số phức rất mạnh, khi quay một hệ trên không gian 2D, chúng ta cần ma trận quay, trong khi trên mặt phẳng phức chỉ cần $e^{i\omega t}$.
Sau khi nhân với $e^{i\omega t}$, độ lớn nó **không đổi** và bị **rotate** thêm góc: $\omega t$.
- $\omega$ (omega): tốc độ góc $(\text{rad/s})$
- $t$: thời gian (giây)



[[Fuzzy logic]]

