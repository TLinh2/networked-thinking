### I. Thinking in system
[[System]]
##### What made up of a system?
- Elements
- Interconnections
- Function or Purpose
##### Behavior of a system
[[Stock]]
[[Flow]]
![[stock-flow.png]]
[[Feedback]]

Chrateristic:
- **Momentum**: A stock takes time to change, because flows take take to change.
- 
### II. Kiến trúc máy tính
	 Những khái niệm liên quan đến phần cứng và cách chúng hoạt động ở tầng dưới.

[[Instruction Set Architecture|ISA]]
[[Clock speed]]
[[Instruction per Cycle|IPC]]
[[Propagation times]]
[[Address Bus]]
[[Selector]]
[[Accumulator]]
[[Jump]]
[[Conditional jump]]
[[Increment]]
[[Decrement]]
[[Decoder]]
[[Binary-code Decimal]]

[[Hardware thread (CPU thread)]]
[[RAM]]
[[Program counter]]
[[Computer]]
[[Stack overflow]]/ [[Stack underflow]]


### III. OS

> "Data movement is often more expensive than computation."


Tôi cần big picture, about what are the elements of Operating System, what does it used for? Top down approach. 
- RAM vs SSD
- Cache
- Thread
- Scheduler
- Network latency

	 Những khái niệm liên quan đến hệ điều hành và những thứ chạy bên trên phần cứng máy tính nói chung.

###### Cache
In physical hardware, L1, L2 Cache of every core is different from each other.
	CPU
		├── Core 0
		│   ├── L1 Cache
		│   └── L2 Cache
		│
		├── Core 1
		│   ├── L1 Cache
		│   └── L2 Cache
		│
		├── Core 2
		│   ├── L1 Cache
		│   └── L2 Cache
		│
		├── Core 3
		│   ├── L1 Cache
		│   └── L2 Cache
		│
		└── Shared L3 Cache
	In other words, L1 Cache of Core **0** is different from L1 Cache of Core **1**, **2**, **3**, ...
	And Core **0** cannot access directly to Cache of Core **1**, if needed, data will be moved from cache of Core **1** to Cache of Core **0**.
	**Cache line** is the smallest unit of data that CPU store from RAM to cache to utilize **spatial locality**. It means CPU will not only fetch a variable but nearby variables as well, and the data of that fetch is called a cache line.

**UMA**: Unified Memory Access
every CPU core use the same RAM. That's mean the amount of time to access RAM of Core 0 is nearly equal to Core 1.
**NUMA**: Non-unified Memory Access
the amount of time to access RAM is not the same for every core.
This problem arises when the number of CPU cores become large.
For example, a server can have:
1 mainboard
2-4 socket (where CPU is placed on mainboard)
4 RAM or more
Socket 0
 ├─ 32 cores
 └─ RAM A 64GB
Socket 1
 ├─ 32 cores
 └─ RAM B 64GB
 
CPU core can access any RAM (128GB), they are shared between CPU cores. But,
CPU in socket 0 reads data from RAM A faster than reading data from RAM B.
#### III.x. Scheduler
$t_{turnaround} = T_{completion} - T_{arrive}$
$t_{respond} = T_{firstrun} - T_{arrival}$
$t_{wait} =$ (any time spent ready but not running)
[[Multi-level feedback queue]]: optimize $t_{turnaround}$ and $t_{respond}$
**Proportional-share scheduler**/ fair-share scheduler: optimize CPU time.
How it works?
tickets - its (users, processes, ...) share for CPU.
Ex, 
Two processes A and B, A has 75 tickets while B has only 25.
And we hope A to receive 75% of the CPU and B the remaining 25%.

And here is its mechanism,
A holds tickets from 0 -> 74.
B holds tickets from 75 -> 99.
A random number is generated.
For example,
```
63 85 70 39 76 17 29 41 36 39 10 99 68 83 63 62 43 0 49
```
Then it will scheduler
```
A B A A B A A A A A A B A B A A A A A
```
In this example, B only gets (20%) of allocation, but when the **longer** these two jobs complete, the more **likely** they achieve the **desired** percentage. It follows the [[Law of large numbers]].


1. Fairness
	Ensure no thread is starvation.
2. Load Balancing
	Scheduler must balance workload to utilize multi-cores CPU. 
	Non-balancing,
		Core A: 100%
		Core B: 0%
	Balancing,
		Core A: 50-60%
		Core B: 50%
