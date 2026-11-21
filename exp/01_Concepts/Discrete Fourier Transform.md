---
aliases:
  - DFT
---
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

Based on Fourier Transform.