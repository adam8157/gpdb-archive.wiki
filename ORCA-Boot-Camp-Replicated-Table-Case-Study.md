This is a case study about contributing to GPORCA. The following assumes a two-segment GPDB installation, which you can install by running `export NUM_PRIMARY_MIRROR_PAIRS=2` before `make cluster`.

The issue is with the following query: 
```
CREATE TABLE dist_table (a integer, b integer) DISTRIBUTED BY (a);
CREATE TABLE replicated_table (c integer) DISTRIBUTED REPLICATED;
CREATE INDEX idx ON dist_table(b);
INSERT INTO dist_table VALUES (1, 10), (2, 10);
INSERT INTO replicated_table VALUES (10);

set optimizer=on;
set optimizer_enable_hashjoin=off;
EXPLAIN ANALYZE SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
set optimizer=off;
EXPLAIN ANALYZE SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
reset optimizer;
reset optimizer_enable_hashjoin;
```

GPORCA's result is:
```
                                                             QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------
 Gather Motion 1:1  (slice1; segments: 1)  (cost=0.00..437.00 rows=2 width=4) (actual time=0.362..0.362 rows=1 loops=1)
   ->  Nested Loop  (cost=0.00..437.00 rows=2 width=4) (actual time=0.062..0.063 rows=1 loops=1)
         Join Filter: true
         ->  GroupAggregate  (cost=0.00..431.00 rows=1 width=4) (actual time=0.056..0.056 rows=1 loops=1)
               Group Key: replicated_table.c
               ->  Sort  (cost=0.00..431.00 rows=1 width=4) (actual time=0.053..0.053 rows=1 loops=1)
                     Sort Key: replicated_table.c
                     Sort Method:  quicksort  Memory: 33kB
                     ->  Seq Scan on replicated_table  (cost=0.00..431.00 rows=1 width=4) (actual time=0.005..0.005 rows=1 loops=1)
         ->  Index Scan using idx on dist_table  (cost=0.00..6.00 rows=1 width=4) (actual time=0.005..0.006 rows=1 loops=1)
               Index Cond: (b = replicated_table.c)
 Planning time: 24.864 ms
   (slice0)    Executor memory: 92K bytes.
   (slice1)    Executor memory: 154K bytes (seg1).  Work_mem: 65K bytes max.
   (slice2)
 Memory used:  128000kB
 Optimizer: Pivotal Optimizer (GPORCA)
 Execution time: 1.568 ms
(18 rows)

 b
----
 10
(1 row)
```

Planner's result is:
```
                                                                              QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=1.04..3.11 rows=4 width=4) (actual time=1.526..1.526 rows=2 loops=1)
   ->  Hash Semi Join  (cost=1.04..3.11 rows=2 width=4) (actual time=0.786..1.266 rows=1 loops=1)
         Hash Cond: (dist_table.b = replicated_table.c)
         Extra Text: (seg0)   Hash chain length 1.0 avg, 1 max, using 1 of 262144 buckets.Hash chain length 1.0 avg, 1 max, using 1 of 32 buckets; total 0 expansions.

         ->  Seq Scan on dist_table  (cost=0.00..2.02 rows=1 width=4) (actual time=0.003..0.004 rows=1 loops=1)
         ->  Hash  (cost=1.03..1.03 rows=1 width=4) (actual time=0.042..0.042 rows=1 loops=1)
               ->  HashAggregate  (cost=1.01..1.02 rows=1 width=4) (actual time=0.033..0.039 rows=1 loops=1)
                     Group Key: replicated_table.c
                     Extra Text: (seg0)   Hash chain length 1.0 avg, 1 max, using 1 of 32 buckets; total 0 expansions.

                     ->  Seq Scan on replicated_table  (cost=0.00..1.01 rows=1 width=4) (actual time=0.004..0.005 rows=1 loops=1)
 Planning time: 2.132 ms
   (slice0)    Executor memory: 59K bytes.
   (slice1)    Executor memory: 2210K bytes avg x 2 workers, 2210K bytes max (seg0).  Work_mem: 1K bytes max.
 Memory used:  128000kB
 Optimizer: Postgres query optimizer
 Execution time: 2.585 ms
(18 rows)

 b
----
 10
 10
(2 rows)
```

