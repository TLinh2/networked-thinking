There are 3 type of software architecture:
1.  Monolithic Architecture
2.  Service-Oriented Architecture
3.  Microservices Architecture

### Monolithic Architecture
-  The entire system is **one** unit.
-  Using one codebase.
### Service-Oriented Architecture
-  The system is broken into **reusable services**.
-  These services may share the **same** database.
### Microservices Architecture
- The system is broken into **reusable services**.
- These services **never** share a database.


For example :
Company ABC - a retail company has 3 system.
1.  HR System : For employee to login and use.
2.  E-commerce System : For customer to use.
3.  Inventory System : For admin.

A software architecture is **just for one** system.
A *system* have **many** *modules*. And a *module* can have **many** *services*.

If ABC choose **monolith** for 3 systems. They will have different authentication (Employee authentication, User authentication, Admin authentication).

| HR System (monolith)                                      | E-commerce System (monolith)                                                                                                       | Inventory System (monolith)                           |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| - Employee Portal<br>   + Employee authentication service | - Login Module<br>   + User authentication service<br>   + Multi-Factor service<br>   + Password service<br>- Shopping cart Module | - Admin Dashboard<br>  + Admin authentication service |
But if ABC choose **SOA/Microservices**, *User authentication service* can be reusable.

| HR System (SOA / Microservices)                       | E-commerce System (SOA / Microservices)                                                                                            | Inventory System (SOA / Microservices)               |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| - Employee Portal<br>   + User authentication service | - Login Module<br>   + User authentication service<br>   + Multi-Factor service<br>   + Password service<br>- Shopping cart Module | - Admin Dashboard<br>  + User authentication service |

This is an advantage of using SOA/ Microservices : You don't have to create 3 user authenticate service when they are the same. Moreover, when scale up and down, SOA/ Microservices can be flexible than Monolith, because of maintaining one service will freeze all your monolithic system.

> So what is the difference between SOA and Microservices?

Notice the word '**may**' and '**never**' above. If ABC have a system like below, with **SOA**, user authentication service, Multi-Factor service, ... will share the same database. If User authentication service want info from Multi-Factor service, it just querys its database.
But if ABC choose microservices, each will have its own database. So If User authentication service want info from Multi-Factor service, it will call APIs to Multi-Factor service to get info. Using this method, when Multi-Factor service is broken down, it will take no effect to the others. And the system is alive.

| E-commerce System                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------- |
| - Login Module<br>   + User authentication service<br>   + Multi-Factor service<br>   + Password Encryption service<br>- Shopping cart Module |


### The relationship between its and cloud computing
"Cloud computing was born from the need for flexibility, but **software architecture** is what enables you to unlock its flexibility."

For example : 
If ABC has Shopping Cart module, Payment module in E-commerce system, and Black Friday is coming, how can they upgrade?

| Monolith                                                                                      | SOA                                                                                             | Microservices                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All system is bundled, so if Black Friday comes, they will have to **closed** the whole app ❌ | The system is broken into reusable services, but may *share* the same databse -> **Not easy** ❌ | - Each service is **independently**, so you just scale Shopping Cart while **not affecting** the other modules.<br>- Moreover, you also can deploy Payments separatedly to get higher security ✅ |
