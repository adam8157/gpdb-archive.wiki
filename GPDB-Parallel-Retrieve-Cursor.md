# GPDB Parallel Retrieve Cursor

## Overview

With the segment number increasing, the performance bottleneck on the master node becomes more and more obvious.

The parallel retrieve cursor feature is designed to reduce the heavy burdens of the master node. If possible it will not gather the result to the master and redirect the result to segments. When it is executed, user can setup retrieve mode connection to segments for retrieving result data by parallel.

This feature is originally designed for implementing [gp2gp feature](https://github.com/greenplum-db/gpdb/wiki/Greenplum-to-Greenplum), but it can also be used for any tools need to interact with gpdb for a heavy workload.

## Design

### Principles

1. Efficiency: if the query plan prefers to, transfer data from segments to user client workers directly, without router them to mater node.

2. Compatibility: control and transfer data via pure unchanged libpq protocol.

3. Simplicity: the global transaction is tracked by the master connection, the segment connection for retrieving data don't need to care about the transaction. And the client parallel workers can easily detect the error by monitoring the master connection and endpoint retrieve sessions separately, without thinking about the notification between them.

### The Global WorkFlow

![GPDB ParallelRetrieveCursor WorkFlow](https://raw.githubusercontent.com/wiki/greenplum-db/gpdb/images/ParallelRetrieveCursorWorkFlow.png)

#### Sample

One sample is added into feature branch for demo how to write a tools to parallel retrieve gpdb query result:
[src/test/examples/test_parallel_retrieve_cursor.c](https://github.com/liming01/gpdb/blob/feature_parallelcursor/src/test/examples/test_parallel_retrieve_cursor.c).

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

The parallel retrieve cursor will not gather the result to master if possible, so it will change the query plan. Use the EXPLAIN statement to print the query plan, and EXPLAIN the parallel cursor will also print out the endpoints exist on which gpdb nodes(master/some segments/all segments). See the below samples:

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

After the parallel cursor is declared, the user could query its details from pg\_cursors. The "is\_parallel" column is to indicate if this cursor is a parallel retrieve cursor.

```
postgres=# SELECT * FROM pg_cursors;
 name |                    statement                     | is_holdable | is_binary | is_scrollable | is_parallel_trv |         creation_time
------+--------------------------------------------------+-------------+-----------+---------------+-----------------+-------------------------------
 c1   | DECLARE c1 PARALLEL CURSOR FOR SELECT * FROM t1; | f           | f         | f             | t           
    | 2019-07-05 11:28:11.749239+08
(1 row)
```

### ENDPOINT

Once the parallel retrieve cursor is declared, the query is run and the endpoints become ready, then the user can `RETRIEVE` result data from endpoints in parallel. However some query can redirect to segment, some query may still need to gather to the master, so the new term "ENDPOINT" is introduced to present these node entities that when the parallel retrieve cursor executed, the query result will be redirected to, no matter they are one master or some segments or all segments.

#### Get endpoint info
Get the current session's endpoints information by SELECT from the view gp_endpoints; while for all sessions endpoints info by SELECT from the UDF gp_endpoints_info(true). For a superuser, he can see all endpoints info of all users', but for non-superuser, he can only see his endpoints info for security reason.

User can monitor the endpoints by the endpoint status:
- READY: after `DECLARE PARALLEL CURSOR`, and the endpoint is ready for retrieving.
- RETRIEVING: a client is retrieving data from the endpoint. When a client just retrieves partial of the result set, after the RETRIEVE statement returns, the endpoint status reset to 'READY'.
- FINISH: a client has finished retrieving data from the endpoint.
- RELEASED: after some error when retrieving data, but before `CLOSE` it.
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

If the query of the parallel retrieve cursor contains an aggregate function, e.g. sum() or count(), or some operator only performed after getting all results of the query, e.g. ORDER BY/GROUP BY, there will be only one endpoint on MASTER since the result has been aggregated on QD(In future it can be further change plan to redirect to one segment). Below sample shows that the result will be gathered to the MASTER node.
```
postgres=# DECLARE c2 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1 order by 1;
DECLARE PARALLEL RETRIEVE CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c2';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status |     endpointname
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01091504591027032512 | c2         |        24 | Mrmbp.local | 15432 |    1 |     10 | READY  | c1_00001507_00000000
(1 row)
```
If the query of the parallel retrieve cursor contains query directly dispatching, then the endpoints only exist on the relevant segments. Below sample shows that the result only exists on segment nodes with dbid=2 and dbid=3.
```
postgres=# DECLARE c3 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM t1 where id=1 or id=2;
DECLARE PARALLEL CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c3';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk01093742340022007028 | c3         |        24 | Mrmbp.local | 25432 |    2 |     10 | INIT
 tk01093742340022007028 | c3         |        24 | Mrmbp.local | 25433 |    3 |     10 | INIT
(2 rows)
```

If the query only SELECT FROM the replicated table, even if it has ORDER BY clause, it can still redirect to one specific segment(now it choose the segment node according to the session id).
```
postgres=# DECLARE c4 PARALLEL RETRIEVE CURSOR FOR SELECT * FROM rt1 order by 1;
DECLARE PARALLEL CURSOR
postgres=# SELECT * FROM gp_endpoints where cursorname = 'c4';
         token          | cursorname | sessionid |  hostname   | port  | dbid | userid | status
------------------------+------------+-----------+-------------+-------+------+--------+--------
 tk04714584939403536761 | c4         |        24 | Mrmbp.local | 25432 |    2 |     10 | INIT
(1 row)
```

To start the query, a user runs `EXECUTE PARALLEL CURSOR`, the QD which receives this command will start the query and send results to endpoints, it won’t return until all data have been retrieved from endpoints. Design in this way for easily monitor the status of the endpoints, without looping all endpoints to check their status. So that the client code don't need to catch the error for the connection of the endpoints, and then cancel the main client which connect to the gpdb master node. It just only need to check the status of the connection to master.

```
gpadmin=# EXECUTE PARALLEL CURSOR c1;
...
```

### Retrieve Mode Connection To Endpoints For Retrieving Data
Now the user could connect to each endpoint via "retrieve" mode to retrieve results. 

The reason why we introduce the "RETRIEVE" mode connection is: the client wants to connect directly to gpdb segments (in case of the endpoint exists on the segments) without change any pg_hba.conf on gpdb segments. By default, pg_hba.conf on segments only allow connection from the master node. However, it is inconvenient for the user to manually add all client workers' hosts to the pg_hba.conf on all segments. So the retrieve mode connection is introduced to skip the pg_hba authentication, instead, the user needs to provide the token of the endpoint as the password, and the owner of the parallel cursor as the retrieve mode connection user. 

If retrieve mode authentication failed, then it will fall back to the normal authentication, because the normal authentication is considered to be more secure and has more privilege. However, if all these 2 authentications failed, the error message may be reported by the normal authentication, which may be a little confusing. 

#### Check Endpoint Ready Before Retrieving

On retrieve mode, the only valid operation is `RETRIEVE`, which is similar to the `FETCH` operation. However, because it still needs to take sometime after 'EXECUTE PARALLEL CURSOR' and before the endpoint status changed to 'READY'. So before retrieving data, the user should check that the status of the endpoint. There are 2 ways:
- In retrieve mode connection to endpoint: SELECT * FROM GP_ENDPOINTS_STATUS_INFO();
- In other connection to master: SELECT * FROM gp_endpoints_info(true);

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
```

#### Retrieve Result

Now user can run RETRIEVE statement in the retrieve mode connection to endpoints.

```
gpadmin=# RETRIEVE 1000 FROM tk01065229061552603877;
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

gpadmin=# RETRIEVE 100 FROM tk01065229061552603877;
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
gpadmin=# RETRIEVE ALL FROM tk01065229061552603877;
 c1
----
  4
(1 row)

gpadmin=# RETRIEVE ALL FROM tk01065229061552603877;
 c1
----
(0 row)
```
Note that even the endpoint finish retrieving, the RETRIEVE statement can still return 0 rows without reporting any error, which is similar to the FETCH statement.

#### RETRIEVE Mode Connection Sharing

For performance consideration, one RETRIEVE mode connection can support retrieving multiple tokens' data, so user doesn't need to re-connect retrieve mode connection to endpoints.

#### Retrieve Mode Query Type Restriction

Because of the retrieve mode connection sharing, only the SELECT statement on 'GP_ENDPOINTS_STATUS_INFO()' and RETRIEVE statement is allowed in retrieve mode connection for security reason.

#### Endpoint Only Attached To One Retrieve Session
Now one endpoint will only be retrieved by one retrieve session, because of the shared message queue restriction. If one endpoint is partially retrieved by one retrieve session, this endpoint can not be retrieved by others anymore, if the retrieve session quit without any action, the 'EXECUTE PARALLEL CURSOR' will hang forever. So now if the retrieve session exit without finish retrieving all data of this endpoint, the query related to this endpoint will be canceled automatically with below message:
```
gpadmin=# EXECUTE PARALLEL CURSOR c1;
ERROR:  canceling MPP operation: "Endpoint retrieve session quit, all unfinished endpoint backends will be canceled"  (seg0 10.34.49.18:25432 pid=50627)
```

### EXECUTE PARALLEL CURSOR returns and re-execute
After all data from endpoints are retrieved, the "EXECUTE PARALLEL CURSOR" command will return.
```
gpadmin=# EXECUTE PARALLEL CURSOR c1;
EXECUTE PARALLEL CURSOR
```
Because now the parallel cursor doesn't support scrollable cursor option, if the user wants to re-fetch the results of the query, they can re-run the "EXECUTE PARALLEL CURSOR" query. 

After finish using the parallel cursor, the user can close it. Because now the parallel cursor doesn't support holdable cursor option, so it will be closed automatically when transaction end.
```
postgres=# close c1;
CLOSE CURSOR
```
### Monitor the Wait State of the PARALLEL CURSOR

Now the "EXECUTE PARALLEL CURSOR" will wait until all endpoints finish retrieving results, it makes the user client code much simpler. 

However the endpoint will wait for retrieving forever if no retrieve statement comes, so the "EXECUTE PARALLEL CURSOR" will wait forever, especially in case of that client code has a bug in the retrieve session. In this case, the user needs to set a valid timeout value to the GUC "statement_timeout", so that cancel will be invoked automatically when timeout.

In case of the retrieve session exit without finish retrieving all data of some endpoints, the query related to these unfinished endpoints will be canceled automatically.

The last be not the least, if the "EXECUTE PARALLEL CURSOR" still hang for an unknown reason, the DBA can still get all endpoints info created by all users by below SQL:
``` 
SELECT * from gp_endpoints_info(true);
```
And connect to the endpoints using utility mode, and calling pg_cancel_backend() to cancel the senderpid and receiverpid of the endpoint which has unexpected status.
```
PGOPTIONS='-c gp_session_role=utility' psql  -p 25432 -Ugpadmin -d postgres
> select pg_cancel_backend(senderpid),pg_cancel_backend(receiverpid) from gp_endpoints_status_info() where token='tk01091504591027032512';
```


## Current status
### Done
- [x] New statements and the global workflow.
- [x] Support all different tables types: 
  - The system table on the master
  - The distributed table on all segments
  - The replicated table and on any segment
- [x] Support EXPLAIN to display ENDPOINT info with the changed plan.
- [x] Cascade cancel/terminate for the processes of the Parallel Cursor QD, endpoint QE and retrieve backend.
- [x] Retrieve mode authentication and query type restriction
- [x] Transfer dynamic length type data and transient record types
- [x] Extend existing test framework to support testing this feature
- [x] Tests and fixes

### TODO
- [ ] Some queries still router to master: e.g. LIMIT clause. Need to change plan
- [ ] Token info and endpoint info slot size in shared memory is not expansible
- [ ] User defined data distribution for endpoints, now do not support query plan adding data redistribution node. 
- [ ] User preferred endpoint number, same as above item, now endpoint number is fixed by the query planner.
- [ ] Dynamic endpoint number for each gpdb node according to the data workload.
- [ ] Support new mode: EXECUTE PARALLEL CURSOR ... NOWAIT.

