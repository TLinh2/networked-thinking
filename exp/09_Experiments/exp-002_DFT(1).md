**Goal**: Plug numbers into Discrete Fourier Transform formula.
$$  
X[k]  
=  
\sum_{n=0}^{N-1}  
x[n]\,e^{-i\frac{2\pi}{N}kn}  
$$
- $x[n]$: tín hiệu rời rạc
- $X[k]$: tần số thứ k mạnh bao nhiêu
- $N$: tổng số sample
- $\frac{2\pi}{N}$: chuẩn hóa để sau N bước thì quay được một vòng tròn

- $n$: chỉ số thời gian (sample index)
- $k$: chọn tần số để kiểm tra, ví dụ,
	$k = 1$ -> sóng quay chậm
	$k = 5$ -> sóng quay nhanh hơn

**Date**: 26/5/2026
**Results**:
1. Thử trên tập dữ liệu đơn giản, và vẽ biểu đồ Amplitude DFT với từng tần số k,
![[bar-chart-simple-data.jpg]]
2. Thử trên một audio "Hey Snips" của tôi
	- Amplitude waveform ban đầu
	![[waveform-audio.jpg]]
	- Chuyển sang DFT,
	![[bar-chart-audio.jpg]]
	Khá đẹp. Tôi giờ mới được thực sự thấy nó đúng là thử từng tần số k, và giờ bằng mắt thường tôi cũng có thể thấy tần số có DFT Amplitude cao nhất.

**Insights**:
- n phải được lấy **đều** theo thời gian, ví dụ dữ liệu nhiệt độ, x tại thời điểm n có nhiệt độ là bao nhiêu?

| n   | x[n] |
| --- | ---- |
| 0   | 20   |
| 1   | 22   |
| 2   | 25   |
| 3   | 21   |
| 4   | 20   |
trên đây là ví dụ hợp lệ.

| n   | x[n] |
| --- | ---- |
| 0   | 27   |
| 2   | 12   |
| 5   | 25   |
| 7   | 23   |
| 8   | 22   |
ví dụ này không hợp lệ.
Ở đây n không phải biểu thị thời gian, vì nếu chúng ta lấy ,ẫu theo trục thời gian t như thế này thì nó vẫn đúng,

| n   | thời gian t |
| --- | ----------- |
| 0   | 0s          |
| 1   | 2s          |
| 2   | 4s          |
| 3   | 6s          |

Công thức DFT không quan tâm chúng ta lấy dữ liệu tại thời điểm nào mà chỉ quan trọng chúng ta lấy dữ liệu có **đều** hay không, và chỉ số thời gian sẽ luôn là $$n=[0,1,2,3,...]$$
**Question**:
> Liệu tôi đã tách ra được thành sóng sin và cos chưa? Visualization thế nào?

-> [[exp-005_DFT(2)]]

---
[[Discrete Fourier Transform|DFT]]