---
cssclasses:
  - machine-learning
---

Data snooping bias is the case when you leak the test data or future data. And make the model too optimistic. Thus, it performs poorly on real-world data.

It happens when:
- You use preprocessing for all data including test set and train set. Such as: normalization,...
- You tune parameters of your models based on test set, making it only fit (overfitting) into this dataset.
- You leak the future data, or the test data to train.



NOTE: You should split clearly train / dev(validate) / test set.
