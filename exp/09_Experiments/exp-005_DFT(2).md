**Goal**: Visualization sin cos on the original waveform.
**Date**: 28/5/2026 - 29/5/2026

---
**Journey**:
First we use Euler's formula, Fourier Tranform and Discrete Fourier Transform to see which sin or cos:
Euler's formula
$$
e^{i\theta} = \cos \theta + i \sin \theta
$$
Fourier Transform
$$  
F(\omega)  
=  
\int_{-\infty}^{\infty}  
f(t)\,e^{-i\omega t}\,dt  
$$
Discrete Fourier Transform
$$
X[k]  
=  
\sum_{n=0}^{N-1}  
x[n]\,e^{-i\frac{2\pi}{N}kn}  
$$

**Results**:
Visualization of **DFT** and original **waveform**,
with $k = 98, N = 31222$
![[dft-visualization.png]]
![[dft-audio-zoom-in.jpg]]
with $k=293, N=31222$
![[dft-audio-zoom-in(293).jpg]]
with $k=1027,N=31222$
![[dft-audio-zoom-in(1027).jpg]]
**Insights**:
Fourier transform: $w=2\pi f$ - continuous signal
Discrete Fourier transform: $wN=2\pi k$ - discrete signal
And $k$ and $f$ are **not** the same.

**Question**:
> 

---
**Related content**:
[[Euler's formula]],
[[Discrete Fourier Transform|DFT]],
[[Fourier Transform]],

