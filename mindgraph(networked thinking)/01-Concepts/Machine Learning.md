---
cssclasses:
  - machine-learning
---


> But, how can machine learning models be trained and deploy in real project?


>What is a **model**, in machine learning context ?

First, we intialize random weights - it hasn't learned anything.
We give a set of instructions (algorithm) to a computer how to learn.
Then, the computer update weights (learning) based on data, loss function through that algorithm.
After that, we have a model - result of the algorithm. 



## 1. Vấn đề noise trong supervised learning

Trong **supervised learning**, mô hình phụ thuộc rất mạnh vào nhãn (label).
- Nếu label bị sai → model sẽ học sai quy luật.
- Càng nhiều noise → bias càng cao.
Ví dụ: ảnh **chó** bị gán nhãn **mèo** → mô hình có thể học rằng “có một số con chó = mèo”.
## 2. Semi-supervised learning (học bán giám sát)

Ý tưởng: **chỉ một phần nhỏ dữ liệu có nhãn, còn lại là dữ liệu chưa gán nhãn**.
- Model học đặc trưng chung (feature representation) từ dữ liệu không nhãn.
- Nhờ vậy, model **không phụ thuộc hoàn toàn vào nhãn** (tránh bị kéo lệch quá nhiều nếu nhãn có noise).
🔹 Ví dụ:
- Bạn có **10k ảnh**, nhưng chỉ 1k ảnh có nhãn (trong đó có 50 ảnh nhãn bị sai).
- Semi-supervised model dùng cả 9k ảnh không nhãn để học representation tốt (chung chung, ít bị ảnh hưởng bởi 50 ảnh sai nhãn).
- Kết quả: mô hình ổn định hơn, bớt bias hơn so với việc chỉ dựa vào 1k ảnh có nhãn.
## 3. Self-supervised learning (học tự giám sát)

Ý tưởng: **tạo ra nhãn từ dữ liệu chính nó** (không cần người gán nhãn).
- Ví dụ trong ảnh: Masked Autoencoder (MAE), SimCLR, BYOL.
- Ví dụ trong NLP: BERT (mask 15% từ và bắt model đoán lại).
Điểm mạnh:
- Mô hình học được **representation tốt, bền vững**, vì không dựa vào nhãn người gán (nơi dễ có noise).
- Sau đó, khi fine-tune với một ít dữ liệu có nhãn (dù hơi noisy), model vẫn **ít bị lệch** do representation gốc đã ổn định.
🔹 Ví dụ:
- Có 100k ảnh động vật **không nhãn** → pretrain bằng self-supervised (mask ảnh rồi đoán lại).
- Sau đó fine-tune với 2k ảnh chó/mèo (dù có 100 ảnh bị gán nhãn sai).
- Vì representation từ pretrain đã tốt → model không bị “đánh lừa” quá nhiều bởi 100 nhãn sai.
## 4. Tóm tắt sự khác biệt

|Phương pháp|Cách dùng dữ liệu|Lợi ích với noise|
|---|---|---|
|**Supervised**|Chỉ dùng dữ liệu có nhãn|Rất nhạy cảm với label noise|
|**Semi-supervised**|Dùng nhãn + dữ liệu không nhãn|Giảm phụ thuộc vào nhãn, noise ít ảnh hưởng|
|**Self-supervised**|Tạo nhãn từ dữ liệu chính nó (pretext task)|Representation ổn định, chống chịu với label noise khi fine-tune|

### Activation function
**Activation function** is a function that squash or scale value to a specific range,
	- [[Tanh]] (-1, 1)
	- ReLU (0, infinitive)
	- softmax, sigmoid (0, 1) ([[Sigmoid]], [[Softmax]])
And because of that, it is **non-linear**.

### Types of Machine Learning
[[Self-supervised learning]]
[[Supervised learning]].
[[Semi-supervised learning]]
[[Reinforcement Learning]]
[[Batch and Online Learning]]

### Subfields
[[Deep Learning]]
[[Traditional Machine Learning]]


### Related Concepts
[[Dataset]]
[[Libraries]]



**Tag**: #machine-learning  