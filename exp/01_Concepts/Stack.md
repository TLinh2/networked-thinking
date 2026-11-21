#os
Each [[Software thread (OS thread)|Thread]] has its own stack, and it lies on RAM.
When a thread was created, OS allocates it memory for stack. And this stack can only be used by the thread.
### What's inside the stack?
- function calls
- thread snapshot (for context switching)
- or temporary data...
