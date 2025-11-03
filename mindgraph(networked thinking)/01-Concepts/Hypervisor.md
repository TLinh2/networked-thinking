Hypervisor is a software in a server to manage, distribute, allocate resource for VM inside server. Hypervisor allows to distribute resources (CPU, RAM,...) more (not equal) for a VM than others **when it needed** (elasticity).
For example:
A server has 3 VMs:
-  One for *email*
-  One for *webserver*
-  One for *database*
Sometimes when webserver need to handle too **many** requests while others are idle or do not comsume all the resources, **hypervisor** will take the *redundant* and *give* webserver the resources.


There are **2** types of hypervisors:
![[hypervisor.png]]
1. Type I : runs **directly on a bare metal**. We allocate resources in it, after that, we install operating systems for each partition. Usually appear in enterprise because of it maximizes performance each operting sytems.
	Example : VMWare ESxi, Citrix Xenserver,...
2. Type II : runs **on top of the OS system** (like a software on Windows). Usually be used by developers to test or develop their apps whether their apps can be ran correctly on this operating system or not.
	Example : VMware workstation, Microsoft Virtual PC, ...

Hypervisor manages **kernel**, each OS system has a kernel, and this kernel manage resources : CPU, RAM, network of that VM.