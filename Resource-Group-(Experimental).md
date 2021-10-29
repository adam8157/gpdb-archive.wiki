**Note**: _**This is an early design document for the Greenplum Database Resource Group implementation. The page has not been actively maintained and does not reflect the complete current state of the feature**._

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
| Memory | better memory allocation and tracking | manage major operator memory usage |

The following differences also need your attention:
* **queue a query:**
Resource queue will only queue a query if there is no concurrency slot. Query might fail immediately if there is no minimal memory to run. Resource group will queue a query if there is no concurrency slot, or there is no available memory for query to execute. 
* **bypass resource management:**
Resource queue defines some rules to bypass resource management (concurrency limit), e.g. super user, some types of statements. This creates additional complication. There are also new requirements to add or remove bypass for some conditions. Resource group puts everything under management including super users. Super users' statements will be routed to default resource group admin_group. If DBA wants to assign more or less resource to super users, DBA can just alter this group. 
### Milestones & Progress 
* M0: Enable Resource group, SQL support, Assign group to a role (Completed)
* M1: Manage Concurrency (Completed)
* M2: Manage CPU (Completed)
* M3: Manage Memory (Completed)
* M4: MVP release (In-progress)

***

### User Guide
#### 0. Pre-requirements
Resource group is leveraging Linux Cgroup to manage CPU. You need to have cgroup on your system, properly configure cgroup as the following steps so that GPDB can have right permission:

(1) create gpdb cgroup config file at /etc/cgconfig.d/gpdb.conf with the following content:
```
group gpdb {
    perm {
        task {
            uid = gpadmin;
            gid = gpadmin;
        }
        admin {
            uid = gpadmin;
            gid = gpadmin;
        }
    }
    cpu {
    }
    cpuacct {
    }
}
```
(2) install and start the service 

For Redhat/Centos 7.x:
```
sudo yum install libcgroup-tools
sudo cgconfigparser -l /etc/cgconfig.d/gpdb.conf
```

For Redhat/Centos 6.x: 
```
sudo yum install libcgroup
sudo service cgconfig start
```

