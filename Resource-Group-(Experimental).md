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
* M0: Enable Resource group, SQL support, Assign group to a role (Completed)
* M1: Manage Concurrency (In-progress)
* M2: Manage CPU 
* M3: Manage Memory
* M4: MVP release

***

### User Guide
#### 1. Enable Resource Group
Before you can use resource group, you need to enable this GUC: 
```
gpconfig -c gp_resource_manager -v 'group';
```
With this setting successfully, any queries will flow to user assigned resource group or default resource group. by default, the value of this GUC is 'queue', which means all queries will be assigned old resource queues no matter if you create resource group or not in the cluster. 

When managing CPU functionalities are finished, we will check if cgroup and dependent directories is available. If they are not ready, you cannot enable resource group.  
#### 2. Create resource group 
You can create resource group with the following syntax:
```
CREATE RESOURCE GROUP name WITH (option [...])
   where option can be:
        CPU_RATE_LIMIT cpu_rate_limit [, ...]
    	| MEMORY_LIMIT memory_limit [, ...]
        | [ CONCURRENCY concurrency [, ...] ]
	| [ MEMORY_REDZONE_LIMIT redzone 
```
Here are the description, restrictions, and valid value for these options:
* CPU_RATE_LIMIT
Mandatory. Define how many percentage CPU you want to allocate to this group. valid value range is (0, 1). the summary of all resource group cpu_rate_limit should not more than 1. 
* MEMORY_LIMIT

* CONCURRENCY
* MEMORY_REDZONE_LIMIT

3. Assign a group to a role
4. Manage Concurrency
5. Manage CPU
6. Manage Memory
7. Drop and alter resource group