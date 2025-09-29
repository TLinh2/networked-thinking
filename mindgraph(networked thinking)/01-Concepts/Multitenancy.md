Multitenancy means that data from multiple companies can be stored on a single server. 
Each will share with physical hardware, VMs but logically separatedly data.

Example :
Data - Alice(birth, sex, order, ...) from clothes store app.
Data - Bob(birth, balance, account, ...) from mobile banking app.
Data from Alice and Bob can be stored in a single server, <u>can be in the same VMs as well</u>, but are still **separated**.
