# PHASE 0

# 05/06 → 08/06

(đã xong)

---
# PHASE 1
**Date**: 09/06 → 22/06
(Week 1-2)
## Foundation Runtime
**Goal**: Có cluster inference chạy được.
- [x]  3 Raspberry Pi giao tiếp được với nhau
- [x]  Chạy được MobileNet trên từng node
- [x]  Có worker inference trên từng node
- [x]  Gửi request giữa các node thành công
- [x]  Thu thập được CPU, Temperature, Latency
- [x]  Lưu được metric về file log
- [x]  Có distributed inference prototype đầu tiên
### Công việc
#### 1. Setup Cluster Infrastructure  
##### Raspberry Pi Setup  
- [x] Cài Raspberry Pi OS  
- [x] Update hệ thống  
- [x] Đặt hostname cho từng node  
	- sinuhe
	- alice
	- bob
##### SSH  
- [x] Bật SSH  
- [x] SSH từ laptop tới từng node  
- [x] SSH giữa các node  
##### Network  
- [x] Cấu hình IP tĩnh  
- [x] Ping giữa các node  
- [x] Kiểm tra độ ổn định kết nối  
#### 2. AI Runtime Setup  
##### Python Environment  
- [x] Tạo virtual environment  
- [x] Cài dependencies  
##### Inference Runtime  
- [x] Cài ONNX Runtime
- [x] Download MobileNet  
##### Validation  
- [x] Chạy inference thành công trên Pi sinuhe
- [x] Chạy inference thành công trên Pi alice
- [x] Chạy inference thành công trên Pi bob;;;;;;;;;;;;;;;
#### 3. Inference Worker  
##### Worker Service  
- [x] Tạo inference worker  
- [x] Load model khi khởi động  
- [x] Nhận request inference  
- [x] Trả prediction  
##### Validation  
- [x] Test inference local  
- [x] Kiểm tra prediction hợp lệ  
#### 4. Communication Layer  
##### HTTP API  
- [x] Thiết kế endpoint `/infer`  
- [x] Gửi request giữa các node  
- [x] Nhận kết quả từ worker  
##### Distributed Inference  
- [x] Master gửi request tới Worker 1  
- [x] Master gửi request tới Worker 2  
- [x] Master gửi request tới Worker 3  
##### Validation  
- [ ] Distributed inference hoạt động ổn định  
#### 5. Monitoring V1  
##### CPU  
- [x] Thu thập CPU utilization  
##### Temperature  
- [x] Thu thập nhiệt độ Raspberry Pi  
##### Latency  
- [x] Đo inference latency  
#### 6. Logging System  
##### Log Format  
- [x] Timestamp  
- [x] Node ID  
- [x] CPU  
- [x] Temperature  
- [x] Latency   
- [x] Success
- [x] Staus code
##### Storage  
- [x] Lưu CSV  
- [x] Kiểm tra dữ liệu đầy đủ  
#### 7. Baseline Experiment  
##### Experiment  
- [x] Chạy 100 requests  
- [x] Thu thập metric  
##### Quan sát  
- [x] Latency trung bình  
- [x] CPU utilization  
- [x] Temperature  
##### Ghi chú  
- [x] Ghi nhận hiện tượng bất thường  
- [x] Ghi nhận latency spike (nếu có)  
## Deliverable  
### System  
- [x] 3 Raspberry Pi cluster hoạt động  
- [x] MobileNet inference trên mọi node  
- [x] Communication layer hoạt động  
- [x] Monitoring V1 hoàn chỉnh  
### Dataset  
- [x] CPU logs  
- [x] Temperature logs  
- [x] Latency logs  
### Baseline  
- [x] Latency baseline  
- [x] CPU baseline  
- [x] Temperature baseline  
- [ ] Báo cáo quan sát ban đầu

---
# PHASE 2

