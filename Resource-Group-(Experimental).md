Resource Group is new design and rewriting of resource queue and will become next generation of Greenplum resource manager. 
The work is still in-progress and under active development. 

### The problem in resource queue
* **Deadlock:**
As current resource queue is per-query resource management and is using GPDB lock to implement wait/notify mechanism, so some customers have encountered deadlock. 
* **Panic:**
As we use shared memory and locks, it might trigger panic when the code has a bug. 
* **active_statement:**
Resource queues not tracking number of active statements accurately in some cases.
* **Memory:**
there is no notice when users over subscribe the resources. resource queue memory is ignored on some operators and functions.
* **Priority:**
A tree structure around queues with inheritance would make it easier to envision them as a whole.  A queue cannot be allocated a percentage of resources on a priority. Clients want to subset/bound the resources. Priority cannot guarantee the amount of percentage resources, this leads to a new requirement for cpu percentage.
* **cost_limit:**
Cost is not a reliable way to identify or manage resources. Cost is only relative within the context of executing a single query and comparing costs between queries isn't workable. It is a bit tricky and confusing.
### Design Goal
* **Stable:** avoid deadlock and panic and limit the error in query or session level
* **Resource Isolation:** users's query should run within the allocated resource limitation including memory and CPU
* **Simple and manageable:** provide simple and consistent interface, and statistics for resource tuning
### Difference from Resource Queue
| Metrics  | Resource Group | Resource Queue |
| ------------- | ------------- |------------- |
| Concurrency  | Transaction level  | Query level |
| CPU | by percentage; use cgroups  | by priority |
| Memory | group level redzone; better memory allocation and tracking | system level redzone; manage major operator memory usage |
### Milestones & Progress 
M0: Enable Resource group, SQL support, Assign group to a role (Completed)
M1: Manage Concurrency (In-progress)
M2: Manage CPU 
M3: Manage Memory
M4: MVP release

***

### User Guide
1. Enable Resource Group
2. Create resource group 
3. Assign a group to a role
4. Manage Concurrency
5. Manage CPU
6. Manage Memory
7. Drop and alter resource group