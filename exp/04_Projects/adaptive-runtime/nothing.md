1. **`runtime_manager.py`**  
    Đây là file nên làm đầu tiên, vì hiện tại nó đang lấy task từ `runtime_queue` rồi gọi Scheduler ngay. Ta sẽ đổi flow thành:
    
    ```
    runtime_queue
       ↓
    offload decision module
       ├─ LOCAL
       ├─ OFFLOAD → Scheduler
       └─ FALLBACK
    ```
    
2. **Tạo file mới cho Offload Decision Module**  
    Ví dụ:
    
    ```
    runtime/policy/offload_policy.py
    ```
    hoặc:
    ```
    runtime/decision/offload_decision.py
    ```
    
    Module này sẽ chứa logic:
    
    ```
    elapsed_wait
    + estimated_local_wait
    so với MAX_WAIT
    ```
    
    và safety policy HEALTHY/WARNING/CRITICAL.
    
3. **`scheduler_types.py`**  
    Có thể cần chỉnh `SchedulerInput` / `SchedulerOutput`, vì Scheduler không còn quyết định local/offload nữa mà chỉ chọn/rank destination.
4. **Các scheduler hiện tại**
    
    - `round_robin_scheduler.py`
    - `reactive_scheduler.py`
    
    Ta sẽ bỏ phần:
    
    ```
    should_offload = ...
    ```
    
    khỏi Scheduler. Scheduler chỉ còn:
    
    > trong danh sách candidate, chọn node nào.
    
5. **`monitoring.py` / state model**  
    Chưa chắc phải sửa ngay, nhưng estimator cần biết backlog và một đại lượng kiểu:
    
    ```
    estimated_service_time
    ```
    
    Nếu hiện Monitoring chưa có service-time estimate thì sau đó ta sẽ bổ sung.
    
6. **`worker/app.py`**  
    Có thể cần thêm metric để ước lượng tốc độ xử lý/service time thực tế, ví dụ rolling mean/EMA hoặc completed-task rate. Chưa sửa cho tới khi ta xác định estimator cụ thể.
7. **config / `.env`**  
    Cuối cùng thêm:
    
    ```
    MAX_WAIT_MS=4
    ```
    
    và load vào runtime. Bạn đã muốn đi từng file nên phần này chưa cần đụng bây giờ.
    

Tôi đề nghị thứ tự thực tế là:

```
runtime_manager.py
→ offload decision module mới
→ scheduler_types.py
→ RoundRobinScheduler
→ ReactiveScheduler
→ service-time estimator / Worker + Monitoring
→ .env/config
```