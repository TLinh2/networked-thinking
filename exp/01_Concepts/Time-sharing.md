#os
Một system được gọi là time-sharing khi nó có thể interactive.
Hệ quả là:
- Nhiều user có thể cùng dùng máy.
- Mỗi người cảm thấy mình đang dùng riêng.

Tạo ra những:
- Web server
- Database query
## Ý tưởng
CPU chia thành các time slice.
Chạy user A -> switch -> user B -> switch -> user C.
Switch nhanh đến mức, người dùng cảm thấy real-time.

Nói cách khác là, time-sharing cho phép **nhiều user + nhiều chương trình tương tác cùng lúc**.