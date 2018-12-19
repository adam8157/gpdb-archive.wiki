 gpexpand is improved in Greenplum 6 to increase cluster availability, minimize tuple movements and decrease expand time. 	
 
  
  ### The problem in Greenplum 5 gpexpand	 # gpexpand: Greenplum cluster expansion tool
 * **cluster restart**	
 we need to restart cluster between segments expansion and table redistribution.  The period is short, but it is still a reboot and interrupt everything. 	
 * **re-shuffle a lot of tuples**	
 As we calculate the target segments by modulo and often change almost all tuples' target segments when add new segments, e.g. add 2 new segments to a 4 segments cluster.  There will be tuple movements from old segments to new segments, and also from some old segments to the other old segments. 	
 * **bad query performance during table redistribution:**	
 We change all tables to random at the beginning of the gpexpand.  Even though the cluster is up during table redistribution phase,  any queries involving multiple random/hash tables are bad because they need motion. 	
 * **low concurrency:**	
 we use a heap table gpexpand.status_detail to track the table expansion status and will update it during table redistribution. heap table update needs a table lock in Greenplum 5. Multiple concurrent expansion jobs on different tables need to wait for one another to get the table lock.  This issue is quite heavy if you have a lot of small tables. 	
 
  
  ### Key design consideration	 - [gpexpand introduction](https://gpdb.docs.pivotal.io/5150/utility_guide/admin_utilities/gpexpand.html)
 * **Dynamically add segments:** By refactoring  dispatch code, we are able to get the latest valid segment count and dispatch the segment count at the beginning of a transaction/statement,  so that we don't need a static count of segments and can avoid a cluster reboot.  And we also put a catalog update lock to prevent any further catalog change when catalog is copied from master to new segments, so that new segments can have a consistent catalog with old ones without a reboot. 	 - [gpexpand improvement in 6](Gpexpand-Improvement)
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
 
  ### Performance test report	
 We had done the following performance testings on GCP VM with local NVME disk. 	
 
   1. **jump consistent hash vs modulo hash**	
 
  Jump consistent hash might impact data loading or query.   We want to understand the exact impact through the following tests.	
 
  For data loading, we run the following test case five times on a 8 segment cluster:	
 - (1) create a table T1 with jump consistent hash in gp 6 master code base, and insert  5m rows	
 - (2) create a table T1 with modulo hash in gp6 master code base, and insert the same 5m rows	
 - (3) execute "create table T2 select * from T1" with timing on	
 
  Here is the execution time for each run. Look like that jump hash has no much impact on overall execution time. 	
 
  timing (ms) |gpdb6 jump hash  |gpdb6 modulo hash|	
 | ------------- | ------------- |------------- |	
 |1 |  56,283.49 |  62,407.84|	
 |2 |  56,662.58|   55,089.76|	
 |3 |  55,406.85|   57,334.06|	
 |4 |  57,749.62|   57,400.06|	
 |5 |  56,987.48|   55,788.88|	
 
  For query, we run 22 TPCH query on a 8 segments cluster with 4G data set. The tables are created in modulo hash and jump consistent hash in two database respectively. Execution time has no obvious difference between the two hashes for queries  except the following: 	
 
  |Query # (ms)  | modulo hash |   jump hash|    jump / modulo|	
 | ------------- | ------------- |------------- |------------- |	
 |2  | 4,031.33   | 4,570.49   | 113.37%|	
 |3  | 2,239.53   | 1,939.27  |  86.59%|	
 |4  | 2,120.87   | 1,664.43 |   78.48%|	
 |6  | 1,322.56   | 753.57  |56.98%|	
 |13 | 2,217.04   | 1,921.83 |   86.68%|	
 |14 | 1,361.91   | 880.21 | 64.63%|	
 |22 | 648.96  |1,114.69 |   171.77%|	
 
  In overall jump hash performance is a bit better than old modulo hash. The query #22 and #2 are slower with jump hash. We have a story to look into them later. 	
 
   2. **create-table-as vs reshuffle**	
 
  create-table-as will rewrite the left tuples in old segments to new files in batch, while reshuffle will need to delete moved tuple one by one.  In theory, reshuffle should have better performance if the count of moved tuples is small percentage of total tuples. We want to understand exact ideal percentage through the following tests. 	
 
  For a heap tables,  we inserted 5m rows, and expand it from 4 segments to 8 segments.  We need to move 1/2 tuples from old segments to new ones. Here is the execution time in 4 times.  create-table-as is faster than reshuffle in this case. 	
 
  |timing (ms) | reshuffle | create-table-as |	
 | ------------- | ------------- |------------- |	
 |1 |   153,050.33 | 101,625.28|	
 |2 |   154,008.49 | 122,814.88|	
 |3 |   150,806.51 | 120,140.55|	
 |4 |   150,896.70 | 125,129.58|	
 
  If we expand the same table from 7 segments to 8 segments. The execution time will be different and reshuffle is faster.  	
 
  |timing (ms) | reshuffle | create-table-as |	
 | ------------- | ------------- |------------- |	
 |1 |   44,355.16 | 92,798.56|	
 |2 |   43,818.64 | 68,252.93|	
 |3 |   45,587.78 | 69,109.62|	
 
  For AO table, we created a 10 partition AO table and inserted 100G data. When expand it from 4 segments to 5 segments, the execution time is quite similar for these two methods.	
 
  |timing(second) |  reshuffle |  create-table-as|	
 | ------------- | ------------- |------------- |	
 |1 |  289 |297|	
 |2 |  291 |296|	
 |3 |  289 |295|	
 
  When we run 4 concurrent table expansion on 4 of such AO tables, the two methods do show difference, and reshuffle is much faster. 	
 
  |timing(minute) |  reshuffle |  create-table-as|	
 | ------------- | ------------- |------------- |	
 |1 |  19.12 |32.19|	
 |2 |  19.14 |33.11|	
 
   3. **concurrent expand jobs in Greenplum 6 vs 5**	
 
  Given the feedback that concurrent update contention on gpexpand.status_detail table in GP 5, we want to understand if this is improved in GP 6 as we already downgrade heap table update/delete lock to row lock. 	
 
  We create 1000 small tables and each table contains 1000 rows, and then run 4 concurrent expand jobs to redistribute these tables from 8 segments to 12 segments in GP 6 and GP 5.  Execution time is shown below. GP6 is much faster than GP 5 in this case. 	
 
  |timing(minute) |  Greenplum 6 |  Greenplum 5|	
 | ------------- | ------------- |------------- |	
 |1 |  1.40 |3.40|	
 
   4. **query on random vs hash tables**	
 
  In Greenplum 5, we change all tables to random at the beginning, while in Greenplum 6, we will keep the table distribution policy in most times. We want to see how much helpful to keep the table distribution. 	
 
  We loaded 40G data and run 22 TPCH queries in Greenplum 6. there is no obvious difference for queries except the following. As query #21 shown, random is really bad for multiple big tables or complex queries. 	
 
  |Query# (ms) | hash table | random table | random/hash|	
 | ------------- | ------------- |------------- |------------- |	
 |5 |   39,576.98 | 63,874.95|161.39%|	
 |21 |   59,175.24 | 285,884.21|483.11%|	
 
  ### Related Info