NOTE: ORCA's JOIN output (specifically the number of rows) is undefined. The only relevant point is the number of rows is less than the number of planner rows.

Planner is correct and ORCA is wrong... but why?

# Derived Plan Properties and Required Plan Properties

Derived plan properties describe the state that a child leaves the result. Required plan properties are what the parent (of the child) can accept as input. If the derived plan does not satisfy the required plan, then a motion must be introduced.

Let's walk through the query step-by-step:

## QnA
### What are the possible required distributions specs from NL to both of its children?
|Inner|Outer|Derived|Rationale|
|-|-|-|-|
|Anything|Strict Replicated|Inner|JOIN is determined entirely by the INNER entries (i.e. there is a 1:1 mapping between INNER entries and results). The distribution of the result matches the distribution of the INNER half|
|Anything|Universal|Inner|See above|
|Hashed|Hashed|Hashed|JOIN produces a row when the key is identical between both the INNER and OUTER side (in the case of a semi-join). If the INNER and OUTER sides are hash distributed with respect to the JOIN key, then the table is also hash distributed with respect to the JOIN key|

Motions can be introduced to transform the children to fit one of these distribution specs (for example, a child satisfying a random distribution and not already satisfying a hashed distribution can have a motion introduced to hash distribute it along the JOIN key).

### What are the derived distribution specs of the NL children?
The INNER child derives random. The outer child derives tainted replicated (but it doesn't have to, stay tuned!).

### What is tainted replication?
Tainted replication is a form of replication where we can't guarantee exact equality between tables. De-duplication of a table with respect to a key (i.e. ensure each key is unique and remove all others) is an example of an operation where the output table is tainted distributed. It is still correct, but it is input order sensitive and not guaranteed to create the same table on all segments unless the child derives an order property which includes all columns used by the aggregate function.

The "stay tuned" part above is because **we can check that the child derives the correct order and derive strict replicated in that case**. Strict replicated provides more guarantees than tainted replicated, so deriving it is preferred. 

## Tables
```
SELECT gp_segment_id,* FROM dist_table;
 gp_segment_id | a | b
---------------+---+----
             1 | 1 | 10
             0 | 2 | 10
(2 rows)
```

The replicated table doesn't define `gp_segment_id` as it exists on all segments.

## Semi-Join
We perform a semi-join on the non-distribution key (but it is the index key of the tables in the segments). The inner side is random distributed and the outer side is tainted replicated. We can't make any guarantees about the distribution of the JOIN result (as the hash distribution key isn't the key used to JOIN, it uses a random distribution).

## ORCA's Mistake
ORCA passed through the outer side of the JOIN as the derived plan property. In this case, the inner side is random distributed and the outer side is tainted replicated (the inner side is random distributed *with respect to the JOIN variable*). ORCA passed through the replicated distribution as the derived plan property, which declares that all nodes have the same result. This manifests itself as undercounting the number of rows.

We can visualize this through some database queries. If we state that the derived distribution of the JOIN is replicated, then the JOIN result from any node should be equal. We can test that directly with the following:
```
set optimizer=off;
SELECT * FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table) AND gp_segment_id=1;
 a | b
---+----
 1 | 10
(1 row)

SELECT * FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table) AND gp_segment_id=0;
 a | b
---+----
 2 | 10
(1 row)
reset optimizer;
```

These tables clearly have different values, so the derived distribution should not be replicated. The distribution of the rows between the segments is independent of the JOIN variable, so we have to provide the random distribution as a derived plan property.

## The Fix
ORCA now considers the tainted replicated case as a replicated case and propagates the inner child derived property as the derived property of the node (in this case, it is a random distribution). 
