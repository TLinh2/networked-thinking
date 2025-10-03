---
cssclasses:
  - machine-learning
---


Shift variance is when the input shifts and the output changes, even though it is still the same sample. It is a characteristic of a model that is **sensitive to spatial changes** (able to detect whether the input has shifted).

**For example,**  
We have an image of _8_, and the model predicts with confidence **0.95** that it is an _8_.  
But if we move the _8_ a few pixels to the right, the model becomes sensitive to this change, and now predicts with confidence only **0.20** that it is an _8_.


### Related
[[Translation invariance]],


**Tag**:

