là kỹ thuật feed data cho quá trình trainning model AI.

## Các loại Batching
### Full Batch
Cho toàn bộ data set vào cùng lúc
- Chậm
- Nhưng ít noise

### Mini-batch
Chia data thành những batch nhỏ (16, 32, 64).
Là **default** của các mô hình deep learning hiện tại.

- nhanh hơn full batch
- ổn định hơn [[Stochastic Gradient Descent|SGD]]