For Suse 11+:
```
zypper install libcgroup-tools
cgconfigparser -l /etc/cgconfig.d/gpdb.conf
```
(3) Confirm if the following directories exist with gpadmin:gpadmin as group and owner 
```
ls -l <CGROUP MOUNT POINT>/cpu/gpdb
ls -l <CGROUP MOUNT POINT>/cpuacct/gpdb
```
You can execute the following command to check your local CGROUP MOUNT POINT:
```
grep cgroup /proc/mounts
```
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
        | [ MEMORY_SHARED_QUOTA memory_shared_auota [, ...] ]
        | [ MEMORY_SPILL_RATIO memory_spill_ratio [, ...]
        | [ CONCURRENCY concurrency [, ...] ]
```
Here are the description, restrictions, and valid value for these options:
##### CPU_RATE_LIMIT
Mandatory. Integer. Define the percentage CPU that you want to allocate to this group. valid value range is (0, 100). the summary of all resource group cpu_rate_limit should not more than 100. 
##### MEMORY_LIMIT
Mandatory. Integer. Define the percentage memory you want to allocate to this group. valid value range is (0, 100). the summary of all resource group memory_limit should not more than 100. 
##### MEMORY_SHARED_QUOTA
Optional. Integer. Default value is 20. Define the percentage memory you want all queries in this group to share. valid value range is [0,100). 
##### MEMORY_SPILL_RATIO
Optional. Integer. Default value is 30. Define the percentage memory you want the queries to start spilling to file.  valid value range is (0,100). The sum of MEMORY_SHARED_QUOTA and MEMORY_SPILL_RATIO should be less than 100 (We also evaluate to remove this constraint). 
##### CONCURRENCY
Optional. Default value is 20. Define the concurrent transactions that you want this group to run at the same time, including active and idle transactions. If there are more transactions assigned to this group, they will be queued on this group. When one of running transactions is finished, the earliest pending transaction will be picked to execute. 

Valid value range is [0, max_connections]. A value 0 means that no query will be allowed to run in this group. 

The CPU and memory limit is a constraint per segment. For example, a physical node has 120G memory and Greenplum is allowed to use 100G of system memory (there will be a new GUC to config this setting). If the node has 4 segments, each segment can use 25G (100/4) memory. If you define a group with memory_limit = 50, this group will use 12.5G (25/2) memory in maximum. The same to the CPU management. 

There are two default resource groups default_group and admin_group. Default groups can be altered but cannot be dropped. 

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
Concurrency manages the maximum concurrent transactions in a group. If your group is created with 3 concurrent limit with the following statement:
```
create resource group rg1 with (concurrency=3, cpu_rate_limit=20, memory_limit=30);
```
and you have 5 queries/transactions are submitted, you will see 3 running queries and 2 queueing queries. You can see the following data when check pg_stat_activity:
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
# select rsgname, num_running, num_queueing, total_queue_duration, num_queued, num_executed from gp_toolkit.gp_resgroup_status;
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

We actually use two fields to track the resource group concurrency config, concurrency and proposed_concurrency. The concurrency value can be considered as a history setting and proposed_concurrency value can be thought as target setting. In most case, they are the same.

Consider the following scenario:
1) DBA creates a resource group with concurrency=5 for user1
```
create resource group rg1 with (concurrency=5, cpu_rate_limit=10, memory_limit=20)
```
2) user1 submits 5 long running queries into the group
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
You will see concurrency is still 5 and proposed_concurrency is 4. This means that currently running queries in this group is more than 4 and it is right. Greenplum will try to limit any new upcoming queries running in this group. If one of 5 running queries is finished and there are queueing queries in this group, none of these queuing queries will be put into execution, since the updated and expected concurrency limit is 4. If two of the 5 running queries are finished, one queuing query will be waken up to execute so the concurrency in this group is up to 4 eventually. 

If your new setting is bigger than old value, or your concurrent running queries are smaller than the new setting, both concurrency and proposed_concurrency will be changed to reflect the new setting. In overall, concurrency might not be changed and proposed_concurrency will always be changed to record new settings. And Greenplum will try to manage the concurrent queries to be eventually consistent to your latest setting.  

#### 5. Manage CPU
cpu_rate_limit in resource group definition controls the allocated cpu resource to a group. If the system is idle and there is no running queries in some groups, the busy group queries will automatically run over its group cpu limit and use the cpu resource allocated to idle resource group. Once any queries is assigned and running in the idle group, the queries in previous idle group will immediately get all of its cpu resource to run, and the queries in previous busy groups will immediately shrink back to only use its own cpu resources. This feature is great and we called it cpu burst.

When there are multiple busy groups, they will burst to share the cpu resources of idle group according to their cpu_rate_limit weight. 

For example, if you create two resource groups with 
```
create resource group rg1 with (concurrency=3, cpu_rate_limit=20, memory_limit=30);
create resource group rg2 with (concurrency=3, cpu_rate_limit=40, memory_limit=30);
``` 
rg2 will have twice of rg1 resources. Since there are two default group, you can see their cpu_rate_limit difference as below:
```
# select groupid, groupname, cpu_rate_limit from gp_toolkit.gp_resgroup_config;
 groupid |   groupname   | cpu_rate_limit 
---------+---------------+----------------
    6437 | default_group | 30
    6438 | admin_group   | 10
   16385 | rg1           | 20
   16392 | rg2           | 40
```

If you have heavy workload in rg1 and rg2, and there is no queries in default_group and admin_group, you will see the following cpu_usage in these groups. cpu_usage is a statistic field in gp_toolkit.gp_resgroup_status view to show the realtime cpu usage by a group. The value is average value of all segments. The individual segment value is returned by cgroup accounting feature. 
```
# select groupid, rsgname, num_running, cpu_usage from gp_toolkit.gp_resgroup_status;
 groupid |    rsgname    | num_running | cpu_usage 
---------+---------------+-------------+-----------
    6437 | default_group | 0           | {"-1":0.00, "0":0.00, "1":0.00}
    6438 | admin_group   | 1           | {"-1":0.01, "0":0.02, "1":0.02}
   16385 | rg1           | 1           | {"-1":0.00, "0":0.30, "1":0.30}
   16392 | rg2           | 1           | {"-1":0.00, "0":0.59, "1":0.59}
```
cpu_usage is a json output to show the group cpu usage on each segment's host. in my environment, my segment 0 and 1 are on the same host, so their cpu usage is also same. -1 means the master node. 

both rg1 and rg2 are using more cpu resource than their definition. rg2's usage is almost twice of rg1's. 

When you start some busy queries in default_group, you will see that the query in default_group will immediately get its cpu allocation to run, while rg1 and rg2 cpu usage will shrink back to close to their limits:
```
# select groupid, rsgname, num_running, cpu_usage from gp_toolkit.gp_resgroup_status;
 groupid |    rsgname    | num_running | cpu_usage 
---------+---------------+-------------+-----------
    6437 | default_group | 1           | {"-1":0.01, "0":0.31, "1":0.31}
    6438 | admin_group   | 1           | {"-1":0.00, "0":0.00, "1":0.00}
   16385 | rg1           | 1           | {"-1":0.01, "0":0.20, "1":0.20}
   16392 | rg2           | 1           | {"-1":0.01, "0":0.40, "1":0.40}
``` 
The cpu_usage in a group won't be exactly the same as your definition. In our testing, we saw some +/-5% difference sometimes, but the difference will automatically be tuned to close to its definition soon. So for long term statistics, cgroup works well on cpu resource allocation. 

A GUC gp_resource_group_cpu_limit is provided to define the maximum CPU for resource group. The default value is 0.9, which means 90% of system CPU resource will be used by resource group. The left 10% will be for kernel process and GPDB system process. If you are running other workload on GPDB cluster, please consider to set lower value for this GUC. 

#### 6. Manage Memory
We introduced two new properties in resource group to ensure both high memory utilization and fair memory usage of all queries in the same group. MEMORY_SPILL_RATIO is a memory usage threshold for any of memory intensive operators to start spilling to files. MEMORY_SHARED_QUOTA allocates shared memory percentage so that all queries in the group can request as need if available. 

The GUC gp_resource_group_memory_limit is used to limit how many percentage of system total memory will be managed by resource group. The default value is 0.9.

For example, a segment node has 30G physical memory and 8G SWAP space with overcommit ratio 50, then the system total memory will be:
```
total_memory = total_RAM * overcommit_ratio/100 + total_Swap = 30*0.5 + 8 = 23G
```
With default GUC gp_resource_group_memory_limit 0.9 and suppose that there are 4 segments on this node, the total memory for a segment will be: 
```
total_segment_memory = total_memory * gp_resource_group_memory_limit/segment_count = 23*0.9/4 = 5.2G 
```

If your resource group rg1 has the following definition:
```
create resource group rg1 with (concurrency=5, cpu_rate_limit=20, memory_limit=30, memory_shared_quota=20, memory_spill_ratio=30);
```
resource group rg1 will have the following memory allocation on each segment:
```
resource_group_memory_per_segment = total_segment_memory*memory_limit/100 = 5.2*30/100 = 1.56G
``` 
For every transaction in this group, memory limit will include two parts:
1) **Fixed memory quota:**
Fixed memory quota will be allocated to this transaction dedicatedly, guaranteed and cannot be used by any other transactions. This part will be 
```
transaction_fixed_memory_per_segment = resource_group_memory_per_segment * (100-memory_shared_quota)/(100*concurrency) 
                                     = 1.56 * (100 - 20)/ (100*5)
                                     ~= 250M
```
2) **Shared memory quota:**
Shared memory quota will be shared by all running transactions in this group, and first come first serve if available. This part of memory cannot be guaranteed to specific transactions in this group.  
```
transaction_shared_memory_per_segment = resource_group_memory_per_segment * memory_shared_quota)/100
                                      = 1.56 * 20/ 100
                                      ~= 300M
