- Có thể realtime hay không nếu gặp phải vấn đề về mạng? Những công việc có thể forward cho node khác có thể là gì? Nếu trường hợp như A đầy, scheduler chọn node, forward những request tiếp theo sang node đó, thì việc này mô phỏng công việc thực tế thế nào, nói cách khác là trong thực tế thì nó có thể hiểu là gì?
- Có cần ưu tiên workload không?
- Tìm ra những quy tắc cục bộ đơn giản bằng AI, reinforcement learning?
-  Trong những công việc khác không phải ảnh, vậy thì chia workload sang cho các node khác thế nào? Có khả thi hay không? 
	-> Có, chúng ta có thể chia workload của node đó là dạng sóng (vibration sensor, audio), temperature, ... dữ liệu từ đủ các loại sensor sang cho node khác để inference AI. Khi đó thì trên node sẽ giảm được rất nhiều tải.

##### Những edge case cần quan tâm
1. A, C stressed -> chọn B để chia tải. B bị cả hai cùng load vào, xử lý thế nào? 
2. A thấy B (20%), định load lên B. B ngay trước khi bị A load lên thì có task của mình, dẫn đến 90% CPU. Đến lúc A load thì B đã đầy, xử lý dữ liệu thế nào?
3. A load dữ liệu lên B lúc B (20 độ C), kết quả là B (80 độ C) - kịch ngưỡng cho phép và không thể tiếp nhận computing được nữa, sẽ ra sao nếu request của chính B đến, nó có bỏ công việc đang làm của A không? Nếu có thì sao nếu không thì sao?
4. Node mất kết nối, node chết khi các node khác đã load dữ liệu lên.
5. Hand shake thế nào? Giả sử một node mất kết nối thì các node lân cận cố gửi tín hiệu đến trong bao lâu? Giãn cách thế nào?
	Có một cách tôi biết là: node kia sẽ thử gửi tín hiệu như router mạng, mỗi lần giãn cách nhau là (001 -> 010 -> 100 second), bằng cách này thì máy tính chỉ cần thực hiện phép dịch bit.
6. Scheduler overhead: khi scheduler quá phức tạp và trở thành gánh nặng compute.
7. Bao lâu thì cluster state được cập nhật một lần? Chẳng lẽ cập nhật mỗi khi request đến?
	Cách khắc phục?
8. Ứng dụng của bài toán này là gì? Phân loại ảnh? Segmentation? Bounding box?... Và làm thế nào để share workload?
	Cách khắc phục: Cân nhắc các lựa chọn khả dĩ sau:
		- Data dạng sound, nhẹ, có thể truyền tốt.
9. Thử một repo trên github người ta đã làm về đề tài này.
	Cách khắc phục: Đã tìm được một số nguồn như:
	- https://github.com/troshkovdanil/trusted-edge-ai-runtime
	- https://github.com/search?q=adaptive+edge+runtime&type=repositories
10. Đã chọn là fixed length update cluster, nhưng runtime manager trên từng máy thì làm sao để mỗi máy chỉ cập nhật một lần, đó có phải vấn đề không? Nếu làm theo cách khác, mỗi node không lấy metrics từ các node khác mà là chủ động gửi thông báo cho các node lân cận biết tài nguyên của mình còn bao nhiêu thì sao?
11. Thời gian timeout bao lâu khi node khác không phản hồi? Fault tolerance.
12. Vấn đề synchronization. Nếu A offload B, snapshot bị lỗi thời, nếu monitoring cập nhật định kỳ trên mỗi node.
Tôi đang nghĩ tới việc khi vẽ biểu đồ và muốn đối chiếu các biểu đồ trên 3 node, thì việc cần làm và phải synchronization, nếu không thì những biểu đồ sẽ không thể so sánh được, có đúng như vậy không, hay có cách để không cần synchronization mà vẫn so sánh được với cấu trúc file resource_log và decision_log như trên,
##### Kịch bản benchmark
# Tier 1
Scenario 1 — Balanced Cluster

```
A healthy
B healthy
C healthy
```

Scenario 2 — Single Node Overload

