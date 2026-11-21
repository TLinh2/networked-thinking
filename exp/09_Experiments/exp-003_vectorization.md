**Goal**: Benchmark speed of vectorization and no vectorization on MSI.
**Date**: 27/5/2026
**Results**:
Vectorization: ~0.0002
No vectorization: ~1.2575
-> Faster than ~6000x.
but **note**, of course it justs a simple loop.

![[result-of-vectorization.png]]
**Insights**:
Vectorization is very important in parralel computation, especially in AI.



