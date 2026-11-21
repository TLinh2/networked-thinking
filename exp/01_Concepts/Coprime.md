### Definition:  
2 số được gọi là nguyên tố cùng nhau khi ước chung lớn nhất (GCD) của chúng bằng 1.
Ví dụ GCD(3, 256) = 1.
### Intuition:  
Giả sử GCD(8, 3) = 1.
Ta bắt đầu từ 0.
**0** + 3 = 3 mod 8 = **0**
**3** + 3 = 6 mod 8 = **3**
**6** + 3 = 9 mod 8 = **1**
**9** + 3 = 12 mod 8 = **4**
**12** + 3 = 15 mod 8 = **7**
**15** + 3 = 18 mod 8 = **2**
**18** + 3 = 21 mod 8 = **0**

-> Nó lặp lại tất cả các số (từ 0 -> 7) trước khi quay về 0.

### Why important:  
Nhờ đó, người ta có thể cộng một số bất kỳ với FFh(-1) và chắc chắn rằng nó sẽ luôn quay trở về 0. Khi đó Zero Flag = 0 và chương trình sẽ HALT.


  ---
Connections:  
[[]]