Ví dụ.

```
A: 5 window/s
B: 1 window/2s
C: 1 window/2s
```

A sẽ nóng.
Scheduler phải bắt đầu:

```
local
↓
offload
```

Quan sát
- khi nào bắt đầu offload
- bao nhiêu task được offload
- latency thay đổi
- nhiệt độ giảm bao nhiêu

Scenario 3 — Cluster Saturation
```
A 5 window/s
B: 5 window/s
C: 5 window/s
```
# Tier 2
**Scenario 4 — Workload Ramp**

```
1
↓
2
↓
3
↓
5
↓
8 window/s
```

Khi nào bắt đầu:
```
latency spike
thermal throttling
```

**Scenario 5 — Burst**
Ví dụ.
```
0

0

20

0

0
```

Task đến theo burst.
Scheduler phản ứng thế nào.



## Vấn đề trước mắt

## S1. Cluster State Consistency (State Staleness)
### Bao gồm

- (2)

> A thấy B CPU=20%, nhưng ngay sau đó B đã lên 90%.

- (7)

> Bao lâu cập nhật cluster state một lần?

Thực chất đây là **một vấn đề**.
### Tên trong literature
- State Staleness
- Stale Information
- Monitoring Freshness
- Distributed State Consistency

Đây là bài toán kinh điển.
Ví dụ:

```
A
|
reads B

20%

....

50 ms sau

B = 95%
```

Scheduler quyết định sai.


CPU_THRESHOLDS = {
    "warning_enter": 75,
    "warning_exit": 70,
    "critical_enter": 90,
    "critical_exit": 80,
}

RAM_THRESHOLDS = {
    "warning_enter": 75,
    "warning_exit": 70,
    "critical_enter": 90,
    "critical_exit": 85,
}

TEMP_THRESHOLDS = {
    "warning_enter": 65,
    "warning_exit": 60,
    "critical_enter": 75,
    "critical_exit": 70,
}

overall_state = (Healthy, warning, critical)



|                                  | HEALTHY | WARNING | CRITICAL |
| -------------------------------- | ------- | ------- | -------- |
| OFFLOADED tasks from other nodes | Yes     | No      | No       |
| LOCAL (generator)                | Yes     | Yes     | No       |


# CHƯƠNG 2. PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG

Chương này trả lời câu hỏi: **Hệ thống được thiết kế như thế nào và vì sao lại thiết kế như vậy?**

Không đi sâu vào code. Tập trung vào responsibility của từng thành phần, luồng dữ liệu và các policy.

## 2.1. Kiến trúc tổng thể hệ thống

### 2.1.1. Mô hình Raspberry Pi Cluster

Trình bày cluster gồm ba Raspberry Pi, mỗi node chạy Runtime, Worker, Monitoring, Scheduler và Task Generator. Nhấn mạnh kiến trúc phi tập trung, không có master trung tâm.

[CHÈN HÌNH: 3 Raspberry Pi ngang hàng, mỗi node có Runtime + Worker + Monitoring]

### 2.1.2. Kiến trúc Adaptive Runtime

Trình bày các module chính:

- RuntimeManager
- OffloadDecision
- Scheduler
- Monitoring
- WorkerInterface
- Worker
- Logger

Điểm cần làm rõ là ba responsibility đã được tách:

- resource safety;
- quyết định khi nào offload;
- lựa chọn node nào để offload.

### 2.1.3. Luồng xử lý Task

Mô tả toàn bộ flow từ task vào Runtime Queue đến local hoặc offload:

Runtime Queue  
→ RuntimeManager  
→ safety check  
→ xác định local/remote task  
→ OffloadDecision nếu là local-origin task  
→ LOCAL hoặc OFFLOAD  
→ Scheduler nếu cần destination  
→ WorkerInterface  
→ Worker local hoặc remote Runtime.

Đồng thời giải thích single-hop: task đã nhận từ node khác không được offload tiếp.

[CHÈN HÌNH: Flow tổng thể RuntimeManager]

---

## 2.2. Mô hình trạng thái tài nguyên

### 2.2.1. NodeState và ClusterState