```

So in theory, the maximum memory for a transaction on one segment will be:
```
transaction_memory_per_segment = transaction_fixed_memory_per_segment + transaction_shared_memory_per_segment
                               = 250+300 
                               = 550M. 
```

For any new transaction, GPDB allocates some initial memory quota according to memory_spill_ratio:
```
transaction_initial_quota_per_segment = (resource_group_memory_per_segment * MEMORY_SPILL_RATIO)/(100*concurrency)
                                      = (1.56 * 30)/(100*5) 
                                      ~= 94M
```
The 94M initial memory quota will be used by all of memory intensive and non-intensive operators in a query statement. GPDB might have different memory allocation algorithm to these operators according to the GUC setting gp_resgroup_memory_policy (auto or eager_free, this GUC and its values keep the similar semantic meaning and logic as resource queue). Once memory usage of a memory intensive operator reaches its quota limit, this operator will start to spill to files. After the operators start to spill file, the query memory usage might keep increasing. That is why transaction_initial_quota_per_segment is smaller than transaction_fixed_memory_per_segment.

When query keeps requesting memory until transaction_fixed_memory_per_segment limit is hit, all the memory requests should be satisfied as this fixed part of memory is reserved for this query. If the query still needs more memory,  GPDB will check if there are available shared memory in this group. If there are available shared memory, the request will be successful and the query can continue to run. Otherwise, the request will fail and query will also fail immediately. 

With memory management design as described above, resource group is trying to keep memory resource isolation between resource groups, and between queries in the same group. 

Here are some practice suggestions:
1) **Be caution to set memory_shared_quota to close to 100:** 
This will cause fixed memory part almost 0 and transaction_initial_quota_per_segment might be too small to run most of the queries. 
2) **Be caution to set memory_spill_ratio to very large value:**
This will cause large transaction_initial_quota_per_segment and many queries might use too much memory, run out of its slot memory limit, or resource group memory limit, and eventually fail. 
3) **Tune memory_shared_quota:** 
Please consider the workload for your resource group when set memory_shared_quota. If almost all queries will require similar memory size, memory_shared_quota could be as small as 0. If your resource group will support mixed workload with small memory queries and large memory queries, you can set memory_shared_quota to relatively large value so that small memory queries can run with fixed part memory only, while large memory queries can use both fixed part and shared part. 

In case that some specific queries need more memory, you can even set a larger MEMORY_SPILL_RATIO in your session so that this GUC can only apply for the following queries: 
```
set MEMORY_SPILL_RATIO=60
```
Please keep in mind that this session GUC will only help to allocate large transaction_initial_quota_per_segment, your single query in single transaction cannot use more than transaction_memory_per_segment limit yet.

If you want to see memory usage in all groups, please execute:
```
tom=# select rsgname, groupid, memory_usage from gp_toolkit.gp_resgroup_status;
    rsgname    | groupid |       memory_usage       
