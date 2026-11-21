Phiên bản nâng cấp của BoW.
Khác với Bow, nó đánh trọng số độ quan trọng của từ.

## Công thức
### TF (Term Frequency)

$\text{TF} = \frac{\text{số lần từ xuất hiện}}{\text{tổng số từ}}$

### IDF (Inverse Document Frequency)

$\text{IDF} = \log\left(\frac{\text{tổng số document}}{\text{số document chứa từ}}\right)$

## Ý nghĩa

- Từ xuất hiện nhiều trong **1 document** (TF) → quan trọng
- Nhưng xuất hiện nhiều trong **mọi document** (IDF) → không quan trọng