Mô tả dữ liệu trạng thái của từng node và cách Runtime duy trì góc nhìn về host và neighbors.

Các thông tin quan trọng hiện nay gồm:

- CPU
- RAM
- Temperature
- queue_size
- unfinished_tasks
- avg_service_time
- overall_state
- accept_offload

### 2.2.2. Resource State và Hysteresis

Trình bày HEALTHY, WARNING, CRITICAL và các ngưỡng hysteresis.

Điểm rất quan trọng:

- CPU vẫn được theo dõi nhưng không thuộc `overall_state`.
- `overall_state` dựa trên RAM và Temperature vì đây là safety constraints.

### 2.2.3. Availability và Safety Policy

Đây nên là mục riêng, vì policy mới quan trọng hơn admission control cũ.

Trình bày:

|Source|HEALTHY|WARNING|CRITICAL|
|---|---|---|---|
|Local task|nhận|nhận|không xử lý bình thường|
|Remote offload|nhận|từ chối|từ chối|

WARNING làm node broadcast `accept_offload=False`; CRITICAL đưa task vào safety/fallback path.

---

## 2.3. Thiết kế Monitoring và State Dissemination

Đây là phần nên được nâng vai trò so với báo cáo cũ vì monitoring architecture đã thay đổi đáng kể.

### 2.3.1. Local Resource Monitoring

Trình bày cách mỗi node tự thu thập CPU, RAM, Temperature và trạng thái Worker.

### 2.3.2. Broadcast-based Monitoring

Trình bày thay đổi từ pull-based sang publish/broadcast:

- mỗi node là authority của state chính nó;
- periodic broadcast;
- listener nhận broadcast;
- neighbor update NodeState.

### 2.3.3. Sequence Number và Heartbeat

Giải thích:

- sequence dùng loại duplicate/stale packet;
- heartbeat timeout dùng phát hiện neighbor mất liên lạc;
- quá thời gian không nhận broadcast → `is_available=False`.

### 2.3.4. Immediate Availability Broadcast

Khi node chuyển:

OPEN → CLOSED  
hoặc  
CLOSED → OPEN

thì broadcast ngay thay vì đợi periodic interval.

Đây chính là cơ chế thay thế phần lớn vai trò của `/check_admission` cũ.

[CHÈN HÌNH: Node A/B/C broadcast state cho nhau]

---

## 2.4. Thiết kế cơ chế quyết định Offload

Đây nên là một trong những phần trọng tâm nhất của Chương 2.

### 2.4.1. Latency Budget

Giới thiệu `MAX_WAIT`.

Trong experiment cuối:

`MAX_WAIT_MS = 200`

Ý nghĩa: task không nên được dự đoán phải chờ local quá 200 ms.

### 2.4.2. Ước lượng Local Waiting Time

Trình bày ba thành phần:

`elapsed_wait`

`local_backlog`

`avg_service_time`

và:

`estimated_remaining_wait = local_backlog × avg_service_time`

`estimated_total_wait = elapsed_wait + estimated_remaining_wait`

Sau đó:

- estimated_total_wait ≤ MAX_WAIT → LOCAL
- estimated_total_wait > MAX_WAIT → OFFLOAD.

[CHÈN CÔNG THỨC/HÌNH: estimated_total_wait]

### 2.4.3. Average Service Time và EMA

Giải thích Worker đo `service_time` cho mỗi task và cập nhật bằng EMA:

`EMA_ALPHA = 0.1`

Mục đích là để estimator thích nghi với tốc độ xử lý hiện tại thay vì dùng một latency cố định.

### 2.4.4. Bootstrap

Giải thích trường hợp Worker vừa khởi động chưa có `avg_service_time`.

Task đầu tiên giữ local để lấy mẫu service time đầu tiên, sau đó estimator mới hoạt động bình thường.

---

## 2.5. Thiết kế Scheduler

Điểm quan trọng: Scheduler bây giờ **không quyết định LOCAL/OFFLOAD nữa**.

### 2.5.1. Phân tách Offload Decision và Destination Selection

Trình bày rõ:

OffloadDecision trả lời:

