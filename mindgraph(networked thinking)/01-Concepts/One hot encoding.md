---
cssclasses:
  - machine-learning
---

One-hot encoding is a method to deal with data. It encodes **categorical** data into **numerical representations**.  
For example, suppose we have a feature called _Location_:
- Hue
- Hanoi
- Ho Chi Minh

So we have 3 *categories*, but a computer **cannot** directly learn them as text. We need to transform them into numbers:
- Hue → 0
- Hanoi → 1
- Ho Chi Minh → 2
    
Now, we are not done yet. We must transform the data into binary vectors:
- Hue → [1, 0, 0]
- Hanoi → [0, 1, 0]
- Ho Chi Minh → [0, 0, 1]
If you have _n_ categories, one-hot encoding will create a vector of length _n_.

Notes, there are 2 types of categorical data, 
[[Nominal data]],
[[Ordinal data]]
