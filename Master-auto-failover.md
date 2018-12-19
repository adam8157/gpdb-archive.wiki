
# Background
Greenplum has already implemented segments high availability by FTS. It is a backend process of master which will probe each primary periodically to get the status of each primary-mirror pair. If it detects that primary is down, it will promote the mirror to primary to ensure the cluster is still available. These steps can be done by FTS automatically. Though the master also has its backup, standby master, manual intervention is needed to promote the standby master when master is down.
# Goal
Master auto failover, standby can be promoted automatically after master is down. No brain-split, no inconsistency. 
# Approach
Same as FTS, we introduce a Master Prober, it is a backend process of one segment and will probe master periodically to get the status of master-standby pair, and will promote standby if master is down. We will use the same code with FTS.

The master prober is first initialized on primary of seg0 when the cluster is created. If the host of master prober is down, FTS will elect a new master prober on one of other alive primaries.

As there is only one Master Prober and FTS process, so we can't deal with any double-failure scenarios.
## Scenarios we can deal with
 - Master is down, standby is alive
	> The system will work after standby has been promoted by Master Prober. 
 - Standby is down, master is alive
	> As master serves all requests, standby down has no effect to cluster.
## Scenarios we can't deal with
 - Master and standby down
	> There is no available master.
 - Master and Master Prober down
	> So there is no master prober to promote standby and there is no FTS to elect a new master prober.
 - Standby and Master Prober down
	> As master will be blocked and wait for master prober to sync it off, so we can’t deal with this scenario.
# Architecture
![Architecture](images/master_autofailover/architecture.png)

# How does FTS work?
As FTS has already implemented the logic of probing, promoting segments which we can reuse it in master auto failover. So firstly, we will introduce how FTS works.

FTS is a backend process of master, it is maintained by master and will be restarted if it is down. The main logic of FTS is FTS loop, it is a infinite loop. FTS process will do probe periodically in FTS loop: connect to primaries, send request, receive response, process response. If it finishes the work of all primary-mirror pairs then sleep to wait for next.

The segments metas are saved in gp_segment_configuration, so FTS get them from this catalog and maintain it synchronized with the status of segments.

FTS use state graph to probe each primary-mirror pair independently. Below is the state graph describing the segment state and state transition of every FTS loop operation. FTS will probe every segment beginning with the initial state **probe**, then transfer to **processed** as the end of state. FTS will finish this loop if all the segments reach the state processed.

![FTS_state_graph](images/master_autofailover/FTS_state_graph.png)

These states can be divided into three groups: probe, promote, sync_off. Each group contains four states: operation(probe/sync_off/promote), success, fail, retry_wait. FTS will send a libpq request to one segment at each operation state. Then state will transfer to success or fail. Success means the operation get the result from the segment. Fail means the operation can’t get the result. Segment service down, fail to response immediately or something wrong with the network will lead to fail. If the state transferred to fail, it will transfer to retry and redo operation at most gp_fts_probe_retries times.
## Usual state transition(regardless of retrying)
 - Primary-Mirror are running well
	 - Probe->Probe_Success->Processed

![state_transition_1](images/master_autofailover/state_transition_1.png)

 - Mirror down
	 - Probe->Probe_Success->Sync_off->Sync_off_Success->Processed

![state_transition_2](images/master_autofailover/state_transition_2.png)

 - Primary down (not master prober)
	 - Probe->Probe_fail->Promote->Promote_Success->Processed

![state_transition_3](images/master_autofailover/state_transition_3.png)

 - Primary down (master prober)
	 - Probe->Probe_fail->Promote->Promote_Success->Start Master Prober>Start_Success->Processed

![state_transition_4](images/master_autofailover/state_transition_4.png)

## Special treatment
 - Probe may fail due to primary is under recovery mode, in this case FTS will not promote mirror.
 - If mirror disconnected period is less than gp_fts_mark_mirror_down_grace_period, FTS will not do sync_off.
## Stability guarantee
FTS process may crashed at any time, it may do a partial operation. To avoid unrecoverable status and do not skip key operation, we will update catalog first then do the operation.

- FTS crashes before catalog updated
	- FTS will re-get the segment status in next loop after recovery and do the right operation
- FTS crashes after catalog updated
	- Primary down, catalog primary to mirror, mirror to primary and status have been updated
		- In this case, FTS didn’t promote mirror. It will probe the new primary in next loop after recovery and get the result that primary is a mirror, so it will promote it. That’s why Probe_Success->Promote state transition is needed.

	- Mirror down, catalog status and mode have been updated
		- In this case, FTS didn’t sync off the primary. It will probe the primary in next loop after recovery and get the result that mirror is down and sync is enabled, so it will do sync off.
	- Master prober down, new master prober has been marked in catalog
		- In this case, FTS didn’t start the new master prober. It will probe the new master prober in next loop after recovery and get the result that the segment is not a master prober, so it will start it. That’s why response param MasterProberStarted is needed.
# Diffenrence between FTS and master prober
- FTS maintain segments metas in gp_segment_configuration on master, it contains the meta of all segments including master and standby. Master prober also maintains master-standby metas in gp_segment_configuration, but only on master prober segment, and no meta of other segments in it.
- FTS has two more operations
	- Start master prober
		- Triger the segment to run master prober backend process and start the master-standby probing loop. This request contains the meta of master-standby which the prober will save and maintain in gp_segment_configuration.
	- New master prober
		- Notify the standby that master prober has changed when FTS elect a new master prober after the old is down, so the standby will refuse a promote request from a fake prober.
# FAQ
**Q: How to prevent brain-split?**

A: Brain split is that standby and master are both running and accepting read-write requests at the same time.
If master is running, standby is either down or the slave of master. If the standby has been promoted but the master is running, the master will get it immediately for the walrep is lost, so it will be blocked until the master prober sync it off. As standby has been promoted to master, the master prober won’t sync the old master off. So master and standby won’t act as master at the same time.

**Q: How to prevent inconsistency?**

A: Inconsistency is that standby has been promoted but it is consistent with master.
Set synchronous_standby_names to ‘*’ is must in production environment. As the walrep is synchronous, if walrep is lost, the master will be blocked until master prober sync it off. So master prober will get the information before promotion the standby. If the standby is out-of-sync, it won’t be promoted when master is down.

**Q: How to elect a new master prober?**

A: We simply choose the next segment.

**Q: GUC synchronous_standby_names?**

A: The GUC synchronous_standby_names must be set to ‘*’ in production environment on master and primaries. If the value is ‘*’, the transaction on primary or master will be blocked if mirror or standby is out of sync. This GUC will also be controlled by FTS and Master Prober. If FTS gets that mirror is down, it will sync off the primary by set it to ‘’. If mirror is alive again and in sync of primary, FTS will set it to ‘*’ again. So manual intervention of this GUC is needless.

**Q: GUC changes?**

A: We introduce a new GUC gp_enable_master_autofailover, master auto failover will work if you turn it on.

**Q: catalog changes?**

A: We add a new boolean column master_prober in gp_segment_configuration to indicate whether the segment is master prober.

**Q: Manual intervention?**

A: Manual intervention is still needed in case of double failure, so gpactivatestandby won’t be discarded.

# TODO
- Client auto switching server
	- As master will do auto failover, after standby has been promoted, the client should detect the old master is down and connects to the new master
- Utilities and components
	- Catalog has changed, so upgrade, pg_dump/restore should be verified
	- Can gpstart/gpstop work well with master prober, the closing order of FTS and master prober when shuting down the cluster
	- gprecoverseg for master
	- How to cooperate master prober with gpactivatestandy and gpinitstandby
- Corner test cases