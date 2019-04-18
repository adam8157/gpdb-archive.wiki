## Context
In Greenplum 6, we already have some significant improvements for Mixed/OLTP workload. e.g. TPC-B benchmark can get over 50X improvements over Greenplum 5 with concurrent update/delete on heap table. However, we still see some gaps between Greenplum 6 and PostgreSQL 9.4. Probably those gaps indicate some improvement possibilities for Greenplum.

On the other hand, customers keep requesting short query or mixed/OLTP workload improvement. Although Greenplum is started in OLAP targeting marketing, its OLTP capability is also strong. We see that some customers adopt it for OLTP workload or mixed workload scenarios. If Greenplum has better capability to support OLTP/mixed workload, customers can get at least two important benefits:
1. simplify their backend database deployment: reduce multiple backend databases to Greenplum only, avoid data movement and manage synchronization between these systems. 
2. lower latency or higher concurrency.

## Term
* OLTP workload: high concurrency and low latency workload, e.g. TPC-B, TPC-C
* Mixed workload: mixed OLAP and OLTP workload

## Goal
* Identify the bottleneck that we cannot get more TPS for different scenarios including select, insert and update/delete, or mixed statements. 
* Fix the identified small size bottleneck 
* Understand the efforts for difficult issues and consider them for future roadmap

## TPC-B data (Greenplum 6 vs PostgreSQl 9.4)
Below are TPC-B benchmark data in TPS:

| Concurrency |   Greenplum 6 | PostgreSQL 9.4 |
|------------:|--------------:|---------------:|
|          10 |        944.76 |       2,942.69 |
|          20 |      1,658.81 |       4,836.19 |
|          30 |      2,407.30 |       6,406.17 |
|          40 |      2,935.64 |       7,632.27 |
|          50 |      3,308.21 |       8,215.32 |
|          60 |      3,713.11 |       8,578.28 |
|          70 |      4,065.93 |       9,507.52 |
|          80 |      4,160.81 |       9,946.92 |
|          90 |      4,307.94 |      10,266.12 |
|         100 |      4,256.72 |      10,560.43 |
|         110 |      4,107.20 |      10,558.22 |
|         120 |      4,166.53 |      10,815.57 |
|         130 |      4,064.41 |      10,924.57 |
|         140 |      4,086.26 |      11,040.28 |
|         150 |      4,041.18 |      11,135.23 |
|         160 |      3,830.67 |      10,231.37 |
|         170 |      3,999.88 |       8,077.79 |
|         180 |      3,932.35 |       9,902.20 |
|         190 |      3,818.36 |      10,467.65 |
|         200 |      3,848.21 |      10,127.93 |

## Identified bottleneck/issues
We will open github issues for all identified issues, and use a project "oltp workload" to track them.
* [LWLock contention in EndTransaction for select only queries](https://github.com/greenplum-db/gpdb/issues/7491)
* 2PC for select-only begin-end transaction
* Table lock for Select For Update

     