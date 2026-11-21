Mô hình có cơ chế Attention,

$$
\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right) V
$$
## Trực giác
Ví dụ trong bài toán dịch từ, **Attention** sẽ nhận input là toàn bộ câu. Và ở mỗi từ, nó sẽ **nhìn** tất cả các từ còn lại bằng cách dùng công thức trên để tính attention cho toàn bộ câu.

### Attention cost
$$
\mathcal{O}(n^2)
$$

Vì mỗi token tương tác với mọi token khác.

### Multi-head attention
là một cải tiến so với attention. Thay vì chỉ sử dụng một attention duy nhât thì nó sử dụng nhiều head attention khác nhau.
Mục đích là, để hiểu một câu theo nhiều góc độ khác nhau.
Nói cách khác, mỗi **head** như mỗi cặp **kính** nhìn thế giới.
**Ví dụ câu:**
"The animal didn't cross the street because it was tired"

**Head 1:**
- học quan hệ ngữ pháp  
    → “it” → “animal”

**Head 2:**
- học quan hệ vị trí  
    → chú ý từ gần

**Head 3:**
- học ngữ nghĩa  
    → “tired” ↔ “animal”
và **Compute cost** vẫn là $\mathcal{O}(n^2)$ nhưng nhiều matrix nhỏ thay vì 1 matrix lớn.
