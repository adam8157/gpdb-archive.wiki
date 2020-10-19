## Background
In Greenplum, each primary or master could have its backup instance, it's called **mirror** for the primary or **standby** for master. Greenplum can tolerate the failure of one instance in each segment if the cluster is configured with mirrors. If the primary is down, the master will automatically promote the mirror to be the new primary for the segment. However, we can't automatically promote the standby to the new active master. In the following sections, we assume the cluster is always configured with mirrors/standby.

## Design Goal
* When the master or its network is not healthy, the standby can be promoted as the new active master to provide service.
* Data consistency is a strong requirement. It must be guaranteed.
* The inactive master can rejoin the cluster and automatically demoted to a new standby.
* We can force to switch the roles between the master and standby when they are both healthy.
* Bringing up the down instance automatically is a plus. [stage2]
* The monitor extends to a distributed role for high availability. [stage2]
* Route new query traffic to the active master. NOT A DESIGN GOAL in this page. See ##

## Architecture

![master_down_no_autofailover](images/MAF-arch.png?raw=true)
Picture 1.

There are 3 roles in this architecture: **Monitor**, **Master** and **Standby**. The monitor manages the roles of the master and standby and promotes the standby to a new active master when some conditions are met. The proxy is the access point for the client to access the database cluster, it provides the correct address of the currently active master. The proxy may be a new node outside the cluster or the monitor. However, this chapter will not cover any further details of the proxy. We’ll focus on the master auto failover and the dynamic state changes among the 3 roles.

Note: The `con3` between the master and standby is the replication connection. 

## The Monitor
The monitor is the management role in MAF. It maintains the roles and status of the pair of the master and standby. Only the monitor can determine whether the standby or master will change its role. It means the standby will promote to the new master only if the promotion is confirmed by the monitor. In this document, we don’t care whether the monitor records the info locally or remotely. The monitor is separated from any postgres instance. We also don’t care whether the monitor is a single process or distributed processes, we may enhance that in the next stage.

