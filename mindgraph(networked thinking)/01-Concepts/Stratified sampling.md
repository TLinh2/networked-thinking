---
cssclasses:
  - machine-learning
---

Imagine you are an interviewer in a concert and want to find the answer whether attendee like it ot not. The concert has 1000 people, and of course, you maximum can interview 100 of them.
What do you do? Pick **random**, or **50/50 males and females**.
The answer is clearly, 50/50 males and females. That's called **stratified sampling**.
In general, we can say if we have many groups (gender (male/female), city address (California/Wyoming,...) and we need to split the data into train/dev/set, we have to make sure the train set, dev set, test set representative of the overall dataset as possible. If not, the results would likely be quite **biased**.

***Strata*** - (gender, city address,...)
***Stratum*** - male/female, California/Wyoming, ...
That's mean
A strata - **gender** (including male or female)
A stratum - **male** or **female**
