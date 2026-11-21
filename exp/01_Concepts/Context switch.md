#os
- CPU chuyển từ thread A -> thread B, và đảm bảo khi **quay lại** A thì nó **chạy** tiếp như **chưa từng bị dừng**.
Ở đây nó sẽ làm 2 việc:
1. Lưu trạng thái (context) A.
2. Khôi phục trạng thái B để chạy tiếp.
Nó sẽ làm 2 việc trên **nhanh** đến nỗi, thread A như chưa từng bị dừng.

Những gì nó có thể lưu context A là:
- Program Counter (PC) → đang chạy đến dòng nào
- Registers (RAX, RBX, …)
- Flags (condition flags)
- (Có thể thêm) FPU / SIMD registers

### Cơ chế
Mỗi thread có một **giá trị** stack pointer riêng.

### Trường hợp context switch
- Hết time slice
- Thread phải chờ I/O
- Có process/thread ưu tiên cao hơn xuất hiện
- Process tự nguyện nhường
- Interrupt (như Ctrl + C)