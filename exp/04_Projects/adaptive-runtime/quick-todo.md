1. worker này nếu gọi đến worker khác thì qua submit task
2. submit task cần trả về thêm prediction thay vì infer ở worker interface.
3. (có thể)log thêm queue size ở mỗi node vào hàng đợi
4. 2 node giao tiếp với nhau, offload bằng cách nào? submit_task hay infer? Nếu là submit_task thì sao? Trong worker interface có nên check nếu selected_node_id là local, thì gửi đến /infer, còn nếu offload thì gửi đến submit_task của node khác. khi submit_task thì node đích kiểm tra tài nguyên của mình (double check), và xác nhận -> gửi về message accepted (có nên reservation hay không?)




### Without waiting all tasks
**Scenario 12**

|                     | BASELINE                        | ROUND ROBIN                      |
| ------------------- | ------------------------------- | -------------------------------- |
| Total sent task     | 339965<br>335224<br>330508<br>  | 338035<br>337772<br>338174<br>   |
| Total executed task | 314475(92%)<br>306841<br>304230 | 228186 (67%)<br>226800<br>225084 |
| t_wait(p99)         | 96.31<br>85.37<br>88.67         | 160<br>155.83<br>161.37<br>      |
| t_infer(p99)        | 0.004<br>0.003<br>0.004         | 0.007<br>0.007<br>0.007          |
| cpu_percent         | 100.00<br>100.00<br>100.00      | 100.00<br>100.00<br>100.00       |
| ram_percent         | 33.20<br>30.20<br>36.60         | 71.56<br>71.03<br>71.13          |
| temperature         | 60.37<br>62.64<br>62.64         | 58.26<br>58.58<br>59.07          |

### Waiting all tasks
**Scenario 14**

|                     | BASELINE           | ROUND ROBIN        |
| ------------------- | ------------------ | ------------------ |
| Total sent task     | 79713<br>79622     | 81904<br>81779     |
| Total executed task | 79713<br>79622     | 81904<br>81779     |
| t_wait(p99)         | 2.72<br>3.032      | 24.25<br>22.32     |
| t_infer(p99)        | 0.002<br>0.002     | 0.006<br>0.006     |
| cpu_percent         | 90.56<br>89.78     | 92.76<br>92.16     |
| ram_percent         | 12.50<br>12.70     | 15.66<br>15.00     |
| temperature         | 60.53<br>60.04     | 59.72<br>60.69     |
| Total time          | 270.84s<br>272.25s | 310.36s<br>312.34s |

---
**Scenario 12**

|                     | BASELINE | ROUND ROBIN |
| ------------------- | -------- | ----------- |
| Total sent task     | 91736    | 93559       |
| Total executed task | 91736    | 93559       |
| t_wait(p99)         |          |             |
| t_infer(p99)        |          |             |
| cpu_percent         |          |             |
| ram_percent         |          |             |
| temperature         |          |             |
| Total time          |          | 354.56s     |

**Scenario 10**
Runtime(RR)