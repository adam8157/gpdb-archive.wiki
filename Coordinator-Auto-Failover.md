## Background
From Greenplum 7, we rename master to coordinator, so coordinator is the same to the master before GPDB 7. Each primary or coordinator could have its backup instance, it's called **mirror** for the primary or **standby** for coordinator. Greenplum can tolerate the failure of one instance in each segment if the cluster is configured with mirrors. If the primary is down, the coordinator will automatically promote the mirror to be the new primary for the segment. However, we can't automatically promote the standby to the new active coordinator. In the following sections, we assume the cluster is always configured with mirrors/standby.

## Design Goal
* When the coordinator or its network is not healthy, the standby can be promoted as the new active coordinator to provide service.
* Data consistency is a strong requirement. It must be guaranteed.
* The inactive coordinator can rejoin the cluster and automatically demoted to a new standby.
* We can force to switch the roles between the coordinator and standby when they are both healthy.
* Bringing up the down instance automatically is a plus. [stage2]
* The monitor extends to a distributed role for high availability. [stage2]
* Route new query traffic to the active coordinator. NOT A DESIGN GOAL in this page. See ##

## Architecture

![coordinator_down_no_autofailover](images/CAF-arch.png?raw=true)
Picture 1.

There are 3 roles in this architecture: **Monitor**, **Coordinator** and **Standby**. The monitor manages the roles of the coordinator and standby and promotes the standby to a new active coordinator when some conditions are met. The proxy is the access point for the client to access the database cluster, it provides the correct address of the currently active coordinator. The proxy may be a new node outside the cluster or the monitor. However, this chapter will not cover any further details of the proxy. We’ll focus on the coordinator auto failover and the dynamic state changes among the 3 roles.

Note: The `con3` between the coordinator and standby is the replication connection. 

## The Monitor
The monitor is the management role in MAF. It maintains the roles and status of the pair of the coordinator and standby. Only the monitor can determine whether the standby or coordinator will change its role. It means the standby will promote to the new coordinator only if the promotion is confirmed by the monitor. In this document, we don’t care whether the monitor records the info locally or remotely. The monitor is separated from any postgres instance. We also don’t care whether the monitor is a single process or distributed processes, we may enhance that in the next stage.

