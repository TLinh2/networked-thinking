---
aliases:
  - SMT
---
đây là kỹ thuật giúp một CPU cores vật lý có thể chạy nhiều threads (Software threads) **cùng lúc**.

##### Trực giác
Một CPU core không phải lúc nào cũng bận 100%. Có nhiều lúc nó:

- chờ dữ liệu từ RAM
- bị stall do pipeline
- không tận dụng hết các execution units

Lúc đó kỹ thuật SMT có thể giúp một core chạy nhiều thread cùng lúc.

Ví dụ:
Core X -> chạy thread A và B.