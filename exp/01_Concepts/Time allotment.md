Time **allotment** for each job is the length of time before being downgrade to lower priority.
For example with [[Multi-level feedback queue]]:
Ví dụ MLFQ có:

```
Queue 0:
Priority cao
Time slice = 10 ms
Time allotment = 50 ms

Queue 1:
Priority thấp hơn
Time slice = 20 ms
Time allotment = 100 ms

Queue 2:
Priority thấp nhất
Time slice = 40 ms
```
And a process begins at queue 0.

```
Round 1: A chạy 10ms 
→ hết time slice 
→ chưa xong
→ switch sang B
→ A quay lại Queue 0 
Round 2: A chạy 10ms 
Round 3: A chạy 10ms 
Round 4: A chạy 10ms 
Round 5: A chạy 10ms
```


