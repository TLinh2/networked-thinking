---
aliases:
  - LSTM
---
Có 3 cổng chính:
1. **Forget gate** → quyết định **giữ bao nhiêu từ quá khứ**
2. **Input gate** → quyết định **ghi bao nhiêu thông tin mới**
3. **Output gate** →quyết định **phần nào của memory được xuất ra**

Nhưng, LSTM có nhược điểm:
- nhiều tham số -> chậm
vì thế có một phiên bản cải tiến, giúp mô hình được **simplified**, trong khi vẫn giữ sự hiệu quả [[GRU]]