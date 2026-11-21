### Definition:  
Single instruction, multiple data.
Đây là kỹ thuật giúp CPU thực hiện nhiều phép toán đồng thời, thay vì tuần tự.
### Intuition:  
Ví dụ có dữ liệu:
A0 + B0  
A1 + B1  
A2 + B2  
A3 + B3
CPU bình thường tính từng phép tính một.
Nhưng với SIMD, 
`[A0 A1 A2 A3] + [B0 B1 B2 B3]`
→ kết quả
`[C0 C1 C2 C3]`
### Why important:  

  ---
Connections:  
[[]]