**Date**: 23/06 → 06/07  
(Week 3-4)
## Runtime Architecture & Scheduler Design
**Goal**: Thiết kế Adaptive Runtime V1 với Static Scheduler và Reactive Scheduler.
- [ ]  Xây dựng Runtime Architecture hoàn chỉnh
- [ ]  Tích hợp Monitoring vào Runtime
- [ ]  Xây dựng Static Scheduler
- [ ]  Xây dựng Reactive Scheduler
- [ ]  Runtime ghi lại decision log
- [ ]  So sánh hành vi Static vs Reactive
### Công việc
#### 1. Runtime Architecture
#### Runtime Components
- [ ]  Runtime Manager
- [ ]  Monitoring Module
- [ ]  Scheduler Module
- [ ]  Worker Interface
- [ ]  Logging Module
##### Sơ đồ thành phần, kiến trúc tổng
```
Runtime Manager  
|  
+-- Monitoring Module  
|  
+-- Scheduler Module  
|  
+-- Worker Interface  
|  
+-- Logging Module
```
##### Sơ đồ flow
```
Request #157 đến Runtime  
↓  
Monitoring lấy Cluster State  
↓  
SchedulerInput được tạo  
↓  
Scheduler quyết định  
↓ 
SchedulerOutput được tạo  
↓  
Worker Interface forward request  
↓  
Worker inference  
↓  
Response trả về  
↓  
Log decision
```
##### Format logging decision
```
timestamp  
request_id  
selected_node  
cpu  
temperature  
latency  
scheduler_version  
decision
```
##### Cấu trúc thư mục ban đầu
```
runtime/
│
├── runtime_manager.py
│
├── monitoring/
│   └── monitor.py
│
├── scheduler/
│   ├── scheduler_base.py
│   ├── scheduler_v0.py
│   └── scheduler_v1.py
│
├── worker/
│   └── worker_interface.py
│
├── logging/
│   └── decision_logger.py
│
├── state/
│   ├── node_state.py
│   ├── cluster_state.py
│   └── scheduler_types.py
│
└── logs/
    └── decision_log.csv
```
#### Runtime Flow
- [ ]  Thu thập trạng thái node
- [ ]  Tổng hợp metric
- [ ]  Đưa vào Scheduler
- [ ]  Scheduler ra quyết định
- [ ]  Gửi request tới node phù hợp
#### Runtime state
- [ ]  Define Node State
	Thiết kế Node sate như sau
		```
		node_id
		cpu_percent
		ram_percent
		temperature
		latency_ms
		is_available
		last_update```
- [ ]  Define Cluster State
- [ ]  Define Scheduler Input
- [ ]  Define Scheduler Output
#### Validation
- [ ]  Runtime hoạt động end-to-end
- [ ]  Monitoring → Scheduler → Worker thông suốt
#### 2. Scheduler V0 - Static Round Robin
#### Scheduling Policy
- [ ]  Thiết kế Round Robin
- [ ]  Luân phiên request giữa các node
- [ ]  Không sử dụng metric
#### Implementation
- [ ]  Runtime gọi Round Robin Scheduler
- [ ]  Trả về node được chọn
- [ ]  Forward request
#### Validation
- [ ]  Request phân phối đều
- [ ]  Không lỗi routing
- [ ]  Throughput ổn định
#### 3. Scheduler V1 - Reactive Threshold
#### Metric Collection
- [ ]  CPU
- [ ]  Temperature
- [ ]  Latency
#### Threshold Definition
- [ ]  CPU Threshold
- [ ]  Temperature Threshold
- [ ]  Latency Threshold
Ví dụ:
- CPU > 80%
- Temp > 75°C
- Latency > X ms
#### Scheduling Logic
- [ ]  Kiểm tra trạng thái node
- [ ]  Loại bỏ node quá tải
- [ ]  Chọn node còn khả dụng
- [ ]  Fallback khi tất cả node quá tải
#### Validation
- [ ]  Node nóng bị giảm workload
- [ ]  Node quá tải không tiếp tục nhận request
- [ ]  Hệ thống vẫn hoạt động ổn định
#### 4. Runtime Logging V2
#### Decision Log Format
- [ ]  Timestamp
- [ ]  Request ID
- [ ]  Selected Node
- [ ]  CPU
- [ ]  Temperature
- [ ]  Latency
- [ ]  Scheduler Version
- [ ]  Decision
#### Storage
- [ ]  CSV Logging
- [ ]  Kiểm tra dữ liệu đầy đủ
- [ ]  Kiểm tra timestamp hợp lệ
#### 5. Scheduler Experiment
#### Static Scheduler
- [ ]  Chạy workload cố định
- [ ]  Thu thập metric
#### Reactive Scheduler
- [ ]  Chạy workload tương tự
- [ ]  Thu thập metric
#### Scenarios
- [ ]  Normal Load
- [ ]  High Load
- [ ]  Thermal Stress
#### Quan sát
- [ ]  CPU Distribution
- [ ]  Temperature Distribution
- [ ]  Latency Distribution
- [ ]  Scheduler Decisions
#### Ghi chú
- [ ]  Ghi nhận overload
- [ ]  Ghi nhận thermal throttling
- [ ]  Ghi nhận latency spike
- [ ]  Ghi nhận decision bất thường
### Deliverable
#### Runtime
- [ ]  Unified Runtime Architecture
- [ ]  Runtime Manager hoạt động
- [ ]  Monitoring tích hợp Runtime
- [ ]  Scheduler Interface hoàn chỉnh
#### Scheduler
- [ ]  Static Round Robin Scheduler
- [ ]  Reactive Threshold Scheduler
#### Logs
- [ ]  Runtime Logs
- [ ]  Scheduler Decision Logs
#### Experiments
- [ ]  Static Scheduler Results
- [ ]  Reactive Scheduler Results
#### Analysis
- [ ]  So sánh Static vs Reactive
- [ ]  Phân tích hành vi Runtime
- [ ]  Insight đầu tiên về Adaptive Scheduling
---
# PHASE 3
**Date**: 07/07 → 20/07
(Week 5-6)
## Predictive Runtime V1
**Goal**: Hệ thống biết dự đoán tương lai gần.
### Công việc
Predictor sẽ dự đoán:
1. **Temperature**
2. **Latency**
Predictor sẽ trả lời câu hỏi trong **t** thời gian thì (**Temperature**, **Latency**) tăng thế nào, liệu có thể overload không?

