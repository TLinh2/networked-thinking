---
cssclasses:
  - machine-learning
---

When we evaluate a model for a task containing million of images and 1000 classes like **ImageNet dataset**, we must have some ways for it. 
There are two types,
- Top-1 error.
- **Top-5 error**.

Suppose we have an image like this,
![[cat.png]]
We can see the true label here is cat.
If the model predicts percentage for each class
1. Cat - 90%
2. Dog - 30%
3. Mouse - 15%
4. ...
Well it **passes**.
But, If the model predicts percentage for each class
1. Dog - 60%
2. Cat - 20%
3. Mouse - 10%
4. ...
The model still **passes** the test.

As long as the label that the model predict in **top-5 label**, it **passes**.