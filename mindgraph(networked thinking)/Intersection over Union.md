---
aliases:
  - IoU
cssclasses:
  - machine-learning
---
In **object detection**, we have a way to evaluate the training model. It cannot be TP, TN, FP, FN as **image classification**, because of bouding boxes.
![[IoU.png]]
For example, if we have a case like this. Then how can we decide this is **FP** or **FN**?
IoU - Intersection over Union comes to picture.

**Definition**
$$\mathrm{IoU} = \frac{|A \cap B|}{|A \cup B|}
$$
or
![[IoU-formula.png]]


And, we use it to calculate [[Precision]], [[Recall]], [[mAP50]], [[mAP50-95]].

---
#### Related
[[Intersection]],
[[Union]],


---
**Tag**: