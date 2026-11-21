---
aliases:
  - OoO
---
đây là kỹ thuật cho phép CPU không thực thi lệnh theo đúng thứ tự chương trình mà sắp xếp để hoàn thành công việc nhanh nhất.
Ví dụ:
- LOAD R1 từ RAM
- ADD R2 <- R3 + R4
Nếu chờ R1 load xong, rất lâu.
Thay vào đó nếu chạy lệnh thứ 2 trước thì sẽ tận dụng được thời gian hơn.

Nói cách khác là, việc phân tích phụ thuộc dữ liệu rất quan trọng với CPU.