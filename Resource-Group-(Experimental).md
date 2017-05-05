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
A queue cannot be allocated a percentage of resources on a priority. Clients want to subset/bound the resources. Priority cannot guarantee the amount of percentage resources, this leads to a new requirement for cpu percentage.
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
* M2: Manage CPU (In-progress)
* M3: Manage Memory
* M4: MVP release

***

### User Guide
#### 1. Enable Resource Group
Before you can use resource group, you need to enable this GUC with gpconfig and restart the cluster: 
```
gpconfig -c gp_resource_manager -v 'group';
```
With this setting successfully, any queries will flow to user dedicated resource group or default resource group. 

By default, the value of this GUC is 'queue', which means that Greenplum will use old resource queue to manage the resource. All queries will be assigned to users' specified or default resource queues no matter if you create any resource group or assign a group to a user in the cluster. 

When managing CPU functionalities are finished, we will check if cgroup and dependent directories is available on your cluster. If they are not ready, you cannot enable resource group.  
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
##### CPU_RATE_LIMIT
Mandatory. Define the percentage CPU that you want to allocate to this group. valid value range is (0, 1). the summary of all resource group cpu_rate_limit should not more than 1. 
##### MEMORY_LIMIT
Mandatory. Define the percentage memory you want to allocate to this group. valid value range is (0, 1). the summary of all resource group memory_limit should not more than 1. 
##### CONCURRENCY
Optional. Default value is 20. Define the concurrent transactions that you want this group to run at the same time, including active and idle transactions. If there are more transactions assigned to this group, they will be queued on this group. When one of running transactions is finished, the earliest pending transaction will be picked to execute. 

Valid value range is [0, max_connections]. A value 0 means that no query will be allowed to run in this group. 
##### MEMORY_REDZONE_LIMIT
Optional. Default value is 0.8. Define how many percentage memory of this group that a query can use in maximum before it will be terminated. valid value range is  (0, 1]. 

The CPU and memory limit is a constraint per segment. For example, a physical node has 120G memory and Greenplum is allowed to use 100G of system memory (there will be a new GUC to config this setting). If the node has 4 segments, each segment can use 25G (100/4) memory. If you define a group with memory_limit = 0.5, this group will use 12.5G (25/2) memory in maximum. The same to the CPU management. 

There are two default resource groups default_group and admin_group. 

You can check gp_resgroup_config view for all group settings. There are several fields proposed_* in this view and their purpose will be explained in managing concurrency and memory section.  
```
select * from gp_toolkit.gp_resgroup_config;
```
#### 3. Assign a group to a role
You can assign a group to role with one of the following SQL:
```
create role user1 with resource group rg1  password 'pass1';
alter role user1 resource group rg1;
```
If you don't specify a resource group for a user, or you reset an assignment with the following SQL, the system will use default resource group for the user.
```
alter role user1 resource group none;
```
If the user is a super user, the default resource group is admin_group. If the user is a normal user, the default group is default_group. 
#### 4. Manage Concurrency
We actually use two fields to track the resource group concurrency config, concurrency and proposed_concurrency. The concurrency value can be considered as a history setting and proposed_concurrency value can be thought as target setting. In most case, they are the same.

Consider the following scenario:
1) DBA creates a resource group with concurrency=5 for user1
```
create resource group rg1 with (concurrency=5, cpu_rate_limit=0.1, memory_limit=0.2)
```
2) user1 submits 4 long running queries into the group
3) DBA alters the resource group concurrency to 4. 
```
alter resource group rg1 set concurrency 4; 
```
In this case, the alter command will return immediately and successfully. When you check the gp_resgroup_config view by:
```
# select groupid,groupname,concurrency,proposed_concurrency from gp_toolkit.gp_resgroup_config where groupname='rg1';
 groupid | groupname | concurrency | proposed_concurrency 
---------+-----------+-------------+----------------------
   16385 | rg1       | 5           | 4
```
You will see concurrency is still 5 and proposed_concurrency is 4. This means that currently running queries in this group is more than 4 and it is right. Greenplum will try to limit any new upcoming queries running in this group. If one of 5 running queries is finished and there are queueing queries in this group, none of these queuing queries will be put into execution, since the updated concurrency limit is 4. If two of the 5 running queries are finished, one queuing query will be waken up to execute so the concurrency in this group is up to 4 eventually. 

When your query is managed by resource group, you might be interested in the overall group status or your individual query status. Some system view will help here, e.g. gp_resgroup_status and pg_stat_activity. 
  
If your group is created with 3 concurrent query limit, and you have 5 queries are submitted, you will see the following data when check pg_stat_activity:
```
# select current_query, waiting, rsgname, rsgqueueduration from pg_stat_activity;
                                  current_query                                  | waiting |   rsgname   | rsgqueueduration 
---------------------------------------------------------------------------------+---------+-------------+------------------
 <IDLE>                                                                          | f       | admin_group | 
 select current_query, waiting, rsgname, rsgqueueduration from pg_stat_activity; | f       | admin_group | 
 select pg_sleep(60);                                                            | f       | rg1         | 
 select pg_sleep(60);                                                            | f       | rg1         | 
 select pg_sleep(60);                                                            | f       | rg1         | 
 select pg_sleep(60);                                                            | t       | rg1         | 00:00:03.97057
 select pg_sleep(60);                                                            | t       | rg1         | 00:00:03.159501
```
Here is more explanation to the output fields:
* waiting: whether this query is pending to execute or not
* rsgname: the resource group name for this query to be run
* rsgqueueduration: how long the query is queued since it is submitted

For overall status in resource groups, the following query can show more status:
```
# select g.rsgname, s.num_running, s.num_queueing, s.total_queue_duration, s.num_queued, s.num_executed from gp_toolkit.gp_resgroup_status s, pg_resgroup g where g.oid = s.groupid;
    rsgname    | num_running | num_queueing | total_queue_duration | num_queued | num_executed 
---------------+-------------+--------------+----------------------+------------+--------------
 default_group | 0           | 0            | 00:00:00             | 0          | 0
 admin_group   | 1           | 0            | 00:00:00             | 0          | 30
 rg1           | 0           | 0            | 00:01:54.19332       | 2          | 5
```
Here is more explanation to the output fields:
* num_running: the running query count in this group
* num_queueing: the queueing query count in this group
* num_queued: the total queued query count in this group, exclude the queuing queries
* num_executed: the total executed query count in this group, exclude the executing queries
* total_queue_duration: the total queued time of all queued queries in this group, exclude the queueing queries

#### 5. Manage CPU
#### 6. Manage Memory
#### 7. Drop resource group
#### 8. Statistics