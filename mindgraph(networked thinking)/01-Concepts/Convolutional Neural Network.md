---
aliases:
  - CNN
cssclasses:
  - machine-learning
---

A way to renovate Neural Network.
Neural Network has disadvantages, too many [[Free parameters]] are put into it. Make it not optimized. So here is it, CNN.

CNNs are a kind of **feed-forward** neural network (**contrast** with recurrent neural network).


### CNNs Evolution
The first successful version of it, [[LeNet]]-5(1998), inspired by Fukushima's [[Neocognitron]](1979).

2012 - [[AlexNet]] began CNNs era, when it won the ImageNet challenge. After that, most of researchers drew attention to CNN.
2014 - [[Region based CNN|R-CNN]], 

1. Convolution
2. Activaton
3. Pooling
4. Repeat step 1 several times.
5. Dense (flatten)
We have a vector embedding.


> What about using CNN to extract features?

In this case, things will get a bit different.
We no longer use activation function and flatten.
Its result is [[Convolutional Feature map]].
But, remember, it requires **fixed length of input**.


### Related
[[Neural Network]],
[[Machine Learning]],


**Tag**: #deep-learning 


