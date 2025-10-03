---
cssclasses:
  - machine-learning
---

Dataset is information you put into an algorithm to train, test and evaluate its performance. In other way, it's a book that a machine has to learn.

But there are many problems with datasets. If the book is too short, lack of information, that child(machine learning model) will be **underfitting**. But if it's too much, the model will be **underfitting**. Besides, what if the real world is so much different than the book it has learnt? It called [[Distribution mismatch]].


The train-dev set must have the **same distribution** as the train set.

>What is it used for?

If the model performs badly on train set,
-> **Underfitting** (high bias).
If the model performs well on train set, but performs poorly on the train-dev set.
-> **Overfitting** (high variance).
If the model performs well on both train set and train-dev set, but performs poorly on dev set.
-> **Distribution mismatch**. 

>How to shuffle the dataset?

[[Data leakage (data snooping bias)]]