In normal running, the monitor periodically probes both the master and standby, and the master/standby sends back its current role and the state of the replication. Additionally, the master also reports its connectivity to the primaries, see section [Connection between the master and primaries](#Connection between the master and primaries).

## Network Partition
There are 3 connections among the 3 roles, see con1, con2 and con3 in the Picture 1. We divide the connectivity into 8 cases.


|Case ID | Connection is healthy | Cluster is available | Who provides service |
---------|-----------------------|----------------------|-----------------------
| 0 | None | X | both of the master and standby can’t provide service(write) |
| 1 | con1 | O | Master |
| 2 | con2 | O | Master stops, Standby is promoted |
| 3 | con3 | O | Master |
| 4 | con1,con2 | O | Master |
| 5 | con2,con3 | O | Master |
| 6 | con3,con1 | O | Master |
| 7 | con1,con2,con3 | O | Master|

Table 1. Connectivity among 3 roles

In the following sections, we’ll discuss the details of what the 3 roles will do. To describe things clearly, I’ll use master0 to specify the active master node in the first generation, standby0 to specify the active standby node in the first generation corresponding to master0. Master1 means the master node in the second generation promoted from standby0 and standby1 means the master0 acts as a new standby in the second generation when we bring it up. See Picture 2.

![master_down_no_autofailover](images/master-standby-generation.png?raw=true)

Picture 2. 

### Case 0
The monitor can’t connect to any of the master and standby, and there is no replication connection between the master and standby. Neither master nor standby can be active master to provide service.

 It’s possible that the roles of both the master0 and standby0 are changed to master. It happens when the standby0 was promoted to master1 and master0 keeps its role, because the master0 can’t receive the messages from the monitor to demote its role.
Transmission: 
When the 2 instances are a pair of master and standby, once the replication connection is established, the master can provide service.
When the 2 instances are both master(master0 and master1), the replication will never be established without the monitor. Before promotion, the monitor has already recorded the promotion process. So, the master1 will provide the service after it was confirmed by the monitor, and the master0 will be demoted to standby1.
### Case 1
Only the connection between the master and the monitor is healthy. The master will continue to provide the service after its role is confirmed by the monitor. In this case, the master tells the monitor replication is lost. So, the monitor records that the pair of the master and standby is not in sync, or the standby is catching up. The master will turn REP_SYNC off requested by the monitor, so, it's able to provide service without blocking. 

### Case 2
This is the case where auto failover happens. The monitor can only connect to the standby, and the standby tells the monitor that the replication is lost. See promotion details in [Promotion](#Promotion)

### Case 3
This case probably means that the monitor is down, or there is a network partition between the monitor and the pair of the master and standby. It’s safe to run the cluster.

### Case 4
The monitor can connect both the master and standby. This case is a super-set of case 1. Both the master and standby are active. From the view of the monitor, the master tells the monitor that the replication connection is lost, then the monitor sends the message SYNC_OFF to the master if necessary.

### Case 5
This case is similar to case 2 from the monitor’s view. If the standby reports that the replication connection is healthy, the monitor will not promote the standby. Otherwise, it becomes case 2.

### Case 6
This case is the super-set of case 1 & 3.

### Case 7
Everything is well.

### Connection between the master and primaries
Most of the queries need to have interconnect between the master and primaries. It’s possible that the master can’t connect to the segX, but the standby is able to connect to segX. It may be better to promote the standby0 to master1. But the monitor can’t detect the connectivity between the master and primaries. A solution is that the master reports to the monitor how many primaries the master can’t establish to. So the monitor knows the connection health of the master, and takes it into consideration whether to promote the standby0.
In the next stage, the monitor may also probe the pairs of segments, to retire the existing FTS. The monitor knows the connection health to the primaries, but it may get the different result as the master. The master still needs to report its connection health with the primaries to the monitor.
## Promotion
We'll discuss the details how we promote standby0 to master1.

When the cluster becomes case 2, the monitor begins to decide whether to promote the standby0. There are several conditions from the view of the monitor that must be met to promote the standby0:

1. The monitor can only connect to the standby.
* The standby reports to the monitor that it can't connect to the master(i.e. the replication is lost).
* The master0 has reported that standby0 has caught up the WAL stream with the master0.

The second condition distinguishes case 2 from case 5. If the replication is still healthy, we’d better not promote the standby0. When the master0 is really down, the bad replication should be detected quickly by standby0.
### how to promote
The monitor must record the promotion reliably, so it’s able to handle master0 and master1 correctly. Here are steps to promote standby.

1. The monitor records the promotion(PROMOTE\_BEGIN) and sends the message PROMOTE to the standby0.
* The standby0 receives the message and stops retrying to establish the replication connection and disconnects the current valid replication. It’s possible that the replication connection is established when the standby0 is going to be promoted.
* The standby0 flushes the received WAL records.
* The standby0 turns sync-rep on.
* The standby0 handles promotion and sends back the message(PREPARED) to the monitor. From now on, the standby0 becomes master1.
* The monitor records that the promotion is done(PROMOTE_END) and sends a message to master1 to turn sync-rep off. The monitor also has to mark the replication is not in-sync.
* The master1 turns sync-rep off. So, the WAL records needn't to be synchronized from master1 to standby1.

From step 1 to 6, the pair of master and standby is still in sync. When the master0 is up before step 6, the monitor could abort promotion and choose master0 as the active master again. 

Promotion basically has 2 phases to tolerate promoting failure:

* Prepare
* Complete

In prepare phase, the standby0 runs step 2, 3 and 4. Finally, the standby0 finishes local recovery and ready to be master1. Before the monitor sends the message(`PROMOTE_END`) to the master1, the monitor could safely choose the master0 to be the active master again if the promotion fails.

After step 6, the pair of master0 and master1 is not in sync from the monitor's view, even if they are actually in sync. Because the master1 may run step 7 and accept queries to write WAL records.

From the step 5 on, there could be 2 master in the cluster, master0 and master1. There is no guarantee to kill master0. Since the master turns sync-rep on, the query result will be not sent back to the client if the query is write operation.

From the view of the master0, when the master0 detects that both the replication connection and the connection to the monitor are lost, it immediately closes all the session connections and refuses to accept any queries including SELECT clause. The master0 could kill itself, be waiting for network recovery or to be demoted. See more details in the startup section.

## Startup
### Role
The master and standby saves its role locally, and they will start as their saved roles. Since master1 does always appear before standby1, so it can’t happen there are 2 standby in a pair, i.e. standby0 and standby1. When the instance starts as the master, it can’t provide any database services before the replication connection is established or its role is confirmed by the monitor. There are 4 cases we’ll discuss below.
### Master & Standby
(case 4, 7)
The two instances are a pair of master and standby. When the replication connection is established, their roles are also confirmed, even if the roles conflict with the records in monitor. 
The monitor checks:
If the standby is the instance being promoted, i.e. the monitor logged PROMOTE_BEGIN for the standby instance, the monitor logs PROMOTE_ABORT. This means the standby0 failed to be promoted to master1.
Check the roles of the 2 instances, if the roles are INIT_ROLE(means the roles are not determined), the monitor updates the roles in configuration.

### Master0 & Master1
(case 4)
If the 2 instances consider them to be the master, the replication can’t be established. The promotion must have been finished on the standby0 side. The monitor runs:
If the promotion is in progress, the monitor logs PROMOTE_END and chooses the master1 as the active master.
The monitor demotes the master0 to standby1
The monitor sends the confirmation to the master
### Master
(case 1, 6)
When the monitor sees only one master, it checks whether the instance matches the saved master instance. 
If the promotion is in progress
If the master instance is the node being promoted, the monitor logs PROMOTE_END and confirms the master role, and sends SYN_OFF to the master.
If not, the monitor logs PROMOTE_ABORT, so the promotion failed. The current master is chosen to be the active master
Else if the master matches the saved master instance
The monitor confirms the master role and sends SYNC_OFF to the master.
Else, the master should be demoted. So the monitor waits for the other node up.
### Standby
(case 2, 5)
It’s similar to the above case. If the standby instance is the recorded master instance in promotion, the monitor promotes the standby to master1, which infers confirmation of the master role. So, the master1 is able to provide the service.
If the promotion is in progress
If the standby instance is the node being promoted, the monitor promotes the standby, following the steps in case 2 except logging PROMOTE_BEGIN
Else, Assert(0). Impossible.
Else if the pair of master and standby is in sync, and the standby can’t connect to its master, running the promotion steps in case 2.
### Startup Order
The startup order of the monitor does not matter. Any order should result in a well-working state in all cases.

### Sync Rep Off
Synchronizing replication to the standby is the key point to ensure data consistency in auto failover. In GPDB 5X, 6X, the master can turn sync-rep off when the replication connection is lost. However, in our design, the master has no right to turn sync-rep off. In case 2, if the master0 is still running, turning sync-rep off is at a risk of split-brain. The master0 may mistakenly accept a write operation. Similarly, the master instance must turn sync-rep on before accepting queries, even if it’s off in local configuration. The master can only turn sync-rep off when the monitor explicitly asks the master to turn it off.

## Expose Cluster Status
In GPDB 5X, 6X, gp_segment_configuration is used to save the roles and other information of the cluster. It may have a problem with MAF, because the monitor maintains the true information of the cluster and the monitor should be able to access them.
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






