**Goal**: Implement a simple logistic regression
**Date**: 27/5/2026 -29/5/2026

---
### Journey
Prepare dataset,
- Loss function: Binary Cross Entropy
- Data: simple data
Visualization of simple data will look like this,
![[simple-data-lr.png]]

### Results
#### Simple data
1 epochs, loss: 1.43
![[result(1eps)-simple-data-lr.png]]
10 epochs, loss: ~0.89
![[result(10eps)-simple-data-lr.png]]
100 epochs, loss: ~0.6
![[result(100eps)-simple-data-lr.png]]
1000 epochs, loss: ~0.5 (wow, pretty cool!)
![[result(1000eps)-simple-data-lr.png]]
Oh wait, I **forgot** activation function sigmoid when inputing into geogebra!!!!
With activation function sigmoid, it looks like this,
![[100eps-lr-sigmoid.png]]
![[100eps-lr-sigmoid(2).png]]
**Comparison** with exact function: $x_1+2x_2-10$
logistic-regression: red
$x_1+2x_2-10$: purple
![[lr-result-exact-function(2).png]]
![[lr-result-exact-function.png]]


### Insights
1. So as we see, **without** activation function sigmoid, logistic regression **still** can generalize data.
	Thus, activation function **sigmoid** in this case is **just to compact** the result to (0,1).

2. **Without** sigmoid logistic regression model is just **linear**, which is a **flat** hyperplane in space.
	This is why we needs activation function, it can create non-linear, or we can say, **curved** hyperplane.
	It also explains why, deep neural network can approximate almost any function. We do **not** need **polynomial** features, because, after many activation function layers, it can create curved hyperplane.
	Without activation function, it just a **flat** hyperplane even if deep neural network has 1000 hidden layers.

3. When the number of epochs exceeds 100, the loss nearly reaches a plateau.

4. In programming, if we have a matrix X which has shape $(16512, 13)$, which means there are $16512$ records (**rows**), each has **13** features (**columns**), we need W which has shape $(13, 1)$, and code is below,
		`y = X_train @ W + b`
	To simplify, it will look like this,
	![[matrices-multiplication.png]]
	
	In general, $(m \times n)(n \times p) = (m \times p)$.
	
	In formula of Logistic Regression, 
	$$y = \sigma{(\mathbf{W}^T \mathbf{X} + b)}$$
	b is a scalar, **not** a matrix.

5. If we have y = data.iloc \[:, -1] (means that we take the last column), we need to reshape(-1,1). The results will transform:
	(**before** reshaping)
	![[iloc(1).png]]
	into
	(**after** reshaping)
	![[iloc(2).png]]
	

**Question**:
> How can we solve calculus problem $\frac{dL}{dW}$ for backpropagation? (In this experiment, chatGPT has already solved this for me.) 


> And is this calculus solution different from the others, which use different loss function?


---
**Resources**:
https://www.geogebra.org/calculator/v4c3zjem


---
**Related contents**:
[[Gradient Descent]],
[[Logistic Regression]],
[[Backpropagation]],
[[Transposed matrix]],
