---
cssclasses:
  - machine-learning
---

**Semi-supervised learning**(*pseudo-labeling*) is that when we train on a dataset that has a small amount of data is labeled, others are not. So the model try to leverage both of them.
For example:
	We have a dataset containing 1000 images:
		100 is labeled.
		900 is unlabeled.
	The model will be trained on 100 images first. After that, it is used to guess 900 images.
	Then, with new labeled 1000 images, it can be trained again.


**Tag**: #types-of-ML