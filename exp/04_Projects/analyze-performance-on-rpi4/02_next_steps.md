Workload:
	**Chính**:
	- CNN inference trên Raspberry Pi 4.
	- So sánh model nhẹ vs nặng
	**Phụ**:
	- So sánh single-thread vs multi-thread
	- Ảnh hưởng của batch size
# 🟢 WEEK 1 — Environment & Baseline

**Mục tiêu:**
- Setup hoàn chỉnh
- Chạy được inference ổn định
- Đo được metric cơ bản
- Có baseline đầu tiên

**To-do:**
**1️⃣ Chuẩn bị môi trường hệ thống**
- [x]  Update Raspberry Pi OS
- [x]  Cài Python3 + pip
- [x]  Tạo virtual environment riêng cho project
- [ ]  Cài PyTorch
- [ ]  Kiểm tra import torch thành công
- [x] Thay vào đó, cài TFLite.

**2️⃣ Cài monitoring tools**
- [x]  Cài `htop`
- [x]  Cài `sysstat` (để dùng mpstat, iostat)
- [x]  Kiểm tra `vmstat`
- [x]  Kiểm tra lệnh `/usr/bin/time -v`
- [x]  Test thử từng tool để đảm bảo hoạt động

**3️⃣ Chuẩn bị workload CNN**
- [x]  Tạo folder project rõ ràng
- [x]  Tạo file `inference.py`
- [x]  Load model MobileNet
- [x]  Load model ResNet18
- [x]  Tạo input giả (random tensor 224x224)
- [x]  Chạy inference 1 lần thành công với mỗi model
- [ ] So sánh giữa việc quantize và không quantize
⚠️ Lưu ý:
- Chưa benchmark.
- Chưa tối ưu.
- Chỉ cần “run được”.

**4️⃣ Ổn định inference (warm-up phase)**
- [x]  Thêm warm-up 10–20 lần trước khi đo
- [x]  Đảm bảo không crash
- [x]  Đảm bảo memory không leak

**5️⃣ Viết script benchmark cơ bản**
- [x] Tạo file: `benchmark.py`
- [x]  Cho phép chọn model qua argument
- [x]  Cho phép chọn batch size (default = 1)
- [x]  Chạy inference N lần (ví dụ 50)
- [x]  Tính latency trung bình
- [x]  In ra:
    - [x] Average latency (ms)
    - [x] Std deviation
    - [x] Total time

**6️⃣ Thu thập metric hệ thống**
- [x]  Chạy benchmark với `/usr/bin/time -v`
- [x]  Ghi lại:
    - [x] User time
    - [x] System time
    - [x] Max RSS (RAM usage)
- [x]  Ghi lại CPU usage từ `htop` hoặc `mpstat`
- [x]  Lưu tất cả vào file `baseline_results.txt`

**7️⃣ Tổ chức dữ liệu**
- [x]  Tạo folder `results/week1`
- [x]  Lưu log raw
- [x]  Tạo bảng tổng hợp:
    - [x] Model
    - [x] Batch size
    - [x] Avg latency
    - [x] RAM usage
    - [x] CPU %

**📊 Kết quả cuối tuần:**
- [x]  MobileNet chạy ổn định
- [x]  ResNet18 chạy ổn định
- [x]  Có bảng latency trung bình
- [x]  Có CPU & RAM usage
- [x]  Có file baseline_results.txt
- [x]  Code benchmark rõ ràng, tách biệt inference & benchmark
- [x]  Có ghi chú insight ban đầu (ít nhất 3 dòng nhận xét)

**🎯 Definition of Done (rất quan trọng)**

Tuần 1 hoàn thành khi:
- Bạn có thể chạy 1 lệnh:
    
    `python benchmark.py --model mobilenet`
    
    và nó:
    - Warm-up
    - Chạy N lần
    - In latency
    - Có thể đo RAM/CPU



---

# 🟡 WEEK 2 — Model Size Analysis

