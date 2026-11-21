### Definition
- là một kỹ thuật chống overfitting trong quá trình trainning data.
- phạt model nếu quá phức tạp

### Why important
Model quá mạnh -> học cả noise

### Các loại Regularization
##### L2 (Ridge)
$$
L = L_{\text{data}} + \lambda \sum_{i} w_i^2
$$
**Trực giác**: giữ tất cả nhưng làm mọi thứ nhỏ lại
Mọi weight đều bị kéo về 0, nhưng **không** bằng 0 hẳn.
**Constraint** (hình tròn)

$$
\sum_{i} w_i^2 \le c
$$

👉 Không gian nghiệm là **hình cầu / tròn**
##### L1 (Lasso)
$$
L = L_{\text{data}} + \lambda \sum_{i} |w_i|
$$
**Trực giác**: bỏ luôn feature không quan trọng
Nhiều weight bị **kéo hẳn** về 0.
**Constraint** (hình kim cương)

$$
\sum_{i} |w_i| \le c
$$

👉 Không gian nghiệm có **góc nhọn (corners)**

##### Dropout
**Trực giác**: mỗi lần train -> tắt random neuron
$$
h_i = h_i \cdot m_i,\quad m_i \sim \text{Bernoulli}(p)
$$
- $h$: vector activation (đầu ra của layer)
- $\text{mask}$: vector nhị phân (0/1) được sinh ngẫu nhiên


