#os
là một không gian tài nguyên (memory, file, ...)

Ví dụ
Chạy Chrome -> 1 process
Chạy VS Code -> 1 process khác.

`Process = {`  
	`Code (instructions)`  
	`Data (global, heap)`  
	`Memory space (virtual memory)`  
	`File descriptors`  
	`+ ít nhất 1 thread`  
`}`
### Tại sao có thể có nhiều thread cho một process?
Vì chúng cần chia sẻ nhiều thứ chung:
- Code (text segment)
- Heap
- Global variables

Nhưng vẫn có phần riêng cho mỗi thread:
- PC (đang chạy chỗ khác nhau)
- SP (stack riêng)
- Registers

### Trực giác
**Process = container (không gian + tài nguyên)**
**Thread = thứ thực sự chạy bên trong container đó**

Nhiều người(threads) chia sẻ một không gian làm việc chung(process), như mở VS Code, Chrome, ...
Nhưng tại một thời điểm, **cpu** chỉ cho phép **một** người hoạt động.
Nhưng việc tắt/bật **cực nhanh**, khiến cho chúng ta có cảm giác nhiều người đang hoạt động đồng thời.


### Process pipeline
1. Process creation
![[process-creation.png]]
- Load dữ liệu từ ram vào disk
- Initialize stack và heap

