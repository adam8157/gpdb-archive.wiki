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

1. Implement an interface with necessary SQL statements, which kicks off on the master, prepares the data, waits for segment connections to retrieve in parallel. This interface will be valuable for other gpdb tools to easily support high performance data retrieving. This part is extracted to a new feature called ["GPDB Parallel Cursor"](https://github.com/greenplum-db/gpdb/wiki/GPDB-Parallel-Cursor)

2. Implement an extension, based on FDW and the postgres_fdw extension, which retrieves data from other Greenplum clusters via the interface mentioned above.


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
