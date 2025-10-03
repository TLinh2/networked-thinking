---
cssclasses:
  - machine-learning
---

When we evaluate a model for a task containing million of images and 1000 classes like **ImageNet dataset** we must have some ways for it. One of that is **top-1 error**.

Suppose we have an image like this,
![[cat.png]]
We can see the true label here is cat.
If the model predicts percentage for each class
1. Cat - 90%
2. Dog - 30%
3. Mouse - 15%
4. ...

But, If the model predicts percentage for each class
1. Dog - 60%
2. Cat - 20%
3. Mouse - 10%
4. ...
The model fails the test.

Only when the model predict **top-1 label** is exactly **true** label, does it **pass**.