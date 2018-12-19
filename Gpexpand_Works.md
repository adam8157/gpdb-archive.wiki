Below is the status of Greenplum Database version 6 expand project leveraging all the latest code such as jump consistent hash.  So far we think with all of this work, expand on 6 will be better than on 5 because it will be more available than GP5 expand and have less data shuffling.  

### What will work during an expand 
* Proportional data shuffling with new number 
* New database connections
* Query with Planner
* Automatic fallback to Planner from ORCA 
* DDL will give error (expansion errormessage ) during initial catalog copy stage (phase 1) otherwise DDL works during expand
* External Tables, Foreign tables and FDW
* PL/X will work assuming binaries are in place
* Gpload, gpreload
* VACUUM

### What will not work during an expand phase 1
* A set of utilities will be disabled during expand: gpconfig, gpcheck, gpcheckcat, gppkg,
* DDL commands

### What will not work during an expand phase 1 and 2
* A set of utilities will be disabled during expand: upgrade, gpbackup
* 2 expands at same time
* ORCA (ORCA team has plan to enable in future)

### Required for GP6.0 Beta
* Function for utilities to validate that expand is running and calling from above utilities that are not supported (function to be provided by MPP team, cluster management team to utilize)
Validate gpstop, gpstart behavior (cluster management)
* gprecoverseg 
* gpstate update to show expand state
* pre-expand upgrade (6 to 6)
* post-expand upgrade (6 to 6)

### Required for GP6.0 GA
* Upgrade from 5 to 6 (hash method, numsegments?)

### Optimizations Remaining
* Minimize locking and potential for rollback introducing new ALTER TABLE EXPAND TABLE (current feature already working without this optimization)
* Shrink a cluster
