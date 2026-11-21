**Goal**: Detect sensor with DHT11 and Raspberry Pi 4.
**Date**: 28/5/2026  - 29/5/2026

---
**Journey**:
Read DHT11 manual, don't understand, ask chatPGT, learn about pull-up and pull-down as the way to communicate with it.
(Pull-up)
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

I am finding a way to read the data from DHT11.
ChatGPT instructs me wrongly, or it approachs the problem in that way. Thus, I read the DHT11 manual myself. And here is what I find.
```
Once DHT11 detects the Start Signal, it will send out a low voltage level response signal, which lasts 80us. Then it sets the voltage level from low to high and keeps it for 80us. 
Now data transmission will start. Every bit of data begins with the 50us low voltage level and then switch to high voltage level; high voltage level duration depends on the bit value that have to be transmitted: a 1 bit has an high voltage level duration of 27uS, a 0 bit has an high voltage level duration of 70uS.
```
That means, if I want to receive every bit of data, I need a way for Raspberry Pi to differentiate **27uS**, **50uS** and **70uS**.
But how? And how high is this voltage btw? Do we need MCP3008 (ADC) to find out? Because if we use normal way, it will just print out full of **1s**.

First, I will record the input with the duration ~**160uS** (the duration of **DHT11** responding start signal) to check if it detects the start signal.
The results after many runs will look like this:
```
[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```
Rate:
- Attempt ($n$): $1:3.00:1.17:2.33$
- Attempt ($n+1$): $1:1.58:0.76:0.88$

I printed out the results with the case of 10ms, and see that ~50% last bit is **1s**. 
![[results-10ms.png]]Thus, the fact that communication process is ~4ms is true. 
So, I cut it down to 5ms. Counting the number of each string of **1s** and ignore the last bit. And here what I printed out.
```
[3, 17, 15, 43, 50, 16, 15, 50, 51, 16, 17, 17, 17, 10, 17, 17, 19, 17, 17, 17, 50, 50, 50, 18, 39, 18, 28, 28, 28, 28, 18, 27, 85, 15, 81, 11, 80, 28, 28, 11, 81]
```
Decode it into binary.
```
[0, 0, 0, 0, 1, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 0, 1]
```
Decode it into (8bit integral RH data + 8bit decimal RH data + 8bit integral T data + 8bit decimal T data + 8bit check-sum).
```
8, 128, 14, 0
```
Something is wrong here, because decimal data is usually equal **0**. And it is **not** the numbers after the comma.
I printed out the length of bits above.
And find out, it is **always** equal to 1 of 3 values: **39**, **40**, **41**.
	![[results-exp-006.png]]
	From above to below,
	- Raw data input in ~6ms.
	- Length of raw data.
	- Length of high pulse (the run of ones).
	- Data converted into bits(0/1).
	- Length of data converted.
	- Final data (**Rh** int, **Rh** decimal, **temp** int, **temp** dec, checksum).
I reviewed my code, in the loop I had removed the last bit, and popped the first bit as well.
But the thing is, the first bit may **not** be redundant, so whenever its length is **39** or **40**, I will not remove the first bit.
And I keep it looping whenever checksum is correct.
It is good. Now I will display it on LCD 1602 and logging into **log.txt**.
![[result-exp-006-lcd.mp4]]

**Insights**:
1. Learn about pull-up and pull-down, electromagnetic interference.
2. First time to read a module (DHT11) manual, and understand it pretty well (~**90**%).

**Question**:

---
**Related content**:
[[Electromagnetic interference]],
[[Pull-up]],
[[Pull-down]]