---
cssclasses:
  - machine-learning
---

For example:
	We need to have an algorithm that it can classify animals. Of course, with labeled data, we can give it to a supervised learning model and we just care about how to optimize it to fit that data.
	But, there is a problem.
	Since in fact, we do not have much labeled data, even no labeled data at all. So what is the solution?
	We can create a **pretask** by creating a dataset like below, with input (**masked** data) and label (**unmasked**(origin) data). And we train the model to **recover** the images to their **origin**.
	![[self-supervised-learning.png]]
	Then, we use that pretrained model to train on **a small labeled dataset** of the original dataset (eg. 100 labeled dog or cat images) to classify them([[Transfer learning]]). Map features -> labels.
	Thus self-supervised learning is not final destination. 
	Until this, we will use semi-supervised learning.
	With the model that has been mapped, we can carry on predict labels for the rest of the dataset.
	With the fully labeled dataset, we will train the model on it again.

	
	

**Tag**: #types-of-ML