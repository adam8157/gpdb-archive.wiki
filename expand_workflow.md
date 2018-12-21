## Scenario
GPDB6 instance with 4 segments on 2 segment nodes.  It has only one database and the following tables:
* T1: randomly distributed,
* T2: hash distributed, heap
* T3: hash distributed, AO, partition
* T4: replicated

Now DBA wants to add two more segment nodes and expand it to total 8 segments.  How to do and what happens in the cluster? 

## Expand the cluster
As shared in the official document of [Expand a cluster](https://gpdb.docs.pivotal.io/5140/admin_guide/expand/expand-main.html) , there are overall 4 important phases: 
### 1. **[Preparing and Adding Nodes](https://gpdb.docs.pivotal.io/5140/admin_guide/expand/expand-nodes.html)**
In this phase, DBA needs to install Greenplum binaries, create gpadmin os user on new hosts,  exchange ssh key, and also run some validation tests. After this phase, the new nodes are ready for integration.

GP 6 is the same as GP 5 in this phase.
### 2. **[Initializing New Segments](https://gpdb.docs.pivotal.io/5140/admin_guide/expand/expand-initialize.html)**
DBA needs to create an input file for expansion. The input file can be created interactively with the following command: 
```
> gpexpand -D gpadmin
```
You will be asked about the hosts and segment count, here are sample inputs:
```
# hosts to add 2
# segments to add 4
```

Then DBA will run the following command to initialize the segments and add the segments to cluster:
```
> gpexpand -i input_file -D db1
```
While the command is running, the following events will happen on master, old segments (segments 0-3), and new segments.(segments 4-7):

![segment_initialization](https://github.com/gaos1/images/blob/master/segment_initialization.png?raw=true)

In the above steps, 1 and 6-9 are new in GP 6, and all else are the same as GP 5. 

More notes on step 7 above: We have a version number for gp_segment_configuration in shared memory. When QD visits gp_segment_configuratioin, it will first compare its local cache version number to shared memory version. If there is a difference, it will update its local cache for both the version and gp_segment_configuration, so that new queries and transactions can use the latest segments. 

More notes on step 9 above: GP 5 only puts hash distributed table in gpexpand.status_detail so GP 5 only expands hash distributed table. GP 6 will put random and also replicated table to gpexpand.status_detail. For random tables, we will only need to update numsegments for them and don't need to redistribute data.  For partition table, we will only have one record of parent partition in this table in GP 6. So given our example, we will have the following records: 
```
T1
T2
T3
T4
```
### 3. **[Redistributing Tables](https://gpdb.docs.pivotal.io/5140/admin_guide/expand/expand-redistribute.html)**
#### 3.1 Ranking Tables for Redistribution 
At this moment, DBA has chance to adjust tables' rank values in the expansion schema gpexpand.status_detail to prioritize heavily-used tables and minimize performance impact. e.g.
```
UPDATE gpexpand.status_detail SET rank=10;
UPDATE gpexpand.status_detail SET rank=1 WHERE fq_name = 'public.T1';
UPDATE gpexpand.status_detail SET rank=2 WHERE fq_name = 'public.T2';
```

When table redistribution in 3.2 section begins, T1 is redistributed first, followed by T2 and all other tables in_gpexpand.status_detail. 

#### 3.2 Redistributing Tables Using gpexpand
Now DBA can run gpexpand to redistribute tables and can also use the -d or -e option to define the expansion session time period. For example, to run the utility for up to 60 consecutive hours:
```
gpexpand -d 60:00:00
```
While the command is running, gpexpand is just like a GPDB client and will have the following interactive with GPDB:

![gpexpand worker](https://github.com/gaos1/images/blob/master/gpexpand_worker.png?raw=true)

All steps above are the same in GP5 and GP6 except a minor redistribution statement difference in step 4. 

For each table redistribution statement in step 4 above,  the following events will happen on master, old segments (segments 0-3), and new segments(segments 4-7):

![expand table](https://github.com/gaos1/images/blob/master/expand%20table.png?raw=true)

More notes on step 3: in the current code base, we use a hard-coded moving tuple count or percentage to decide if we use reshuffle. We will improve it to use a configurable GUC based on our performance testing results. 

Step 3  and 4 are difference in GP 6 as we have two method to redistribute the table. For details how reshuffle works for different table types, please refer to the PR [gpexpand readme](https://github.com/greenplum-db/gpdb/blob/47d144fb79ae827d6711773ea812405f9facea6f/gpMgmt/bin/README.gpexpand.md).


### 4. **[Removing the Expansion Schema](https://gpdb.docs.pivotal.io/5140/admin_guide/expand/expand-rm-schema.html)**
To clean up after expanding the Greenplum cluster, DBA needs to remove the expansion schema with the following command:
```
gpexpand -c
```
This is the same in GP5 and GP6. 