3. Cache locality
	[[Locality]]
	Good scheduler will optimize well cache locality, and its performance can increase by 30-50%.

**How to run process?**
[[Time slice]]
[[Time allotment]]
#### III.1. Compiler
##### C
Chúng ta có ví dụ,
**External Linkage**
//file1.c
int count =10;
Giả sử chúng ta có file2.c và muốn sử dụng biến count từ file1.c thì làm thế nào? Chúng ta cần extern:

//file2.c
**extern** int count;
Lúc này linker sẽ nối 2 file lại với nhau, và linkage sẽ quyết định count file1 có cùng với count file2 hay không.

**Internal Linkage**
Giả sử chúng ta muốn count của file1 private, không truy cập được từ bên ngoài?
//file1.c
static int count = 10;
Lúc này thì biến count trở thành private và nó sẽ chỉ có thể ref trong chính file1.

#### III.2 . Process and thread
###### Process và thread
Big picture của process và thread.
[[Process]] - một căn phòng/ không gian làm việc (được OS cấp) chứa:
	+ Giấy tờ (Code)
	+ Đồ đạc (Data)
*Note: mỗi phòng như thế có ít nhất một thread (gọi là main thread)*.
[[Software thread (OS thread)|Thread]] - những gì mà CPU đang làm, chẳng hạn như:
	+ Đang đọc dở trang X (PC).
	+ Có ghi chú riêng (register)
	+ Có bàn làm việc riêng ([[Stack]] trên RAM)
CPU logical cores - người vào phòng đó làm việc.

###### Time-sharing and Time slicing
[[Time slice]] is a technique that enables CPU to do alternatively multiple jobs.
[[Time-sharing]] is a framework that enbales multiple users to use or a process run on the same CPU, makes it like simlutaneously. And **Time slicing** is a way to do it.

###### Interrupt/ Exception events
[[System call]] is an activity that user space require kernel space to execute privileged operation.

**Interrupt** (hardware outside CPU)
- keyboard interrupt
- timer interrupt
- network card interrupt
**Exception** (inside CPU)
- divide by zero
- page fault
- syscall
- trap ([[Trap instruction]])

A [[Trap instruction]] is an instruction which activates exception **on purpose**.
CPU must stop the present thread and switch to kernel mode and do the following steps:
1. Identify kind of trap.
2. Look up in trap table.
3. Jump to the handler() equivalent to the trap in the table.
A trap table will look like this:

| Events             | Handler                  |
| ------------------ | ------------------------ |
| divide by zero     | `divide_error_handler()` |
| page fault         | `page_fault_handler()`   |
| syscall            | `syscall_handler()`      |
| keyboard interrupt | `keyboard_handler()`     |



[[Context switch]] is an act of CPU of switching from job A to job B.
[[Run queue]]

[[Stack pointer]]
[[Throughput]]
[[Wall time]]

##### Những bottleneck thường gặp
[[CPU Saturation]]
[[Scheduler contention]]
[[Overhead]]
[[Cache miss]]
[[Cache blocking]]
[[Cache contention]]
##### Kỹ thuật tối ưu CPU
[[Out-of-order Execution]]
[[SIMD]]
[[Simultaneous Multithreading|SMT]]
[[Page]]



## Embedded
MCU - microcontroller unit, a compact computer on a single chip.
[[Electromagnetic interference]] (EMI) - nhiễu điện từ.
EMI happens when a GPIO pin is set up as input, and we connect to in **nothing**.
```
GPIO ---- nothing
```
and now, GPIO will read 1,0,1,0,0,.. randomly. To fix this we use Pull-up or Pull-down.
**Pull-up**
```
VCC
 |
[R]
 |
GPIO
 |
Switch
 |
GND
```
When switch is **opened**, GPIO is pulled up to **VCC**, so GPIO = HIGH = 1.
When switch is **closed**, GPIO is connected with **GND**, GPIO = LOW = 0.

**Pull down**
```
VCC
 |
Switch
 |
GPIO
 |
[R]
 |
GND
```
When switch is **opened**, GPIO is pulled up to  **GND**, GPIO = LOW = 0.
When switch is **closed**, GPIO is connected with **VCC**, so GPIO = HIGH = 1.
## AI + System
[[Opset]]