**Mục tiêu:**
So sánh model nhẹ vs nặng.

**To-do:**
**1️⃣ Cố định môi trường thí nghiệm**
- [x]  Cố định batch size = 1 (hoặc giá trị bạn chọn làm chuẩn)
- [x]  Cố định số thread: 4 threads
- [ ]  Tắt các tiến trình nền không cần thiết
- [x]  Ghi lại:
    - CPU governor hiện tại: **performance**
    - Số core: **4 luồng**
    - RAM tổng: **4 GB**

**2️⃣ Chuẩn hóa quy trình benchmark**
- [x]  Warm-up cố định: 20 lần
- [x]  Số lần chạy chính thức cố định: 100 lần
- [ ]  Reset giữa các lần test model (nếu cần)
- [x]  Chạy mỗi model ít nhất 3 lần (để lấy trung bình)
**3️⃣ Thu thập metric cho MobileNet**
- [x]  Average latency (ms)
- [x]  Std deviation
- [x]  Throughput (img/s)
- [x]  Max RSS (RAM)
- [x]  CPU usage trung bình
- [x]  Lưu log vào `results/week2/mobilenet.txt`
**4️⃣ Thu thập metric cho ResNet18**
- [x]  Average latency (ms)
- [x]  Std deviation
- [x]  Throughput (img/s)
- [x]  Max RSS (RAM)
- [x]  CPU usage trung bình
- [x]  Lưu log vào `results/week2/resnet18.txt`
**5️⃣ Tạo bảng tổng hợp so sánh**
- [x]  Tạo file `results/week2/summary.csv`
- [x]  Các cột:
    - [x] Model
    - [x] Params (triệu tham số)
    - [x] Avg latency
    - [x] Throughput
    - [x] RAM usage
    - [x] CPU %
**6️⃣ Phân tích định lượng**
- [x]  % latency tăng của ResNet so với MobileNet
- [x]  % RAM tăng
- [x]  % throughput giảm
- [x]  CPU usage khác biệt bao nhiêu %
Viết ra:
- [x]  3–5 dòng nhận xét kỹ thuật
- [x]  1 giả thuyết vì sao model lớn chậm hơn
**7️⃣ Visualization**
- [x]  Vẽ biểu đồ Latency comparison
- [x]  Vẽ biểu đồ Throughput comparison
- [x]  Vẽ biểu đồ RAM usage comparison
- [x]  Lưu vào `results/week2/plots/`
⚠️ Không cần đẹp.  

**Kết quả cuối tuần:**
- [x]  Có summary.csv rõ ràng
- [x]  Có 3 biểu đồ so sánh
- [x]  Có số % chênh lệch cụ thể
- [x]  Có insight ban đầu về trade-off
- [x]  Có nhận xét dạng:

    > “Model lớn tăng X% latency nhưng tăng Y% memory, trong khi CPU usage chỉ tăng Z% → có thể memory-bound.”

**🎯 Definition of Done (Week 2)**

Tuần 2 hoàn thành khi:
- Bạn có thể nói:
    > “Trên Raspberry Pi của tôi, ResNet18 chậm hơn MobileNet khoảng ___%, sử dụng nhiều RAM hơn ___%, và throughput giảm ___%.”
- Và bạn có file + biểu đồ chứng minh điều đó.
---

# 🔵 WEEK 3 — Batch Size & Throughput Study

##### Mục tiêu:
Hiểu latency vs throughput trade-off.

##### To-do:
**1️⃣ Cố định cấu hình experiment**
- [x]  Chọn **1 model cố định** (ví dụ MobileNet)
- [x]  Cố định **thread count**
- [x]  Cố định **input resolution**
- [x]  Cố định **số lần benchmark (N)** = 5 lần
- [ ]  Ghi lại cấu hình experiment vào `results/week3/experiment_config.txt`
Ví dụ ghi:
`Model: MobileNet`  
`Threads: 4`  
`Input size: 224x224`  
`Iterations: 100`  
`Warm-up: 20`

