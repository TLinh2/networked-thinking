#os
Đây là hiện tượng xảy ra khi nhiều thread cố truy cập / ghi vào cùng một vùng cache, dẫn đến việc phải giành quyền.

### Hậu quả
-> Giảm hiệu năng

### Trực giác
Cache - một bảng trắng gần CPU.
Thread A, B đều muốn ghi.
-> A, B phải chờ nhau.