Ví dụ:
- 30s tới
- 60s tới
###### Kỹ thuật
**Không** dùng ML..
Sử dụng:
- Moving Average
- EWMA
- Linear Trend
- Sliding Window Forecast

##  Predictive Runtime V2
**Goal**: hệ thống ra quyết định dựa trên thông tin dự đoán.

```
Predicted Temp > Threshold
```
hoặc
```
Predicted Latency > Threshold
```

thì chuyển workload trước khi overload.
### Deliverable

```
Predictive Scheduler V2
```

---
# PHASE 4
**Date**: 21/07 → 03/08
(Week 7-8)
## Runtime Characterization
**Goal**: So sánh
- Static
- Reactive
- Predictive
trong những trường hợp sau,
#### 1. Workload Ramp
#### 2. Burst Load
#### 3. Long Running
Thu thập
- Thermal behavior
- Latency spike
- Queue growth
### Deliverable

```
Dataset của static, reactive và predictive.
```

---
# PHASE 5
**Date**: 04/08 → 17/08
(Week 9-10)
## Tradeoff Study
**Goal**: Nghiên cứu Tradeoff giữa:
1. Throughput vs Thermal Stability
2. Throughput vs Latency
3. Aggressive Scheduling vs Stable Scheduling
### Deliverable
```
Insight cho hệ thống.
```
---
# PHASE 6
**Goal**: 18/08 → 24/08
(Week 11)
(Chỉ làm nếu còn thời gian.)
## Adaptive Runtime V3

### Multi-Metric Scheduler

Ví dụ:

```
CPU + Temperature+ Latency
```
### Adaptive Threshold
Ví dụ:

```
Threshold tự điều chỉnh
```
### ML Predictor
Ví dụ:
- Linear Regression
- Tiny ML Predictor
### Deliverable
```
Adaptive Runtime V3
```

---

# PHASE 7
**Date**: 25/08 → 31/08
(Week 12)
## Thesis & Results
**Goal**: 
1. Tổng hợp biểu đồ,
	- Latency
	- Throughput
	- CPU
	- Temperature
2. So sánh
	- Static
	- Reactive
	- Predictive
3. Hoàn thiện báo cáo.
### Deliverable
```
Báo cáo hoàn chỉnh.
```