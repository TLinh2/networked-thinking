## Rule 1 — Higher Priority Wins
- If `Priority(A) > Priority(B)`, then:
  - Job **A** runs.
  - Job **B** does **not** run.
## Rule 2 — Equal Priority Uses Round Robin
- If `Priority(A) = Priority(B)`, then:
  - Jobs **A** and **B** share the CPU using **Round Robin** scheduling.
  - The **time slice (quantum)** is determined by the queue they belong to.
## Rule 3 — New Jobs Start at the Top
- Whenever a new job enters the system:
  - It is placed into the **highest-priority queue** (the topmost queue).
## Rule 4 — CPU Usage Lowers Priority
- Each queue has a fixed **time allotment**.
- Once a job has exhausted its allotted CPU time at its current priority level:
  - Its priority is reduced.
  - The job is moved down to the next lower-priority queue.
- This happens **regardless of how many separate CPU bursts** the job used to consume that time.

> **Note:** Even if a job voluntarily yields the CPU many times, once its total allotted CPU time at that level is consumed, it is demoted.
## Rule 5 — Periodic Priority Boost
- After every time period **S**:
  - Move **all jobs** in the system back to the **highest-priority queue**.

> This prevents starvation and gives long-running jobs another chance to run at high priority.