**2️⃣ Chuẩn bị benchmark cho nhiều batch size**
Test các batch:
- [x]  Batch size = 1
- [x]  Batch size = 2
- [x]  Batch size = 4
- [x]  Batch size = 8
Với mỗi batch:
-  Warm-up
-  Chạy 5 lần
-  Ghi log

**3️⃣ Thu thập metric cho mỗi batch size**
Với mỗi batch size thu thập:
- [x]  Average latency (ms)
- [x]  Std deviation
- [x]  Throughput (images/sec)
- [x]  Max RSS (RAM usage)
- [x]  CPU usage trung bình
Lưu vào:
`results/week3/batch1.txt`  
`results/week3/batch2.txt`  
`results/week3/batch4.txt`  
`results/week3/batch8.txt`
4️⃣ Tạo bảng tổng hợp dữ liệu
-  Tạo file `results/week3/summary.csv`
Ví dụ:

|Batch|Latency|Throughput|RAM|CPU|
|---|---|---|---|---|
|1|||||
|2|||||
|4|||||
|8|||||
**5️⃣ Visualization**
- [x]  Vẽ biểu đồ **Batch Size vs Latency**
- [x]  Vẽ biểu đồ **Batch Size vs Throughput**
- [x]  Vẽ biểu đồ **Batch Size vs RAM usage**
Lưu vào:
`results/week3/plots/`
**6️⃣ Phân tích scaling**
Trả lời các câu hỏi sau:
- [x]  Latency tăng bao nhiêu khi batch tăng?
- [x]  Throughput có tăng tuyến tính không?
- [x]  Có batch size nào throughput tăng rất ít không?
- [x]  RAM tăng theo batch size như thế nào?
7️⃣ Insight hệ thống
Viết vào `results/week3/insights.md`
- [x]  Batch size nào có throughput tốt nhất
- [x]  Batch size nào có latency thấp nhất
- [x]  Batch size nào hợp với **real-time inference**
- [x]  Batch size nào hợp với **batch processing**
**📊 Kết quả cuối tuần**
- [x]  Có bảng `summary.csv`
-  Có 3 biểu đồ:
    - [x] Batch vs Latency
    - [x] Batch vs Throughput
    - [x] Batch vs RAM
- [x]  Có nhận xét scaling behavior
- [x]  Có kết luận về **optimal batch size**

##### 🎯 Definition of Done (Week 3)
Tuần 3 hoàn thành khi bạn có thể nói:

> “Trên Raspberry Pi, throughput tăng khi batch size tăng từ 1 → X, nhưng sau đó gần như không tăng nữa do bottleneck hệ thống.”

Hoặc:
> “Batch size 4 cho throughput tốt nhất trước khi RAM và latency tăng mạnh.”

Kết quả:
- Biểu đồ batch size vs throughput.
- Insight về optimal batch size cho edge.

---

# 🟣 WEEK 4 — Threading & Bottleneck

