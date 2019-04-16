## Context
In Greenplum 6, we already have some significant improvements for OLTP workload. e.g. TPC-B benchmark can get over 50X improvements over Greenplum 5 with concurrent update/delete on heap table. However, we still see some gaps between Greenplum 6 and PostgreSQL 9.4. Probably those gaps indicate some improvement possibilities for Greenplum.

On the other hand, customers keep requesting short query or OLTP workload improvement. Although Greenplum is started in OLAP targeting marketing, its OLTP capability is also strong. We see that some customers adopt it for OLTP workload or mixed workload scenarios. If Greenplum has better capability to support OLTP/mixed workload, customers can get at least two important benefits:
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

## Identified bottleneck/issues
We will open github issues for all identified issues, and use a project "oltp workload" to track them.
* LWLock contention in EndTransaction for select only transaction
* 2PC for select-only begin-end transaction
* Table lock for Select For Update

     