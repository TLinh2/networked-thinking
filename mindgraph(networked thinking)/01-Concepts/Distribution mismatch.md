---
cssclasses:
  - machine-learning
---

**Distribution mismatch** is that when the dataset the model has learned is so much **different** in the real world.
For example, a model classifies flowers,
	You train this model and its performance is very well, with the 4k dataset images.
	But when users use your service, they take photos by their phone and their photos are blurred, dark, ... Thus, its performance becomes very poor.
That is **distribution mismatch**.


> So what is **distribution**? And what is the **same distribution** actually?

Suppose your model is classifying dogs and cats.
**Distribution** here can be defined as the cameras, lighting, styles (dog wears hat or not?), backgrounds,... of a dataset.
So if you have two datasets such as : **train-dev set** and **train** set, I you say they have the same distribution, mean that it has the **same cameras, background**,... Like *dogs indoors* and *dogs indoor* but not *wolves in forest*. That's the point.