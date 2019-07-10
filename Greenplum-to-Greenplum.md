# Greenplum to Greenplum (gp2gp) - developing

## Overview

**Greenplum to Greenplum (gp2gp)** is an extension that provides the ability to run queries across multiple Greenplum clusters.

Why customers need gp2gp? Many big customers have multiple Greenplum clusters running in their companies/organizations for various business and applications. In many cases, they need to query across these Greenplum clusters for business purpose. Of course, they could store the same copy of data in different clusters, but this brings in business confusion and huge data redundancy. gp2gp helps customers query across different Greenplum clusters easily and fast. It does not only virtually enlarge Greenplum cluster size (beyond Greenplum size limitation) but also saves money for customers.

### Create the gp2gp server and table

*The extension would be based on postgres_fdw*

```
CREATE EXTENSION postgres_fdw;

CREATE SERVER dc2 FOREIGN DATA WRAPPER postgres_fdw
    OPTIONS (host 'dc2_host', port 'dc2_port', dbname 'finance', mpp_execute 'all segments');

CREATE USER MAPPING FOR public SERVER dc2
    OPTIONS (user 'value', password 'value');

CREATE FOREIGN TABLE emea (
    bu text, income int
) SERVER dc2 OPTIONS (schema_name 'public', table_name 'emea');
```
Note the server option (mpp_execute 'all segments') indicate that it enable mpp query processing for remote query.

### Query the gp2gp table

`apac` is a local table, `emea` and `amer`'s data are stored on other one or two Greenplum clusters.

```
SELECT
    apac.bu, apac.income as apacin, emea.income as emeain, amer.income as amerin
FROM
    apac, emea, amer
WHERE
    apac.bu = emea.bu and apac.bu = amer.bu;
```

## Design