> Có cần offload không?

Scheduler trả lời:

> Nếu đã cần offload thì chọn node nào?

Đây là một trong những điểm kiến trúc quan trọng nhất của bản mới.

### 2.5.2. Round Robin Scheduler

Chỉ mô tả destination selection tuần tự.

Không còn CPU threshold, queue threshold hoặc local decision trong Round Robin.

### 2.5.3. Reactive Scheduler

Reactive chọn candidate có pressure thấp nhất:

- CPU pressure;
- RAM pressure;
- Temperature pressure.

Không dùng `avg_service_time` hay estimated destination wait trong ranking ở phiên bản hiện tại.

---

## 2.6. Thiết kế Transport và Dispatch

Phần này cần có vì architecture mới đã thay HTTP critical path bằng datagram + background queues.

### 2.6.1. Local Transport

Task Generator → Runtime và Runtime → Worker dùng Unix Domain Datagram Socket.

### 2.6.2. Remote Offloading

Runtime A → offload queue → background sender → UDP → Runtime B.

Không còn HTTP `/check_admission` hoặc HTTP POST `/submit_task` trên critical path.

### 2.6.3. Asynchronous Dispatch

WorkerInterface có:

- local_queue;
- offload_queue;
- local sender thread;
- offload sender thread.

Mục tiêu là RuntimeManager không phải chờ network/socket I/O.

[CHÈN HÌNH: local_queue và offload_queue]

---

# CHƯƠNG 3. XÂY DỰNG HỆ THỐNG

Chương này trả lời câu hỏi:

> Các thiết kế ở Chương 2 được hiện thực như thế nào?

Không lặp lại lý do thiết kế.

## 3.1. Môi trường triển khai

### 3.1.1. Raspberry Pi Cluster

Thông số ba Pi, topology, mạng.

### 3.1.2. Môi trường phần mềm

Ubuntu, Python, ONNX Runtime và các thư viện chính.

---

## 3.2. AI Inference Worker

### 3.2.1. Mô hình và dữ liệu đầu vào

Mô tả rất ngắn mô hình 1D CNN và window input.

### 3.2.2. Worker Queue và Inference Consumer

Mô tả Worker lấy task và inference.

### 3.2.3. Service Time Measurement

Mô tả implementation timer bằng `time.perf_counter()` và cập nhật EMA.

---

## 3.3. Xây dựng Adaptive Runtime

### 3.3.1. RuntimeManager

Hiện thực orchestration flow.

### 3.3.2. OffloadDecision

Hiện thực MAX_WAIT estimator.

### 3.3.3. Scheduler

Hiện thực Round Robin và Reactive.

### 3.3.4. WorkerInterface

Hiện thực local/offload dispatch queue và background sender.

---

## 3.4. Xây dựng Monitoring

### 3.4.1. Local Monitoring

### 3.4.2. Broadcast Sender và Listener

### 3.4.3. Sequence và Heartbeat

### 3.4.4. Availability Update

Phần này tập trung implementation, không nhắc lại lý thuyết.

---

## 3.5. Giao tiếp giữa các thành phần

### 3.5.1. Unix Domain Datagram Socket

Local path.

### 3.5.2. UDP Offload

Remote path.

### 3.5.3. Broadcast Channel

Monitoring path.

Có thể chèn một bảng rất hữu ích:

| Path                     | Transport     | Mục đích            |
| ------------------------ | ------------- | ------------------- |
| Generator → Runtime      | Unix Datagram | Local task submit   |
| Runtime → Worker         | Unix Datagram | Local execution     |
| Runtime → Remote Runtime | UDP Datagram  | Offload             |
| Monitoring → LAN         | UDP Broadcast | State dissemination |

---

## 3.6. Logging và điều khiển thực nghiệm

### 3.6.1. Decision / Execution / Resource Logger

### 3.6.2. Task Generator

### 3.6.3. Experiment Manager

Không cần tách nhỏ hơn nữa.

---

# CHƯƠNG 4. THỰC NGHIỆM VÀ ĐÁNH GIÁ

Chương này trả lời:

