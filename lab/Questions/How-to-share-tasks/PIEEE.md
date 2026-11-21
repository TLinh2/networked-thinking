### Key
#computation-offloading #task-allocation #resource-management #distributed-execution

### Goal
Focused on:
- Application partitioning (What to offload? How can this be offloaded?)
- Task allocation (Where and when to offload?)
- Task execution (How to execute offloaded task?)
### Methods
##### 1. Application partitioning
> What to execute?

Divided an app into smaller tasks or components.

- **Programmer**-specified: programmer specify where tasks can be divided to offload
- **Automatic** analysis: use an app to analyze where to offload
- **Components** on different node: 
	A pipeline AI can be
		Pi 1: Camera + preprocessing
		Pi 2: CNN inference
		Pi 3: Postprocessing + result
- **Partitioning granularity**: Level of dividing apps.
	![[Pasted image 20261112014847.png]]
##### 2. Task Allocation
> Where to execute?

**2.1. Cloudlet Discovery**: Search for available nodes.
**2.2. Cloudlet Placement**: Select best nodes.
**2.3. Task scheduling**: Schedule when and what order of the tasks.
**2.4. Resource management**:  Manage and control resource of the system.

##### 3. Task Execution
.

### Results
### Difficulties and future work