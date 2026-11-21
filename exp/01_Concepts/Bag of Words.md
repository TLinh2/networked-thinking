---
aliases:
  - BoW
---

là mô hình rất đơn giản trong NLP.

**Ý tưởng**:
Biến văn bản thành vector số chỉ dựa vào số lần xuất hiện của từ.

**Ví dụ**:
"Tôi thích AI và tôi thích học"
-> \["tôi", "thích", "ai", "và", "học"]
-> \[2, 2, 1, 1, 1]

**Pros and cons**:
- Pros: nhanh, dễ sử dụng
- Cons:
	+ Không phân biệt được: "tôi thích bạn" với "bạn thích tôi"
	+ Không cần quan tâm đến ngữ pháp, cấu trúc câu nên không hiểu ngữ cảnh.

Cải tiến của nó là: [[TF-IDF]]