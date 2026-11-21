### Definition:  
gọi là lượng tử hóa, thực chất là đưa số float32 về dạng int8 để inference nhanh hơn trên các thiết bị edge như pi.
  
### Intuition:  
Giả sử x là dữ liệu bất kỳ ở dạng số thực (các mạng neural đều học dựa trên số thực).

Ta có công thức:
$x_{int8}=round(\frac{x_{float}}{scale}) + \text{zero\_point}$ 

  và chuyển ngược lại:
  $x_{float32}=scale.(x_{int8} - \text{zero\_point})$ 

Lưu ý là **không** phải làm tròn như **round()**, mà là **nén** các giá trị float thành **256** giá trị của **int8**.

### Why important:  
Sau khi quantization thì tốc độ có thể tăng gấp 3-4 lần, trong khi RAM cũng giảm 4 lần. Trong khi chỉ đánh đổi một chút về độ chính xác (hay ít ra là có thể chấp nhận được).

  ---
Connections:  
[[]]