> Runtime mới hoạt động như thế nào trên cluster thực và trade-off là gì?

Hiện bạn nói chưa muốn chốt scenario, nên phần scenario có thể tạm để placeholder.

## 4.1. Thiết lập thực nghiệm

### 4.1.1. Mục tiêu đánh giá

Tập trung vào:

- waiting latency;
- tail latency;
- workload redistribution;
- task loss;
- resource behavior.

### 4.1.2. Cấu hình Runtime

Nêu:

- MAX_WAIT = 200 ms;
- EMA_ALPHA = 0.1;
- monitoring/broadcast parameters;
- scheduler mode.

### 4.1.3. Các mode so sánh

- Baseline
- Round Robin
- Reactive

Nhấn mạnh fairness:

- when to offload giống nhau;
- where to offload khác nhau.

---

## 4.2. Kịch bản và Metrics

### 4.2.1. Kịch bản Workload

[TBD – cập nhật khi chốt scenario cuối]

### 4.2.2. Execution Metrics

- t_wait median/P95/P99/max;
- t_total median/P95/P99;
- t_infer median.

### 4.2.3. Offloading và Distribution Metrics

- offload count;
- offload ratio;
- execution distribution;
- sent/executed/lost task.

### 4.2.4. Resource Metrics

CPU, RAM, Temperature.

---

## 4.3. Kết quả và so sánh thực nghiệm

Tôi đề xuất chỉ giữ ba mục lớn để tránh lặp.

### 4.3.1. Task Waiting và Total Latency

Đây nên là phần kết quả quan trọng nhất vì policy mới được thiết kế quanh MAX_WAIT.

### 4.3.2. Workload Distribution và Offloading

Xem runtime có thật sự chia tải và task đi đâu.

### 4.3.3. Resource Utilization và Reliability

CPU/RAM/Temperature và task loss do UDP.

---

## 4.4. Thảo luận

### 4.4.1. Hiệu quả của Latency-budget Offloading

Phân tích:

- offload quá sớm;
- offload quá muộn;
- MAX_WAIT có phù hợp không;
- estimator có phản ứng đúng không.

### 4.4.2. Round Robin và Reactive

Tập trung destination selection.

### 4.4.3. Trade-off và giới hạn

- runtime overhead;
- UDP reliability;
- stale neighbor state;
- cluster chỉ có 3 node;
- Reactive ranking còn đơn giản;
- communication cost chưa được mô hình hóa.

---

# CHƯƠNG 5. KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN

Chương cuối chỉ nên ngắn.

## 5.1. Kết luận

Trả lời đề tài đã xây được gì và runtime hoạt động như thế nào.

## 5.2. Kết quả đạt được

Tập trung contribution ở mức hệ thống:

- decentralized runtime;
- broadcast monitoring;
- latency-budget OffloadDecision;
- EMA service-time estimator;
- asynchronous dispatch;
- fairness giữa RR/Reactive.

## 5.3. Hạn chế

- 3-node cluster;
- UDP task loss;
- fixed MAX_WAIT;
- Reactive ranking đơn giản;
- chưa communication-aware;
- chưa đánh giá scalability lớn.

## 5.4. Hướng phát triển

- dynamic/adaptive MAX_WAIT;
- destination waiting-time estimation;
- reliable datagram / ACK nếu cần;
- larger cluster;
- heterogeneous nodes;
- predictive policy.

---

### Mạch logic toàn báo cáo từ Chương 2 trở đi

Tôi nghĩ đây là mạch tốt nhất cho phiên bản mới:

**Chương 2:** tại sao và thiết kế hệ thống như thế nào  
→ **Chương 3:** hiện thực thiết kế đó ra sao  
→ **Chương 4:** chạy thực tế thì hành vi và trade-off như thế nào  
→ **Chương 5:** kết luận, hạn chế và hướng tiếp theo.

Quan trọng nhất là từ giờ báo cáo nên xoay quanh ba lớp quyết định rất rõ:

**Safety → Offload Decision → Destination Selection**

thay vì kiến trúc cũ:

**CPU threshold → Scheduler → admission check**.