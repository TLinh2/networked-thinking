Virtualization - mean not real, but make to be real

### What is Virtualization? Why?
Suppose you have 3 computers, each one has 4 GB RAM. And one runs linux with application mail, one runs windows for web server, one runs unix for database. 
But what if I merge it into one computer, it can run 3 diffrerent operating systems, has 12 GB RAM in total? It called as a super computer. That is the definition of [[Server]].

=> Thanks to **virtualization**, a computer can behave like multiple different computers, each one called a [[Virtual machine]], although share the same physical hardware (mean one single computer). 

> Why do we need virtualize? We just split into 3 computers, shoule we? Each one will be more effective if it does one job (one for email, one for web, one for database). So why do we do that?

=> The porblem here, we **don't know** which one (email, web, database) will use more resource. When we split into 3 computers, **each** one do a particular job, what if no one send email (email server is *idle*) and webserver is very busy (*lag*) for many requests at that time. How can we solve that? **But** when we run 3 applications on a single server, shared the same resources if one idle it can share resource for the others. => That's **why** we need virtualization.

### Hypervisor
The job to manage resource in a single server, when to allocate more for this VM but not that one is assigned for a software called ([[Hypervisor]]).


### Full-virtualization and Para-virtualization
If the guest OS (Virtual Machine OS) **think** it is living in a real hardware (real furniture), independently, it's called [[Full-virtualization]].
If the guest OS **know** it is living in a virtual hardware (fake furniture), and can call [[Hypervisor]] for help, it's called [[Para-virtualization]].

For example, Imagine this:

| Reality          | In virtualization   |
| ---------------- | ------------------- |
| An office        | physical hardware   |
| Workers inside   | the guest OSes      |
| Building manager | Hypervisor          |
| Furniture        | CPU, RAM, Disk, ... |

**Full-virtualization** is that the worker(guest OS) is not designed to ask for permission : "*May I use this chair (disk for example)*?" but it thinks the chair is **its own** and it don't need to ask anyone to sit its chair. If the hypervisor sees the chair **is being occupied** by another guest OS, it will fake reply to that worker : return a delay or error (like : "Please wait") and that worker will think like : "Hmm, the disk failed? Well, not my fault". And it will not be able to realize it is being tricked. Hypervisor still *behind* the scenes and the secret is still *hidden*.
**Para-virtualization** is that the worker knows that it is fake, it will politely ask : May I use this chair? Then the hypervisor can answer explicitly : "No, it is being used by other worker." since no trick in the first place.

In reality, there maybe a **conflict**. So the hypervisor on the top must manage resource well to avoid two workers (guest OS) ask something at the **same** time. Something here can be privileged instruction (e.g., "give me full control of the CPU"), and the hypervisor must **intercept** it silently and stay hidden.