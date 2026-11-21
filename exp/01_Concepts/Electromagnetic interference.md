EMI) - nhiễu điện từ.
EMI happens when a GPIO pin is set up as input, and we connect to in **nothing**.
```
GPIO ---- nothing
```
and now, GPIO will read 1,0,1,0,0,.. randomly. To fix this we use [[Pull-up]] or [[Pull-down]].