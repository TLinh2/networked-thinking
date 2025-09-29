> What is a server?

A server is a computer that provides services and resources to other computers (client), and thanks to [[Virtualization]] a single server can act like separated computers.

Suppose you have 4 computers, each one has 4GB RAM, you have 16 GB RAM in total.
A super computer is that you have 16GB RAM on just a single computer. That is server.

>Then why do we use a super computer (server) instead of having more smaller computer (like laptops, PCs, ...)

 It's beacause of these disadvantages:
 - Hard to manage.
 - Hard to distribute work across random devices.

**Staging** Server - the server has fake data, used to deploy, test code.
**Production** Server - the server has real data of customers.

> Why do we need staging server?

Because with staging server we can run, test our code without changing the real data. If we test directly on it, the real data will be a mess.