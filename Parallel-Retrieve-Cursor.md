## Overview

With the size of Greenplum cluster increasing, the performance bottleneck on the coordinator node becomes more and more obvious.

The parallel retrieve cursor feature is designed to reduce the heavy burdens of the coordinator node. For a query, it can redirect the results to segments instead of gathering them to the coordinator node. When it is executed, the user can set up retrieve mode connections to segments for retrieving result data in parallel.

This feature is originally for [Greenplum to Greenplum (gp2gp)](https://github.com/greenplum-db/gpdb/wiki/Greenplum-to-Greenplum), but it can also be used by other tools which want to read in parallel.

## Usage

Please check [endpoint's README](https://github.com/greenplum-db/gpdb/blob/master/src/backend/cdb/endpoint/README) for details.

### Examples

Two examples of how to write a tool to retrieve Greenplum query result in parallel:

- Wait mode monitor: [src/test/examples/test_parallel_retrieve_cursor_wait.c](https://github.com/greenplum-db/gpdb/blob/master/src/test/examples/test_parallel_retrieve_cursor_wait.c)

- NoWait mode monitor: [src/test/examples/test_parallel_retrieve_cursor_nowait.c](https://github.com/greenplum-db/gpdb/blob/master/src/test/examples/test_parallel_retrieve_cursor_nowait.c)