In normal running, the monitor periodically probes both the coordinator and standby, and the coordinator/standby sends back its current role and the state of the replication. Additionally, the coordinator also reports its connectivity to the primaries, see section [Connection between the coordinator and primaries](#Connection between the coordinator and primaries).

## Network Partition
There are 3 connections among the 3 roles, see con1, con2 and con3 in the Picture 1. We divide the connectivity into 8 cases.


|Case ID | Connection is healthy | Cluster is available | Who provides service |
---------|-----------------------|----------------------|-----------------------
| 0 | None | X | both of the coordinator and standby can’t provide service(write) |
| 1 | con1 | O | Coordinator |
| 2 | con2 | O | Coordinator stops, Standby is promoted |
| 3 | con3 | O | Coordinator |
| 4 | con1,con2 | O | Coordinator |
| 5 | con2,con3 | O | Coordinator |
| 6 | con3,con1 | O | Coordinator |
| 7 | con1,con2,con3 | O | Coordinator|
Table 1. Connectivity among 3 roles

In the following sections, we’ll discuss the details of what the 3 roles will do. To describe things clearly, I’ll use coordinator0 to specify the active coordinator node in the first generation, standby0 to specify the active standby node in the first generation corresponding to coordinator0. Coordinator1 means the coordinator node in the second generation promoted from standby0 and standby1 means the coordinator0 acts as a new standby in the second generation when we bring it up. See Picture 2.

![coordinator_down_no_autofailover](images/coordinator-standby-generation.png?raw=true)

Picture 2. 

### Case 0
The monitor can’t connect to any of the coordinator and standby, and there is no replication connection between the coordinator and standby. Neither coordinator nor standby can be active coordinator to provide service.

 It’s possible that the roles of both the coordinator0 and standby0 are changed to coordinator. It happens when the standby0 was promoted to coordinator1 and coordinator0 keeps its role, because the coordinator0 can’t receive the messages from the monitor to demote its role.
Transmission: 
When the 2 instances are a pair of coordinator and standby, once the replication connection is established, the coordinator can provide service.
When the 2 instances are both coordinator(coordinator0 and coordinator1), the replication will never be established without the monitor. Before promotion, the monitor has already recorded the promotion process. So, the coordinator1 will provide the service after it was confirmed by the monitor, and the coordinator0 will be demoted to standby1.
### Case 1
Only the connection between the coordinator and the monitor is healthy. The coordinator will continue to provide the service after its role is confirmed by the monitor. In this case, the coordinator tells the monitor replication is lost. So, the monitor records that the pair of the coordinator and standby is not in sync, or the standby is catching up. The coordinator will turn `SYNC_REP` off requested by the monitor, so, it's able to provide service without blocking. 

### Case 2
This is the case where auto failover happens. The monitor can only connect to the standby, and the standby tells the monitor that the replication is lost. See promotion details in [Promotion](#Promotion)

### Case 3
This case probably means that the monitor is down, or there is a network partition between the monitor and the pair of the coordinator and standby. It’s safe to run the cluster.

### Case 4
The monitor can connect both the coordinator and standby. This case is a super-set of case 1. Both the coordinator and standby are active. From the view of the monitor, the coordinator tells the monitor that the replication connection is lost, then the monitor sends the message `SYNC_REP_OFF` to the coordinator if necessary.

### Case 5
This case is similar to case 2 from the monitor’s view. If the standby reports that the replication connection is healthy, the monitor will not promote the standby. Otherwise, it becomes case 2.

### Case 6
This case is the super-set of case 1 & 3.

### Case 7
Everything is well.

### Connection between the coordinator and primaries
Most of the queries need to have interconnect between the coordinator and primaries. It’s possible that the coordinator can’t connect to the segX, but the standby is able to connect to segX. It may be better to promote the standby0 to coordinator1. But the monitor can’t detect the connectivity between the coordinator and primaries. A solution is that the coordinator reports to the monitor how many primaries the coordinator can’t establish to. So the monitor knows the connection health of the coordinator, and takes it into consideration whether to promote the standby0.
In the next stage, the monitor may also probe the pairs of segments, to retire the existing FTS. The monitor knows the connection health to the primaries, but it may get the different result as the coordinator. The coordinator still needs to report its connection health with the primaries to the monitor.
## Promotion
We'll discuss the details how we promote standby0 to coordinator1.
### Conditions
When the cluster becomes case 2, the monitor begins to decide whether to promote the standby0. There are several conditions from the view of the monitor that must be met to promote the standby0:

1. The monitor can only connect to the standby.
* The standby reports to the monitor that it can't connect to the coordinator(i.e. the replication is lost).
* The coordinator0 has reported that standby0 has caught up the WAL stream with the coordinator0.

The second condition distinguishes case 2 from case 5. If the replication is still healthy, we’d better not promote the standby0. When the coordinator0 is really down, the bad replication should be detected quickly by standby0.

The monitor must record the promotion reliably, so it’s able to handle coordinator0 and coordinator1 correctly. Once the promotion conditions are met, the monitor starts to promote standby. Picture 3 shows we have two phases to promote standby0 to coordinator1.

![Two-Phase-Promote](images/Two-Phase-Promote.png)

Picture 3. Two-Phase-Promote

### Two Phase Promote
We use two phase promote to promote the standby in either side.

1. The monitor prepares promotion. It records the message(`PROMOTE_BEGIN`) and sends the message to the standby0.
* The standby receives the message and starts preparation
* After the standby successfully finished preparation for promote, it sends the message(`PROMOTE_PREPARED`) to the monitor.
* When the monitor receives `PROMOTE_PREPARED` from standby, it records that
	*  The pair of coordinator and standby is not in sync.
	*  The role of standby0 becomes coordinator1.
	*  The role of coordinator0 becomes standby1.
	*  The promotion is complete(`PROMOTE_END`).
* Finally, the monitor sends the message(`PROMOTE_END`) to standby. The promotion is finished on the monitor side.
* The standby0/coordinator1 receives the message(`PROMOTE_END`), and turns sync-rep off. So, the coordinator1 can commit transactions

### Preparation on standby
Before switching to coordinator1, standby0 has several jobs to do.

1. Stops retrying to establish the replication connection and disconnects the current valid replication if exists.
* Flushes the received WAL records.(May be unnecessary, because all acked WAL records have been flushed to disk)
* Turns sync-rep on.
* Promotes itself and finishes local recovery. (coordinator1 could handle 1-phase-commit?)
* Notifies all primaries that "Hi, I'm the new coordinator".

The last step resolves the issue discussed in [gpdb-dev](https://groups.google.com/a/greenplum.org/g/gpdb-dev/c/CHNFp_yeX1M/m/q-jFYTI_CwAJ). When there are some backends on primaries associate to coordinator0, theses backends should be terminated before coordinator1 handles queries or starts FTS/GDD.

Before the monitor sends out the message(`PROMOTE_END`), the pair of coordinator and standby is still in sync. The monitor can abort the promotion before logging `PROMOTE_END`. So, if the promotion fails and coordinator0 is up, the monitor is able to choose coordinator0 to be the active coordinator again, making the cluster available.

### Coordinator0 in promotion
After promotion, there could be 2 coordinators in the cluster, coordinator0 and coordinator1. There is no guarantee to kill coordinator0. Since the coordinator turns sync-rep on, the query result will be not sent back to the client if the query is write operation.

From the view of the coordinator0, coordinator0 is alive, but it is not aware of prommotion. When the coordinator0 detects that both the replication connection and the connection to the monitor are lost, then

1. The role of coordinator is undetermined.
* Coordinator0 immediately closes all the session connections.
* Coordinator0 refuses to accept any queries including SELECT clause.
* Coordinator0 is disabled to start new connections to the primary.

The coordinator0 could kill itself, be waiting for network recovery or to be demoted later. See more details in the startup section.

## Startup
### Role
The coordinator and standby saves its role locally, and they will start as their saved roles. Since promotion always happens before demotion, there can’t be 2 standbys in a pair at any time, i.e. standby0 and standby1. When the instance starts as the coordinator, its role must be confirmed before connecting to the primaries. If not, coordinator0 may run dtx-recovery to abort prepared transactions used by coordinator1.

 it can’t provide any database services before the replication connection is established or its role is confirmed by the monitor. There are 4 cases we’ll discuss below.
### Coordinator & Standby
(case 4, 7)
The two instances are a pair of coordinator and standby. When the replication connection is established, their roles are also confirmed by each other.
The monitor checks:
If the standby is the instance being promoted, i.e. the monitor logged `PROMOTE_BEGIN` for the standby instance, the monitor logs `PROMOTE_ABORT`. This means the standby0 failed to be promoted to coordinator1.
Check the roles of the 2 instances, if the roles are `INIT_ROLE`(means the roles are not determined), the monitor updates the roles in configuration.

### Coordinator0 & Coordinator1
(case 4)
If the 2 instances consider them to be the coordinator, the replication can’t be established. The promotion must have been finished on the standby0 side. The monitor runs:
If the promotion is in progress, the monitor logs `PROMOTE_END` and chooses the coordinator1 as the active coordinator.
The monitor demotes the coordinator0 to standby1
The monitor sends the confirmation to the coordinator
### Coordinator
(case 1, 6)
When the monitor sees only one coordinator, it checks whether the instance matches the saved coordinator instance.

* If the promotion is in progress:
	* If the coordinator instance is the node being promoted, the monitor logs `PROMOTE_END` and confirms the coordinator role, and sends `SYNC_REP_OFF` to the coordinator.
	* If not, the monitor logs `PROMOTE_ABORT`, so the promotion failed. The current coordinator is chosen to be the active coordinator.
* Else if the coordinator matches the saved coordinator instance. The monitor confirms the coordinator role and sends `SYNC_REP_OFF` to the coordinator.
* Else, the coordinator should be demoted. So the monitor waits for the other node up.

### Standby
(case 2, 5)
It’s similar to the above case.

* If the promotion is in progress:
	* If the standby instance is the node being promoted, the monitor promotes the standby to coordinator1 again, following the steps in case 2 except logging `PROMOTE_BEGIN`. After the promotion completes, coordinator1 can serve queries.
	* Else, Assert(0). Impossible.
* Else if the pair of coordinator and standby is in sync, and the standby can’t connect to its coordinator, the monitor considers to run promotion steps in case 2.

### Startup Order
The startup order of the monitor does not matter. Any order should result in a well-working state in all cases.

### Sync Rep Off
Synchronizing replication to the standby is the key point to ensure data consistency in auto failover. In GPDB 5X, 6X, the coordinator can turn sync-rep off when the replication connection is lost. However, in our design, the coordinator has no right to turn sync-rep off. In case 2, if the coordinator0 is still running, turning sync-rep off is at a risk of split-brain. The coordinator0 may mistakenly accept a write operation. Similarly, the coordinator instance must turn sync-rep on before accepting queries, even if it’s off in local configuration. The coordinator can only turn sync-rep off when the monitor explicitly asks the coordinator to turn it off.

## Demotion
After standby0 promoted to coordinator1, coordinator0 should be demoted to standby1 when coordinator0 is up again. When the role declared by coordinator0 conflicts with the role recorded by monitor, the monitor starts to demote coordinator0 to standby1.


## Expose Cluster Status
In GPDB 5X, 6X, `gp_segment_configuration` is used to save the roles and other information of the cluster. It may have a problem with CAF, because the monitor maintains the true information of the cluster and the monitor should be able to access them.
## Management tools
The monitor should have at least the following commands.

* Start/Stop/Restart the monitor
* Set parameters to configure the monitor
* List the configuration of the monitor
* Add a pair of nodes monitored by the monitor
* Remove a pair of node from the monitor
* List the pairs of node and dump their current status
* A sub command is to show the entry point of the cluster
* Switch the roles of nodes in a pair if it’s safe enough

## In cloud
Since the cloud environment ensures that the data is reliable, it's reasonable to run GPDB mirrorless. We only need to monitor the compute node and bring it up when it is down. Most of the ideas in this document are not suitable.

## Open Questions
1. How to deploy the process stands by the coordinator/standby to communicate with monitor? Inside PG instance or separate from PG instance?
2. How to prevent coordinator0 connecting to the primaries when promotion happens?





