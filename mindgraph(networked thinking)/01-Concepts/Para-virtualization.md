In this way, virtual machine OS (the guest OS) know it is living in the virtual OS, and can call hypervisor for help.

> So what kind of help does it need?

#### 1. **Efficient I/O Operations**
- Example: Disk, network, or memory I/O calls that would normally go through complex emulated hardware can now use **direct hypercalls**, which are **faster and simpler**.
#### 2. **Trap Handling**
- Instead of simulating things like page faults or privileged instructions in hardware, the guest OS **calls the hypervisor directly** (since it knows it’s virtualized).
- This saves the time/overhead of handling traps and exceptions.
#### 3. **Memory Management**
- The guest OS and hypervisor cooperate more directly on managing memory — like using **shared page tables** or **ballooning** for better performance and utilization.
#### 4. **Scheduling Support**
- The hypervisor manages **CPU scheduling** across multiple VMs. In para-virtualization, the guest OS may yield the CPU voluntarily to help the hypervisor manage resources more fairly.