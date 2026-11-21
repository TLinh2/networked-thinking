---
aliases:
  - Time quantumn
---
#os
- Time slicing is a technique that enables CPU to execute alternatively multiple process/thread.
![[time-slicing.png]]

- or it can refer to a square above, called a **time slice**, is defined as the length of time CPU do a job before switching to another.
```
Time slice = 10 ms 
Process A chạy: 0 ms ---------------- 10 ms 
chạy A 
Sau 10 ms: 
→ timer interrupt 
→ OS lấy CPU khỏi A 
→ chọn process khác
```
