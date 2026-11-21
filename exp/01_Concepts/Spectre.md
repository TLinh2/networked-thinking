Một trong những vấn đề bảo mật lớn nhất từng được phát hiện trong CPU hiện đại qua kỹ thuật [[Out-of-order Execution|OoO]].
### Ý tưởng:

1. Attacker tạo một đoạn code “có vẻ hợp lệ”
2. Lừa CPU dự đoán nhánh sai
3. Trong lúc speculative:
    - CPU truy cập dữ liệu **KHÔNG được phép**
4. Dữ liệu đó được “encode” vào cache
5. Attacker đo thời gian → suy ra dữ liệu

Mặc dù chưa hiểu lắm.