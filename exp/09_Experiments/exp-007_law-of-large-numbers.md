**Goal**: Observe if law of large numbers is true in python
**Date**: 5/6/2026

---
### Journey
Very simple code:
```
n = 1000000
num_head = 0
num_tail = 0

for i in range(n):
    coin = random.randint(0, 1)
    if coin == 0:
        num_head += 1
    if coin == 1:
        num_tail += 1


print(f"Numbers of head: {num_head}")
print(f"Numbers of tail: {num_tail}")
```

### Results
With n = 10,
```
Numbers of head: 7
Numbers of tail: 3
```

With n = 100,
```
Numbers of head: 45
Numbers of tail: 55
```

With $n = 1000000$,
```
Numbers of head: 499893
Numbers of tail: 500107
```
With $n = 10000000$
```
Numbers of head: 4998113
Numbers of tail: 5001887
```
### Insights

- Funtion randint of random library can stimulate well randomness.
### Question
> Why, How can this function work so well even if it's just a stimulation itself?


---

**Related content**:
[[Law of large numbers]],
