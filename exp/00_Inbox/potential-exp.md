1. Tự viết một kernel module
	- Build lại kernel Raspberry Pi mà không sửa gì.
	- Thêm một dòng `printk`.
	- Thêm một system call đơn giản.
	- Viết một kernel module.
	- Sửa scheduler hoặc memory allocator ở mức nhỏ.
	- Chạy kernel trong QEMU để tránh làm hỏng máy thật.
2. [x] (Đã xong: 4/6/2026) Cảm biến nhiệt độ, độ ẩm bằng dht11 và hiển thị trên màn hình led.
3.  Tôi có 3 pi với 12GB RAM tổng, làm sao để chạy một model AI cần đến 10-11 GB RAM, làm sao để một hệ thống phân tán có thể thực hiện điều này?