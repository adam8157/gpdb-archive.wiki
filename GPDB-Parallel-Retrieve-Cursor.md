# GPDB Parallel Retrieve Cursor

~~**The PR [8211](https://github.com/greenplum-db/gpdb/pull/8211) is ready and reviewing.**~~
The Latest PR for this feature is https://github.com/greenplum-db/gpdb/pull/12446.
Some of the content in this page is out of date. Please read the [README](https://github.com/paul-guo-/gpdb/blob/feature_parallelcursor2/src/backend/cdb/endpoint/README) in that PR for newest details.


## Overview

With the segment number increasing, the performance bottleneck of on the the coordinator node becomes more and more obvious.

The parallel retrieve cursor feature is designed to reduce the heavy burdens of the master node. If possible it will not gather the result to the master and redirect the result to segments. After it is declared, the user can setup so called retrieve mode connection to remote segments for retrieving result data in parallel.

This feature is originally designed to implement [gp2gp feature](https://github.com/greenplum-db/gpdb/wiki/Greenplum-to-Greenplum), but it can also be used by any tools that need to read in parallel.

## Design

### Principles

1. Efficiency: if the query plan prefers to, transfer data from segments to user client workers directly, without routing them via the coordinator node.

2. Compatibility: control and transfer data via pure unchanged libpq protocol.

3. Simplicity: the global transaction is tracked by the master connection, the segment connection for retrieving data don't need to care about the transaction. And the client parallel workers can easily detect the error by monitoring the master connection and endpoint retrieve sessions separately, without thinking about the notification between them.

### The Global WorkFlow

![GPDB ParallelRetrieveCursor WorkFlow](https://raw.githubusercontent.com/wiki/greenplum-db/gpdb/images/ParallelRetrieveCursorWorkFlow.png)

#### Sample

2 samples are added into the feature branch for demo how to write a tool to parallel retrieve gpdb query result:
- Wait mode monitor: [src/test/examples/test_parallel_retrieve_cursor_wait.c](https://github.com/liming01/gpdb/blob/feature_parallelcursor/src/test/examples/test_parallel_retrieve_cursor_wait.c)
- NoWait mode monitor: [src/test/examples/test_parallel_retrieve_cursor_nowait.c](https://github.com/liming01/gpdb/blob/feature_parallelcursor/src/test/examples/test_parallel_retrieve_cursor_nowait.c)


## Design Details

### PARALLEL RETRIEVE CURSOR

The PARALLEL RETRIEVE CURSOR is introduced to reduce the heavy burdens of the master node.

The user starts a transaction and declares a parallel retrieve cursor for a SELECT query, we introduce the "parallel retrieve cursor" to distinguish it from the "common" cursors. The name may be too long, but it will not conflict with [the PostgreSQL keyword "PARALLEL" in the discussion](https://www.postgresql.org/message-id/98760523-a0d2-8705-38e3-c4602ecf2448%402ndquadrant.com).

```
postgres=# BEGIN;
BEGIN
postgres=# DECLARE c1 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1;
DECLARE PARALLEL RETRIEVE CURSOR
```
#### Difference between parallel retrieve cursor and normal cursor

The parallel retrieve cursor will not gather the result to master if possible, so it will change the query plan. Use the EXPLAIN statement to print the query plan, and EXPLAIN the parallel retrieve cursor will also print out the endpoints exist on which gpdb nodes(master/some segments/all segments). See the below samples:

```
postgres=# EXPLAIN DECLARE c1 CURSOR FOR SELECT * FROM t1;
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Gather Motion 3:1  (slice1; segments: 3)  (cost=0.00..4.00 rows=100 width=14)
   ->  Seq Scan on t1  (cost=0.00..4.00 rows=34 width=14)
 Optimizer: Postgres query optimizer
(3 rows)

postgres=# EXPLAIN DECLARE c1 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1;
                     QUERY PLAN
----------------------------------------------------
 Seq Scan on t1  (cost=0.00..4.00 rows=34 width=14)
 Endpoint: on all 3 segments
 Optimizer: Postgres query optimizer
(3 rows)

postgres=# EXPLAIN DECLARE c1 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1 where id=1 or id=2;
                    QUERY PLAN
---------------------------------------------------
 Seq Scan on t1  (cost=0.00..4.50 rows=2 width=14)
   Filter: ((id = 1) OR (id = 2))
 Endpoint: on segments: contentid [1, 0]
 Optimizer: Postgres query optimizer
(4 rows)

postgres=# explain DECLARE c1 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1 order by 1;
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

After the parallel retrieve cursor is declared, the user could query its details from pg\_cursors. The "is\_parallel" column is to indicate if this cursor is a parallel retrieve cursor.

```
postgres=# SELECT * FROM pg_cursors;
 name |                    statement                     | is_holdable | is_binary | is_scrollable | is_parallel_rtrv |         creation_time
------+--------------------------------------------------+-------------+-----------+---------------+-----------------+-------------------------------
 c1   | DECLARE c1 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1; | f           | f         | f             | t           
     | 2019-07-05 11:28:11.749239+08
(1 row)
```

### ENDPOINT

Once the parallel retrieve cursor is declared, the query is run and the endpoints become ready, then the user can `RETRIEVE` result data from endpoints in parallel. However some query can redirect to segment, some query may still need to gather to the master, so the new term "ENDPOINT" is introduced to present these node entities that when the parallel retrieve cursor executed, the query result will be redirected to, no matter they are one master or some segments or all segments.

#### Get endpoint info
Get the current session's endpoints information by SELECT from the view gp_endpoints; while for all sessions endpoints info by SELECT from the UDF gp_endpoints_info(true). For a superuser, he can see all endpoints info of all users, but for non-superuser, he can only see his endpoints info for security reasons.

User can monitor the endpoints by the endpoint status:
- READY: after `DECLARE PARALLEL RETRIEVE CURSOR`, and the endpoint is ready for retrieving.
- RETRIEVING: a client is retrieving data from the endpoint. When a client just retrieves partial of the result set, after the RETRIEVE statement returns, the endpoint status reset to 'READY'.
- FINISH: a client has finished retrieving data from the endpoint.
- RELEASED: after some error when retrieving data but before `CLOSE` it.
```
postgres=# SELECT * from GP_ENDPOINTS;
               token                | cursorname | sessionid | hostname | port  | dbid | userid | status |     endpointname
------------------------------------+------------+-----------+----------+-------+------+--------+--------+----------------------
 tk071500004015dc6da471b20417afed65 | c1         |      5383 | mdw      | 25432 |    2 |     10 | READY  | c1_00001507_00000000
 tk071500004015dc6da471b20417afed65 | c1         |      5383 | mdw      | 25433 |    3 |     10 | READY  | c1_00001507_00000001
 tk071500004015dc6da471b20417afed65 | c1         |      5383 | mdw      | 25434 |    4 |     10 | READY  | c1_00001507_00000002
(3 rows)
```
#### Query Type and Endpoints Location
Just like the above sample, some query can be easily redirected to all segments nodes. So there is one endpoint for each segment. One or several endpoints depend on the workloads on a specific node is not supported yet.

If the query of the parallel retrieve cursor contains an aggregate function, e.g. sum() or count(), or some operator only performed after getting all results of the query, e.g. ORDER BY/GROUP BY, there will be only one endpoint on MASTER since the result has been aggregated on QD(In future it can be further change plan to redirect to one segment). The below sample shows that the result will be gathered to the MASTER node.
```
postgres=# DECLARE c2 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1 order by 1;
DECLARE PARALLEL RETRIEVE CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c2';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status |     endpointname
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01091504591027032512 | c2         |        24 | Mrmbp.local | 15432 |    1 |     10 | READY  | c1_00001507_00000000
(1 row)
```
If the query of the parallel retrieve cursor contains query directly dispatching, then the endpoints only exist on the relevant segments. The below sample shows that the result only exists on segment nodes with dbid=2 and dbid=3.
```
postgres=# DECLARE c3 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1 where id=1 or id=2;
DECLARE PARALLEL RETRIEVE CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c3';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01093742340022007028 | c3         |        24 | Mrmbp.local | 25432 |    2 |     10 | INIT
 tk01093742340022007028 | c3         |        24 | Mrmbp.local | 25433 |    3 |     10 | INIT
(2 rows)
```

If the query only SELECT FROM the replicated table, even if it has the ORDER BY clause, it can still redirect to one specific segment(now it choose the segment node according to the session id).
```
postgres=# DECLARE c4 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM rt1 order by 1;
DECLARE PARALLEL RETRIEVE CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c4';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk04714584939403536761 | c4         |        24 | Mrmbp.local | 25432 |    2 |     10 | INIT
(1 row)
```

### Retrieve Mode Connection To Endpoints For Retrieving Data

Now the user could connect to each endpoint via "retrieve" mode to retrieve results. 

The reason why we introduce the "RETRIEVE" mode connection is: the client wants to connect directly to gpdb segments (in case the endpoint exists on the segments) without change any pg_hba.conf on gpdb segments. By default, pg_hba.conf on segments only allow connection from the master node. However, it is inconvenient for the user to manually add all client workers' hosts to the pg_hba.conf on all segments. So the retrieve mode connection is introduced to skip the pg_hba authentication. Instead, the user needs to provide the token of the endpoint as the authentication password, and the owner of the parallel retrieve cursor as the retrieve mode authentication user. 

Because of the query of "DECLARE ... PARALLEL RETRIEVE CURSOR" is executed on the master node, while the endpoints for query result retrieving may on the segment nodes. However, the parallel retrieve cursor name is local in one session, which means different sessions can have the same parallel retrieve cursor name. So gpdb need to know the retrieve session is mapped to which session in the master connection. Basing the authentication token, the retrieve mode connection to endpoints can figure out the corresponding connection session on the master. 

#### Retrieve Result

Now user can run RETRIEVE statement in the retrieve mode connection to endpoints.

```
gpadmin=# RETRIEVE 1000 FROM ENDPOINT c1_00001507_00000000;
 c1
----
  2
  5
(2 rows)

gpadmin=# \q
$ PGOPTIONS='-c gp_session_role=retrieve' psql -p 25433 gpadmin
Password:
psql (9.4beta1)
Type "help" for help.

gpadmin=# RETRIEVE 100 FROM ENDPOINT c1_00001507_00000001;
 c1
----
  1
  3
(2 rows)
```

`100` here is the number of tuples for a single retrieve operation, the user could also use the `ALL` keyword to retrieve all results.

```
$ PGOPTIONS='-c gp_session_role=retrieve' psql -p 25434 gpadmin
Password:
psql (9.4beta1)
Type "help" for help.
gpadmin=# RETRIEVE ALL FROM ENDPOINT c1_00001507_00000003;
 c1
----
  4
(1 row)

gpadmin=# RETRIEVE ALL FROM ENDPOINT c1_00001507_00000003;
 c1
----
(0 row)
```
Note that even the endpoint finish retrieving, the RETRIEVE statement can still return 0 rows without reporting any error, which is similar to the FETCH statement.

#### Retrieve Mode Query Type Restriction

Because of the retrieve mode connection will skip normal authentication controlled by pg_hba.conf, only the  RETRIEVE statement is allowed in retrieve mode connection for security reasons.

#### Endpoint Status During Retrieving

In retrieve mode connection, the only valid operation is `RETRIEVE`, which is similar to the `FETCH` operation. However, in case of some error occurs or the DBA wants some details info (e.g. endpoint QE PID and the related retrieve session PID ) about the endpoint, the user can call below UDF in the utility mode connection to endpoint: `SELECT * FROM GP_ENDPOINTS_STATUS_INFO();` For the normal user, the only way to get the endpoints info and status is to query on QD: `SELECT * FROM GP_ENDPOINTS;` or `SELECT * FROM gp_endpoints_info(true)`.

```
$ PGOPTIONS='-c gp_session_role=utility' psql -p 25432 gpadmin
Password:
psql (9.4beta1)
Type "help" for help.

postgres=# SELECT * FROM GP_ENDPOINTS_STATUS_INFO() where token='tk01065229061552603877';
         token          | databaseid | senderpid | receiverpid | status | dbid | sessionid | userid
------------------------+------------+-----------+-------------+--------+------+-----------+--------
 tk01065229061552603877 |      12813 |     84259 |          -1 | READY  |    2 |        24 |     10
(1 row)
```

#### RETRIEVE Mode Connection Sharing

For performance consideration, one RETRIEVE mode connection can support retrieving the result of multiple parallel retrieve cursors in the same session, so the user doesn't need to re-connect retrieve mode connection to endpoints except that the session connected to the master logout.

#### Endpoint Only Attached To One Retrieve Session
Now one endpoint will only be retrieved by one retrieve session, because of the shared message queue restriction. If one endpoint is partially retrieved by one retrieve session, this endpoint can not be retrieved by others anymore, if the retrieve session quit without any action, the wait mode monitor UDF 'gp_wait_parallel_retrieve_cursor(cursor_name)' will hang forever. So now if the retrieve session exit without finish retrieving all data of this endpoint, the query related to this endpoint will be canceled automatically with below message:
```
postgres=# SELECT gp_wait_parallel_retrieve_cursor('c1'); <waiting...>
ERROR:  canceling MPP operation: "Endpoint retrieve session quit, all unfinished endpoint backends will be canceled"  (seg0 10.34.49.18:25432 pid=50627)
```

After finish using the parallel retrieve cursor, the user can close it. Because now the parallel retrieve cursor doesn't support holdable cursor option, so it will be closed automatically when the transaction end.
```
postgres=# close c1;
CLOSE CURSOR
```
### Re-Execute Parallel Retrieve Cursor

Because now the parallel retrieve cursor doesn't support scrollable cursor option, if the user wants to re-fetch the results of the query, they can re-run the "DECLARE PARALLEL RETRIEVE CURSOR" query. 

### Monitor the State of the PARALLEL RETRIEVE CURSOR

This step is optional. If the user can retrieve all results from all endpoints successfully, then it is unnecessary to monitor it on the master. However, for simpler usage, the monitor UDF can be called on the master so that if any error will be rethrown to the master session, it supports 2 modes: Wait or NoWait.

Here just use UDF instead of the new statement like 'CHECK PARALLEL RETRIEVE CURSOR c1 NOWAIT;' because it needs to return values (finished or not finished), however, the python pygresql API and the JDBC don't support returning different values for the new statement.

#### NoWait Mode Monitor
UDF gp_check_parallel_retrieve_cursor(text) is designed for checking if
all endpoints have been fully retrieved for the given parallel retrieve cursor.
It will abort the current transaction if any error happens in the
retrieving sessions. If an error happens, the parallel retrieve cursor will
be closed and all related endpoints will be freed.

Syntax:
gp_check_parallel_retrieve_cursor(cursor_name)

cursor_name is the parallel retrieve cursor name to be checked.
It returns true if all endpoints have been fully retrieved. If any
endpoint for the cursor has data remained, it returns false. It throws
an error message if any error happens during retrieving on segments.

Examples:
```
postgres=# SELECT * FROM gp_check_parallel_retrieve_cursor('c1');
 finished 
----------
 f        
(1 row)
```

#### Wait Mode Monitor

UDF gp_wait_parallel_retrieve_cursor(text) is designed to block until
all the endpoints have been fully retrieved for the given parallel
retrieve cursor. It will block the master session until all the relevant
endpoints are fully retrieved or any error happens in the retrieving
sessions. When an error happens, the current transaction will be aborted,
all parallel retrieve cursors and their endpoints in current transaction
will be freed. If it is interrupted by signals, the transaction will be
aborted as well.

Syntax:
gp_wait_parallel_retrieve_cursor(cursor_name)

It will only return true if all endpoints fully retrieved. In any other
cases, an error message will be thrown.

Examples:
```
postgres=# SELECT * FROM gp_wait_parallel_retrieve_cursor('c2'); <waiting...>
 finished
----------
 t
(1 row)
```
#### Notes for WAIT mode monitor

Now the wait mode monitor UDF 'gp_wait_parallel_retrieve_cursor(cursor_name)' will wait until all endpoints finish retrieving results, it makes the user client code much simpler. In this way, the client can easily monitor the status of the endpoints, without looping all endpoints to check their status, so that the client code doesn't need to catch the error for the connection of the endpoints, and then cancel the main client which connects to the gpdb master node. It just only needs to check the status of the connection to the master.

However the endpoint will wait for retrieving forever if no retrieve statement comes, so the wait mode monitor UDF 'gp_wait_parallel_retrieve_cursor(cursor_name)' will wait forever, especially in case of that client code has a bug in the retrieve session. In this case, the user needs to set a valid timeout value to the GUC "statement_timeout", so that cancel will be invoked automatically when timeout.

In case of the retrieve session exit without finish retrieving all data of some endpoints, the query related to these unfinished endpoints will be canceled automatically.

The last be not the least, if the wait mode monitor UDF 'gp_wait_parallel_retrieve_cursor(cursor_name)' still hang for an unknown reason, the DBA can still get all endpoints info created by all users by below SQL:
``` 
SELECT * from gp_endpoints_info(true);
```
And connect to the endpoints using utility mode, and calling pg_cancel_backend() to cancel the senderpid and receiverpid of the endpoint which has unexpected status.
```
PGOPTIONS='-c gp_session_role=utility' psql  -p 25432 -Ugpadmin -d postgres
> select pg_cancel_backend(senderpid),pg_cancel_backend(receiverpid) from gp_endpoints_status_info() where token='tk01091504591027032512';
```

## Current status

The PR [8211](https://github.com/greenplum-db/gpdb/pull/8211) is ready and reviewing.

### Done
- [x] New statements and the global workflow.
- [x] Support all different tables types: 
  - The system table on the master
  - The distributed table on all segments
  - The replicated table and on any segment
- [x] Support 2 modes execution status monitor: 
  - Wait: SELECT gp_wait_parallel_retrieve_cursor(‘cursor_name’);
  - NoWait: SELECT gp_check_parallel_retrieve_cursor(‘cursor_name’);
- [x] Support EXPLAIN to display ENDPOINT info with the changed plan.
- [x] Cascade cancel/terminate for the processes of the parallel retrieve cursor QD, endpoint QE and retrieve backend.
- [x] Retrieve mode authentication and query type restriction
- [x] Transfer dynamic length type data and transient record types
- [x] Extend existing test framework to support testing this feature
- [x] Tests and fixes

### TODO
- [ ] Some queries still router to master: e.g. LIMIT clause. Need to change plan
- [ ] Token info and endpoint info slot size in shared memory is not expansible
- [ ] User-defined data distribution for endpoints, now do not support query plan adding data redistribution node. 
- [ ] User preferred endpoint number, same as the above item, now endpoint number is fixed by the query planner.
- [ ] Dynamic endpoint number for each gpdb node according to the data workload.
