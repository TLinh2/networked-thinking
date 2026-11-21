**Goal**: Compare a for loop in C and in Python.
**Date**: 26/5/2026
**Results**:
- C: ~6s.
- Python: ~100s.

**Insights**:
C maybe faster than Python nearly **x20**.

**Question**:
> Why do we need Python? Why don't we just use C?

if a function in Python(which is written a few lines of code) is written in C, there may be thousands line of C code. If a researcher (AI researcher for example) wrote it in C, the effiency would be decreased, because they need to experiment fast.

> Why is Python so slow?

Python -> CPython -> C Code -> Machine Code
In this process, many subactivities were created and executed before it actually converted into machine code and ran.