We narrowed down the design candidates in this mail list discussion:
[https://groups.google.com/a/greenplum.org/d/topic/gpdb-dev/i4kLdoBDF6U/discussion](https://groups.google.com/a/greenplum.org/d/topic/gpdb-dev/i4kLdoBDF6U/discussion)

The workflow of a gp2gp join, `SELECT * FROM t1, t2 WHERE t1.c1=t2.c1`, t1 is a regular table, t2 is on another Greenplum.

![gp2gp_flow_join](images/gp2gp/gp2gp_flow_join.png)

**_Detailed workflow is at the end of this wiki, chapter "The final big picture"._**

### Principles

1. Correctness, don't break the global transaction and MVCC.

2. Compatibility, control and transfer data via pure unchanged libpq protocol.

3. Efficiency, transfer data from remote segments to local segments directly, if the plan prefers to.

### How do we break down the design

1. Implement an interface with necessary SQL statements, which kicks off on the master, prepares the data, waits for segment connections to retrieve in parallel. This interface will be valuable for other gpdb tools to easily support high performance data retrieving.

2. Implement an extension, based on FDW and the postgres_fdw extension, which retrieves data from other Greenplum clusters via the interface mentioned above.

### The interface design

#### PARALLEL CURSOR
The user starts a transaction and declares a parallel cursor for a SELECT query, we introduce the "parallel" keyword here, to distinguish it from the "common" cursors. 

```
postgres=# BEGIN;
BEGIN
postgres=# DECLARE c1 PARALLEL CURSOR FOR SELECT * FROM t1;
DECLARE PARALLEL CURSOR
```
##### Difference between parallel cursor and normal cursor

The parallel cursor will not gather the result to master if possible. 

Use EXPLAIN to print the query plan. EXPLAIN the parallel cursor will also print out gpdb nodes (master/some segments/all segments) the endpoint exists. See below samples:

```
postgres=# EXPLAIN DECLARE c1 CURSOR FOR SELECT * FROM t1;
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Gather Motion 3:1  (slice1; segments: 3)  (cost=0.00..4.00 rows=100 width=14)
   ->  Seq Scan on t1  (cost=0.00..4.00 rows=34 width=14)
 Optimizer: Postgres query optimizer
(3 rows)

postgres=# EXPLAIN DECLARE c1 PARALLEL CURSOR FOR SELECT * FROM t1;
                     QUERY PLAN
----------------------------------------------------
 Seq Scan on t1  (cost=0.00..4.00 rows=34 width=14)
 Endpoint: on all 3 segments
 Optimizer: Postgres query optimizer
(3 rows)

postgres=# EXPLAIN DECLARE c1 PARALLEL CURSOR FOR SELECT * FROM t1 where id=1 or id=2;
                    QUERY PLAN
---------------------------------------------------
 Seq Scan on t1  (cost=0.00..4.50 rows=2 width=14)
   Filter: ((id = 1) OR (id = 2))
 Endpoint: on segments: contentid [1, 0]
 Optimizer: Postgres query optimizer
(4 rows)

postgres=# explain DECLARE c1 PARALLEL CURSOR FOR SELECT * FROM t1 order by 1;
                                  QUERY PLAN
------------------------------------------------------------------------------
 Gather Motion 3:1  (slice1; segments: 3)  (cost=7.32..7.57 rows=100 width=4)
   Merge Key: id
   ->  Sort  (cost=7.32..7.57 rows=34 width=4)
         Sort Key: id
         ->  Seq Scan on t1  (cost=0.00..4.00 rows=34 width=4)
 Endpoint: on master
 Optimizer: Postgres query optimizer
(7 rows)
```

After the parallel cursor is declared, the user could query its details from pg\_cursors. The "is\_parallel" column is to indicate if this cursor is a parallel one.

```
postgres=# SELECT * FROM pg_cursors;
 name |                    statement                     | is_holdable | is_binary | is_scrollable | is_parallel |         creation_time
------+--------------------------------------------------+-------------+-----------+---------------+-------------+-------------------------------
 c1   | DECLARE c1 PARALLEL CURSOR FOR SELECT * FROM t1; | f           | f         | f             | t           | 2019-07-05 11:28:11.749239+08
(1 row)
```

Once the parallel cursor is declared, the user could `EXECUTE` it and `RETRIEVE` result data from endpoints in parallel. Here we introduce a new term "endpoint", endpoint behaviors like a store, the client could retrieve results from it. The endpoints could be on master or some/all segments, depending on the query of the parallel cursor.

Get the endpoints information. There are three common kinds of status for an endpoint:

- INIT: after `DECLARE PARALLEL CURSOR`
- READY: after `EXECUTE PARALLEL CURSOR`
- RETRIEVING: a client is retrieving data from endpoints

```
postgres=# SELECT * FROM gp_endpoints;
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01065229061552603877 | c1         |        23 | Mrmbp.local | 25432 |    2 |     10 | INIT
 tk01065229061552603877 | c1         |        23 | Mrmbp.local | 25433 |    3 |     10 | INIT
 tk01065229061552603877 | c1         |        23 | Mrmbp.local | 25434 |    4 |     10 | INIT
(3 rows)
```
If the query of the parallel cursor contains an aggregate function, e.g. sum() or count(), or some operator only performed after get all results of the query, e.g. ORDER BY/GROUP BY, there will be only one endpoint on MASTER since the result has been aggregated on QD. Below sample show that the result will be gathered to MASTER node.
```
postgres=# DECLARE c2 PARALLEL CURSOR FOR SELECT * FROM t1 order by 1;
DECLARE PARALLEL CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c2';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01091504591027032512 | c2         |        24 | Mrmbp.local | 15432 |    1 |     10 | INIT
(1 row)
```
If the query of the parallel cursor contains query directly dispatching, then the endpoints only exists on the relevant segments. Below sample show that the result only exists on segment nodes with dbid=2 and dbid=3.
```
postgres=# DECLARE c3 PARALLEL CURSOR FOR SELECT * FROM t1 where id=1 or id=2;
DECLARE PARALLEL CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c3';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01093742340022007028 | c3         |        24 | Mrmbp.local | 25432 |    2 |     10 | INIT
 tk01093742340022007028 | c3         |        24 | Mrmbp.local | 25433 |    3 |     10 | INIT
(2 rows)
```

To start the query, user runs `EXECUTE PARALLEL CURSOR`, the QD which receives this command will start the query and send results to endpoints, it won’t return until all data have been retrieved from endpoints.
```
gpadmin=# EXECUTE PARALLEL CURSOR c1;
...
```

#### Retrieve mode connection to endpoints for retrieving data
Now user could connect to each endpoint via "retrieve" mode to retrieve results. 

The reason why we introduce the retrieve mode is: the client want to connect directly to gpdb segments (in case of the endpoint exists on segment) without change any pg_hba.conf on gpdb segments. Instead user need to provide the token of the endpoint as the password, and the owner of the parallel cursor as the retrieve mode connection user.

On retrieve mode, the only valid operation is `RETRIEVE`, which is similar to the `FETCH` operation. However before retrieving data, user should check that the status of endpoint is READY from 2 ways:
- In retrieve mode connection to endpoint: SELECT * FROM GP_ENDPOINTS_STATUS_INFO();
- In other connection to master: SELECT * FROM gp_endpoints;

```
$ PGOPTIONS='-c gp_session_role=retrieve' psql -p 25432 gpadmin
Password:
psql (9.4beta1)
Type "help" for help.

postgres=# SELECT * FROM GP_ENDPOINTS_STATUS_INFO() where token='tk01065229061552603877';
         token          | databaseid | senderpid | receiverpid | status | dbid | sessionid | userid
------------------------+------------+-----------+-------------+--------+------+-----------+--------
 tk01065229061552603877 |      12813 |     84259 |          -1 | READY  |    2 |        24 |     10
(1 row)

gpadmin=# RETRIEVE ALL FROM tk01065229061552603877;
 c1
----
  4
(1 row)

gpadmin=# \q
$ PGOPTIONS='-c gp_session_role=retrieve' psql -p 25433 gpadmin
Password:
psql (9.4beta1)
Type "help" for help.

gpadmin=# RETRIEVE 1000 FROM tk01065229061552603877;
 c1
----
  2
  5
(2 rows)

gpadmin=# \q
$ PGOPTIONS='-c gp_session_role=retrieve' psql -p 25434 gpadmin
Password:
psql (9.4beta1)
Type "help" for help.

gpadmin=# RETRIEVE 100 FROM tk01065229061552603877;
 c1
----
  1
  3
(2 rows)
```

`100` here is the number of tuples for a single retrieve operation, the user could use `ALL` keyword to retrieve all results.

For performance consideration, one retrieve mode connection can support retrieving multiple tokens' data, so user don't need to re-connect retrieve mode connection to endpoints.

For security reason, only SELECT statement on 'GP_ENDPOINTS_STATUS_INFO()' and RETRIEVE statement is allowed in retrieve mode connection.

#### EXECUTE PARALLEL CURSOR returns and re-execute
After all data from endpoints are retrieved, the "EXECUTE PARALLEL CURSOR" command will return.
```
gpadmin=# EXECUTE PARALLEL CURSOR c1;
EXECUTE PARALLEL CURSOR
```
Because now the parallel cursor don't support scrollable cursor option, if user want to refetch the results of the query, they can re-run the "EXECUTE PARALLEL CURSOR" query. 

After finish using the parallel cursor, user can close it. Because now the parallel cursor don't support holdable cursor option, so it will be closed automatically when transaction end.
```
postgres=# close c1;
CLOSE CURSOR
```
#### Sample

One sample is added into feature branch for demo how to write a tools to parallel retrieve gpdb query result.
https://github.com/greenplum-db/gpdb/blob/feature_gp2gp/src/test/examples/test_parallel_cursor.c

### The extension design

#### FDW and postgres_fdw

gp2gp leverages postgres_fdw extension in the interaction between two Greenplum clusters. It's OK to take gp2gp as a "MPP-style" postgres_fdw.

By leveraging postgres_fdw, gp2gp benefits a lot from its latest features. For example, predicate push down, join push down (two table’s join is pushed down, executed in remote server and return the result to the local server, instead of pulling two tables' tuples and executing join operator locally), aggregate push down, etc. **Currently, PostgreSQL 9.4 FDW only supports predicate push down.**

The implementation of FDW is basically a group of callback functions, these functions will be called in some stages of executing a SQL statement.

```
typedef struct FdwRoutine
{
	...
	/* Functions for scanning foreign tables */
	GetForeignRelSize_function GetForeignRelSize;
	GetForeignPaths_function GetForeignPaths;
	GetForeignPlan_function GetForeignPlan;
	BeginForeignScan_function BeginForeignScan;
	IterateForeignScan_function IterateForeignScan;
	ReScanForeignScan_function ReScanForeignScan;
	EndForeignScan_function EndForeignScan;
	...
} FdwRoutine;
```

![postgres_fdw](images/gp2gp/postgres_fdw.png)

#### The details of extension workflow

The most important thing is that gp2gp leverages `BeginForeignScan_function` and `EndForeignScan_function` functions, which would be called by `ExecInitNode()` and `ExecEndNode()` on the QD, even the scan actually happens on segments.

![extension](images/gp2gp/gp2gp_extension.png)

1. While the executor initializing the foreign scan plan, the `BeginForeignScan()` of gp2gp connects to the remote QD and kicks off those statements. At this step, endpoints info and token are collected into the scan state.

2. Dispatch the plan to QEs with token and endpoints info in the scan state.

3. Segments retrieve results from the other Greenplum cluster's segments, using the endpoints info and token from the master dispatched scan state.

## The final big picture

![gp2gp_detailed_flow](images/gp2gp/gp2gp_detailed_flow.png)

Step1: Client triggers a query from local Greenplum cluster. This query involves two tables join. One table is a local table, and another is a foreign table reference to a remote Greenplum cluster.

Step2: QD in local Greenplum cluster generates a plan, one plan node is a foreign table scan on gp2gp_t2.

Step3: QD executes foreign table scan, it calls function `BeginForeignScan()`
* `BeginForeignScan()` connects to remote Greenplum cluster, then declare a parallel cursor and execute it. The remote Greenplum cluster dispatches the plan to QEs and execute this query, however, instead of return tuples to master, the results will be written to endpoints on segments.
* QD in local Greenplum cluster sends another query to the remote cluster, which is `SELECT * FROM gp_endpoints`, to get the information of endpoints, including token number, status, hostname, port, etc.
* QD in local Greenplum cluster stores the endpoints information in plan and dispatch to its QEs.

Step4: QEs in local Greenplum cluster can get the endpoints information from the dispatched plan and connect to segments of the remote cluster. Once the segment's postmaster process of remote cluster is connected as "retrieve" role, it will fork a retrieve mode QE to read results from normal QE and wait for the "retrieve" statement.

Step5: In function `IterateForeignScan()`, it retrieves results from endpoints with the token.

Step6: After result is retrieved, all related cleanup functions will be called on the local and remote cluster.

## Current status and TODO

### The interface
- [x] Statements
- [x] Restrict the retrieve role abilities
- [x] Authentication-less retrieve mode
- [x] Transfer dynamic length type data to retrieve mode QEs
- [x] Refine the authentication-less mechanism
- [x] Tests and fixes

### The extension

- [x] Call interface statements
- [x] Dispatch token and endpoints info to segments
- [x] Retrieve data from remote Greenplum in parallel
- [x] Predicate push down (benefit form postgres_fdw)
- [x] Support smaller remote clusters
- [x] Support larger size remote clusters
- [x] Tests and fixes
