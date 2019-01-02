In this doc, we will explain how Greenplum handle each of the following scenarios with or without master auto failover feature in details, and what DBA can do for next step. 

In GP 6, we will have a new GUC **gp_enable_master_autofaailover** to enable/disable master auto failover.  When the GUC is enabled,  a master probe process will run on one segment and detect if master is down. Once master is down, the probe will promote standby to become new master. By default, it is running on segment 0. 

There will also be a new GUC **synchronous_standby_names** in GP 6. When the GUC is set to empty on master,  master will always continue its execution,  similar as GP 5. When the GUC is set to ```*``` (or host names), master will block all of write transactions when it lost its standby.  In this case master doesn't perform any operation which is not getting synced to standby. When gp_enable_master_autofailover is enabled,  synchronous_standby_names will be set to ```*``` initially and managed by auto failover automatically. The GUC is also used by primary-mirror and the usage there is managed by FTS fully and automatically. This doc will focus on its usage on master-standby.  

## 1. Single failure 
Master auto failover can handle all single failure when one of master, standby and master probe segment is down. So you can see different steps with or without auto failover for the following scenarios.
### 1.1. Master is down, standby and master probe are alive
Without auto failover,  the cluster is unaccessible until DBA completed gpactivatestandby as shown below, no matter what synchronous_standby_names is :

![master_down_no_autofailover](https://github.com/gaos1/images/blob/master/seq1.1.png?raw=true)

With auto failover,  the overall workflow is almost the same except step 3, where master probe will automatically activate standby. 

![master_down_with_autofailover](https://github.com/gaos1/images/blob/master/seq1.1-2.png?raw=true)

After stanby becomes new master and DBA fixed the issues on old master, DBA might want to do these for next step:
* (1) startup old master as  standby
With current master code base, DBA needs to run gpinitstandby to do this.  As shown in [gpdb-dev thread discussion](https://groups.google.com/a/greenplum.org/forum/#!msg/gpdb-dev/a6RB3aJBOxc/4JKH7PAYFAAJ), we might enhance gprecoverseg (or rename it to gprecover) to make it do this and deprecated gpinitstandby. (Open Question 1) 
* (2) switch old master to master again
What utilities can DBA run  to do this, also use similar "gprecover -r" as primary-mirror? (Open Question 2)
### 1.2. Standby is down, master and master probe are alive
Without auto failover and synchronous_standby_names is empty,  the cluster is running as usual. 

Without auto failover and synchronous_standby_names is ```*```, the cluster will still be available and only block write transaction until DBA unblocked it as shown below: 

![standby_down_no_autofailover](https://github.com/gaos1/images/blob/master/seq1.2.png?raw=true)


with auto failover, master probe will save the standby out-of-sync info in its segment catalog and unblock write, as shown below: 

![standby_down_with_autofailover](https://github.com/gaos1/images/blob/master/seq1.2-2.png?raw=true)

After DBA fixed the error that caused the standby down, what can they do to startup the standby again,  also gprecover? (Open Question 3)
### 1.3. master probe segment is down, master and standby are alive
master probe is specific to auto failover, so we only need to see what happens with auto failover enabled. In summary, GP will automatically assign a new active segment to take the master probe role. 

![master_probe_down](https://github.com/gaos1/images/blob/master/seq1.3.png?raw=true)

## 2. Double failure 
For the following double failures,  DBA needs to take actions to resume or keep cluster accessible. 
### 2.1. Master and standby down
If master server can get up after the incident,  DBA can run gpstart to recover the cluster. If only standby server is up, DBA can run gpactivatestandby to promote standby as master.

![master_standby_down](https://github.com/gaos1/images/blob/master/seq2.1.png?raw=true)

If gpactivatestandby is not allowed to promote standby, DBA can run gpactivatestandby -f to forcefully promote standby with tolerance of potential inconsistent data.
### 2.2. Master and master probe down
If master probe segment can get up, DBA can follow the workflow in 2.1 to try to promote standby safely first. Otherwise, DBA has to run **gpactivatestandby -f** to forcefully promote standby with tolerance of potential inconsistent data.    
### 2.3. Standby and master probe down
* (1) DBA needs to connect to master probe segment in utility mode and mark out of sync, or create a **promote.deny** file in standby data directory.  The purpose is to prevent gpactivatestandby from running and causing data inconsistent after the following step 2 is executed. 
* (2) DBA can manually run gpconfig to set master synchronous_standby_names to empty so that the master can continue serve the cluster.  

If the above design looks good, we need to enhance gpactivatestandby for 2.1 - 2.3, perhaps some new utility for 2.3? (Open Question 4)