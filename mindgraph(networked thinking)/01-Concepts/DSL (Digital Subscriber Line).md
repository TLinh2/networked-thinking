
>DSL là gì? Bao gồm những loại nào? Tại sao nói DSL tốt hơn đường truyền 56kbps?

Chính vì nhược điểm, một ông gọi điện thoại bàn, ông kia không dùng Internet được nên người ta mới cho ra đời công nghệ **DSL**.
DSL cũng sử dụng twisted pair copper wire nhưng vì nó nhanh hơn gấp **chục, thậm chí trăm** lần công nghệ 56kbps (đến Mbps) nên nó thuộc *broadband-internet*.
Xét ví dụ:
	Alice và Bob sống cùng nhà. Alice đang sử dụng điện thoại để gọi cho người yêu. Còn Bob thì đang dùng Internet để xem Trực tiếp game. Cả hai đang truyền tín hiệu về tổng đài. 
		-  Giọng nói của Alice là tín hiệu analog (~300 Hz - 3400Hz), người ta sẽ truyền thẳng tín hiệu analog này về. Nhớ kỹ là nó < 4kHz.
		-  Còn Bob, tín hiệu Internet là tín hiệu số, từ tín hiệu số này người ta lại chuyển thành tần số cao hơn 4kHz (>25kHz) để gửi về tổng đài.
		-  Tổng đài nhận được 2 sóng, một là giọng nói Alice, 2 là của Bob. Người ta sẽ dùng [[FFT (Fast Fourier Transform)]] để tách 2 sóng này rồi giải điều chế.
