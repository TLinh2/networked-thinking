---
aliases:
  - Thread
---
#os là đơn vị nhỏ hơn của tiến trình [[Process]].
**không phải** danh sách việc cần làm, đúng hơn là **trạng thái đang** được thực thi.

`Thread = {`  
	`PC (Program Counter)`  
	`SP (Stack Pointer)`  
	`Registers`  
	`Stack (trong RAM)`  
	`Metadata (priority, state, id, ...)`  
`}`
##### Trực giác
`Process A`  
`├── Thread 1`  
`├── Thread 2`  
`Process B`  
`├── Thread 1`

**Process = container (không gian + tài nguyên)**
**Thread = thứ thực sự chạy bên trong container đó**

Điều thú vị là, trên OS, bạn có thể tạo cả 100 threads, 1000 threads.
Và mỗi thread có thể được chạy trên CPU core khác nhau để [[Core balancing]].


