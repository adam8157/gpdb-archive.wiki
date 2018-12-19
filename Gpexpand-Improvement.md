 gpexpand is improved in Greenplum 6 to increase cluster availability, minimize tuple movements and decrease expand time. 	
 
  
### The problem in Greenplum 5 gpexpand
 * **cluster restart**	
 we need to restart cluster between segments expansion and table redistribution.  The period is short, but it is still a reboot and interrupt everything. 	
 * **re-shuffle a lot of tuples**	
 As we calculate the target segments by modulo and often change almost all tuples' target segments when add new segments, e.g. add 2 new segments to a 4 segments cluster.  There will be tuple movements from old segments to new segments, and also from some old segments to the other old segments. 	
 * **bad query performance during table redistribution:**	
 We change all tables to random at the beginning of the gpexpand.  Even though the cluster is up during table redistribution phase,  any queries involving multiple random/hash tables are bad because they need motion. 	
 * **low concurrency:**	
 we use a heap table gpexpand.status_detail to track the table expansion status and will update it during table redistribution. heap table update needs a table lock in Greenplum 5. Multiple concurrent expansion jobs on different tables need to wait for one another to get the table lock.  This issue is quite heavy if you have a lot of small tables. 	
 
  
### Key design consideration	 
 * **Dynamically add segments:** By refactoring  dispatch code, we are able to get the latest valid segment count and dispatch the segment count at the beginning of a transaction/statement,  so that we don't need a static count of segments and can avoid a cluster reboot.  And we also put a catalog update lock to prevent any further catalog change when catalog is copied from master to new segments, so that new segments can have a consistent catalog with old ones without a reboot. 
 * **Jump consistent hash:**  By introducing jump consistent hash, we are able to minimize the tuple movements from segments to segments. No matter how many new segments are added to a cluster,  there is only M/N tuple movements and only from old segments to new segments. (M is the count of new segments and N is the sum of old and new segments).	
 * **better query performance during table redistribution:**  By enhancing query planner and executor, we don't need to change all tables to random at the beginning. We are able to plan and execute a query on table joins even though the tables are distributed on different segment numbers.  e.g. two tables are not re-distributed yet and a join query on them will have the same good performance as before. 	
 *  **high concurrency:**  By introducing global deadlock detector and downgrading heap table lock for update and delete  to row lock in Greenplum 6, we are able to support higher concurrent expansion jobs to concurrently update gpexpand status table and accelerate the overall expansion.	
 
  For more design and implementation details, please refer to gpexpand readme in github. 	
 
  ### gpexpand same behaviors between Greenplum 5 and  6	
 Most of the content in Greenplum 5 official doc about [Expanding a Greenplum System](https://gpdb.docs.pivotal.io/5140/admin_guide/expand/expand-main.html) is still valid in Greenplum 6, specially the following points are not changed at all:	
 *  The overall 5 steps are the same,  including Planning Greenplum System Expansion, Preparing and Adding Nodes, Initializing New Segments, Redistributing Tables, and Removing the Expansion Schema.	
 * gpexpand utility interface and usage are the same. so end users will use the same familiar tools.	
 * gpexpand internal status schema and tables are the same. so end users can still modify the table gpexpand.status_detail to adjust every table rank, which will determine the table redistribution order. 	
 
  
  ### gpexpand different behaviors between Greenplum 5 and  6	
  Category  | Greenplum 6 | Greenplum 5 |	
 | ------------- | ------------- |------------- |	
 | tuple to segments hash  | jump consistent hash  | modulo |	
 | restart requirement  | No  | Yes, in the step of Initializing New Segments |	
 | change table to random | no for non-partition table; change partition table to random immediately when start re-distributing a table  | change all tables to random in the step of Initializing New Segments|	
 | table redistribution method | two methods: create-table-as and reshuffle | one method: create-table-as |	
 | partition table re-distribution | root and child partitions in the same transaction  | root and child partitions in different transactions |	
 
  
  **Notes about Table redistribution method**:  	
 we only have create-table-as method in Greenplum 5, which will internally create a temp new table ,  insert proper tuples to the new tables,  and rename it to the original table. Fake workflow is shown below:	
 ```	
 -- Initializing New Segments	
 begin;	
 alter table t1 set distributed randomly;	
 -- expand cluster size	
 commit;	
 	
 -- Redistributing Tables	
 begin;	
 create table t1_new as table t1 distributed by (c1);	
 	
 alter table t1 rename to t1_old;	
 alter table t1_new rename to t1;	
 drop table t1_old;	
 	
 commit;	
 ``` 	
 
  In Greenplum 6, we internally introduce another method called reshuffle. Reshuffle will scan all the tuples, delete some tuples from old segments and insert them into proper new segments. 	
 
  We tested and found that reshuffle is obviously fast in some cases, e.g. expand a cluster from 7 to 8 segments.  In addition, reshuffle might need less disk than create-table-as. e.g. when a table has 500G and you expand cluster from 7 to 8 segments , create-table-as will need 500G*2 = 1T internal disk space, and reshuffle will need 500G + 500G * 1 / 8 = 625G.	
 
  We will implement automatic choice on tuple moving percentage between the two methods in Greenplum 6 and also provide a GUC for users to tune it. Future enhancement might consider disk, index or concurrency. 	
 
  **Notes about partition table re-distribution**:  	
 As discussed in mail list,  current master code base for Greenplum 6 is using a single transaction to redistribute both root and all child partitions for a partition table.  We have a optimization story to introduce new syntax "alter table ... expand table" to improve it so that we can also do it in different transactions, similar as Greenplum 5. 	
 
  ### Data migration from Greenplum 5 to  6	
 After users upgrade their existing cluster from 5 to 6,  we have three options to handle their existing tables:	
 1)  immediately migrate from old modulo hash to new jump hash, or migration is a part of upgrade.	
 2)  after upgrade,  the cluster is still running with those old database/tables with old modulo hash. Users can run a migration utility/function to migrate their data to jump consistent hash anytime.	
 3)  after upgrade,  there is nothing to do. We will automatically migrate the data to new jump consistent hash until the cluster's next expand. 	
 
  We don't want to go with option 1.  Both upgrade and expand are big action to the cluster. It will increase risk and probably increase down time (as upgrade will be offline). 	
 
  We want to go with option 3.  jump consistent hash has no special benefits if we encourage users to migrate their old database early. Migration itself will need to reshuffle all tuples. If we go with option 2, users actually shuffle their data twice if they run an expansion soon.  But we will see users's feedback, and we can add a migration function/utilities if requested. 	
 
