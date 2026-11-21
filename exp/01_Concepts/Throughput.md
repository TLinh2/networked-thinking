#os
Giả sử ta có: 
Average Latency : chẳng hạn **42 ms**.
Nó có nghĩa là thời gian model inference cho số batch là 42 **ms**.
Nếu batch = 1, thời gian cho mỗi batch = $\frac{1}{42}$
Nếu batch = 8, thời gian cho mỗi batch = $\frac{8}{42}$

Nhân con số trên với 1000, ta có throughput trên s.

Ví dụ:
$\frac{1}{42}.1000$