---------------+---------+--------------------------
 default_group |    6437 | {"-1":0, "0":0, "1":0}
 admin_group   |    6438 | {"-1":1, "0":1, "1":1}
 rg1           |   16408 | {"-1":2, "0":46, "1":47}
 rg2           |   16435 | {"-1":0, "0":0, "1":0}
 rg3           |   49793 | {"-1":0, "0":0, "1":0}
```
The memory output is a json string with segment id as key. for example, for resource group rg1, segment 0 memory usage is 46M now. 

#### 7. Drop resource group
Before you drop a resource group, there should not be a running queries in this group and there is no user assigned to this group:

You can alter a user to use default group or assign to a new group:
```
alter role tom resource group none;
alter role tom resource group rg2;
```

And then drop the resource group by:
```
drop resource group rg1;
```
### Known issues and limitations
#### 1. Cannot run two instances of GPDB on the same cluster with resource group enabled
we didn't create separate cgroup control files per instance now. Two instances will share the same cgroups control files. We will improve it later.
#### 2. Kernel version requirements
we found that panic might happen on some kernel versions, e.g. 3.10.0-327.28.2.el7.x86_64 (the default in RHEL 7.2). The latest release of RHEL 7.x series is 7.3, which uses kernel 3.10.0-514 by default and can't reproduce the issue. we recommend you use the latest version of your Linux distribution. 

Also some performance problems were seen in old kernels. e.g. we see that concurrent creation or dropping of resource group is a little slow in kernel 2.6.32-642.el6, while the problem is not reproducible in kernel 2.6.32-696.6.3.el6. 