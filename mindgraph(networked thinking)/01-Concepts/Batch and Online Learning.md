---
cssclasses:
  - machine-learning
---

Just think about it, how can machine learning models can be trained and be put into production. 
- First it can be trained one time and forever. We will use that and no need to update. This process can be done **offline**. And unfortunately, when **more and more new data** come in, that model will be **outdated** and **no longer predict accurately**. This is called *data drift* or *model rot*.
	How can we fix this? 
It has a **solution**, though. We can **train it again** with all the data(new and old) periodically. But this also has **weakness**. With the case of predicting *gold price, stock price*,... Models can be **outdated** very fast. If you have to train the model from **scratch** everyday, with the cost of training AI models (computer resources like CPU, RAM, GPU, ...) and it also takes a long time as well, you will end up spending **a lot of money**. And that is ***Batch learning***.
- Second, we can train the model by feeding it data sequentially. We divide (**new data**) into smaller parts, called **mini-batch**. And this is ***Online learning***. It has a big advantage is that when the dataset is huge, and it cannot fit in one machine's memory, so it will be fed one by one part. This is called **out-of-core** learning.

**Tag**: #types-of-ML