Mục tiêu:
Hiểu CPU scaling.
###### **To-do:**
- [ ] Benchmark preprocessing giữa batch 1 và batch 32 -> kết luận preprocessing không ảnh hưởng nhiều đến việc benchmark khác.
**1️⃣ Cố định cấu hình experiment**
- [x]  Chọn **model cố định** (giống week3) - mobilenet
- [x]  Cố định **batch size** - batch 8
- [x]  Cố định **input resolution**
- [x]  Cố định **iterations**
- [x]  Ghi config vào `results/week4/experiment_config.txt`
Ví dụ:
`Model: MobileNet`  
`Batch size: 4`  
`Input size: 224x224`  
`Iterations: 100`  
`Warm-up: 20`
**2️⃣ Chuẩn bị thread settings**
Test các thread:
- [x]  Thread = 1
- [x]  Thread = 2
- [x]  Thread = 3
- [x]  Thread = 4 (hoặc max core của Pi)
Nếu dùng PyTorch:
`torch.set_num_threads(N)`
**3️⃣ Chạy benchmark cho từng thread**
Với mỗi thread:
- [x]  Warm-up
- [x]  Chạy N lần
- [x]  Ghi latency
- [x]  Ghi throughput
Lưu vào:
`results/week4/thread1.txt`  
`results/week4/thread2.txt`  
`results/week4/thread3.txt`  
`results/week4/thread4.txt`
**4️⃣ Thu thập metric hệ thống**
Với mỗi run ghi:
- [x]  CPU utilization (`mpstat`)
- [x]  RAM usage (`/usr/bin/time -v`)
- [x]  Context switches (nếu đo được)
Nếu dùng `/usr/bin/time -v` sẽ có:
- [x] Voluntary context switches  
- [x] Involuntary context switches
**5️⃣ Tạo bảng tổng hợp**
- [x] Tạo: `results/week4/summary.csv`
Cột:
`Threads`  
`Latency(ms)`  
`Throughput(img/s)`  
`CPU(%)`  
`RAM(kB)`  
`ContextSwitch`
**6️⃣ Visualization**
Vẽ 3 biểu đồ:
- [x]  Threads vs Latency
- [x]  Threads vs Throughput
- [x]  Threads vs CPU usage
Lưu: `results/week4/plots/`
**7️⃣ Phân tích scaling**
Trả lời:
- [x]  Throughput tăng bao nhiêu khi tăng thread?
- [x]  Có scaling tuyến tính không?
- [x]  Khi nào throughput gần như không tăng nữa?
- [x]  CPU usage đạt bao nhiêu % khi saturation?
**8️⃣ Bottleneck reasoning**
Viết vào:
`results/week4/insights.md`
- [x]  Khi nào CPU saturation xảy ra
- [x]  Có dấu hiệu memory bottleneck không
- [x]  Context switching có tăng mạnh không
**📊 Kết quả cuối tuần**
- [x]  Có bảng summary.csv
- [x]  Có 3 biểu đồ scaling
- [x]  Có nhận xét về diminishing return
- [x]  Có giải thích bottleneck
🎯 Definition of Done (Week 4)
Tuần 4 hoàn thành khi bạn có thể nói:

> “Throughput tăng gần tuyến tính từ 1 → 2 threads, nhưng sau 3 threads tăng rất ít do CPU saturation.”

Hoặc:

> “Scaling bị giới hạn bởi memory bandwidth thay vì compute.”

**Nếu làm tốt tuần này bạn sẽ hiểu một điều rất quan trọng**
Đây là kiến thức **systems engineer thật sự**:

> Parallelism không miễn phí.

Thêm thread sẽ tạo:
- contention
- cache invalidation
- scheduler overhead
Phân tích:
- Scaling có tuyến tính không?
- Khi nào bị diminishing return?
- Có CPU bottleneck không?
Đây là tuần có chiều sâu OS nhất.

---

# 🔴 WEEK 5 — Bottleneck Analysis & Final Report

Mục tiêu:
Kết nối tất cả.

Bạn làm:
1. Tổng hợp toàn bộ dữ liệu
2. Vẽ biểu đồ:
    - Model vs latency
    - Batch vs throughput
    - Thread vs scaling

3. Viết phần:
    - Observations
    - Root causes (giải thích)
    - Trade-offs
    - Recommendations

Ví dụ:

- Nếu deploy real-time → dùng batch size 1
- Nếu batch processing → dùng batch size 4
- Nếu model > X → memory sẽ vượt ngưỡng


### Nếu memory-bound:
- giảm batch size
- optimize data layout
- fuse ops (compiler-level)
- dùng quantization khác
---
### Nếu compute-bound:
- tăng thread
- dùng SIMD / NEON
- optimize kernel
---
### Nếu scheduler-bound:
- pin thread (`taskset`)
- giảm thread count
- đổi threading model