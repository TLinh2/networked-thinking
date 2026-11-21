#os
Một chương trình bình thường **không được phép**:

- đọc/ghi file trực tiếp từ disk
- tạo process
- truy cập network card
- cấp phát memory vật lý
- điều khiển thiết bị

Vì tất cả những thứ đó:

> chỉ kernel (chạy ở kernel mode) mới được làm

Nên user program phải “nhờ” kernel.
Đó chính là system call.
 
 **Ví dụ đơn giản**

```
int fd = open("data.txt", O_RDONLY);
```
`open()` không tự mở file.

Thực tế:
1. chương trình gọi hàm trong libc
2. libc thực hiện **system call**
3. CPU chuyển sang kernel mode (qua trap instruction)
4. kernel mở file
5. trả về kết quả
#### Flow
User code
   ↓
libc wrapper (open, read, write…)
   ↓
trap instruction (syscall)
   ↓
CPU chuyển sang kernel mode
   ↓
kernel syscall handler
   ↓
kernel thực thi
   ↓
trả kết quả
   ↓
quay về user mode