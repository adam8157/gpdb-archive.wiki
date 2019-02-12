  ### Performance test report	
 We had done the following performance testings on GCP VM with local NVME disk. 	
 
   1. **jump consistent hash vs modulo hash**	
 
  Jump consistent hash might impact data loading or query.   We want to understand the exact impact through the following tests.	
 
  For data loading, we run the following test case five times on a 8 segment cluster:	
 - (1) create a table T1 with jump consistent hash on 7 segments in gp 6 master code base, and insert  5m rows	
 - (2) create a table T1 with modulo hash on 7 segments in gp6 master code base, and insert the same 5m rows	
 - (3) execute "create table T2 select * from T1" on 8 segments with timing on	
 
  Here is the execution time for each run. Look like that jump hash has no much impact on overall execution time. 	
 
  timing (ms) |gpdb6 jump hash  |gpdb6 modulo hash|	
 | ------------- | ------------- |------------- |	
 |1 |  79,503.48 |  108,922.84	|	
 |2 |  66,723.00|   102,566.40|	
 |3 |  71,158.69|   95,205.24|	
 |4 |  70,618.26|   104,382.23|	
 |5 |  71,225.21|   103,763.73|	
 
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
 