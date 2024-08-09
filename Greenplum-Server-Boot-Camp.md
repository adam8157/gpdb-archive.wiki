# Setting up your development environment

### Setup your GitHub SSH keys

* Refer [Check for existing SSH Keys or Create them](https://docs.github.com/en/enterprise-server@3.0/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)
* Install Git on your machine

### Clone the Greenplum Repository

```bash
mkdir ~/workspace
cd ~/workspace
git clone git@github.com:greenplum-db/gpdb
```

~### Create a fork for Greenplum Repository~(No longer needed)

~* Refer [How to fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo)~
~* Every developer~
  ~* Works on their own fork of Greenplum Repository~
  ~* Creates branch on their own fork~
  ~* Pushes to their own branch~
  ~* Creates a PR against `greenplum-db/gpdb` for review~
  ~* After PR is approved, merges the code to `greenplum-db/gpdb`~

~### Add the remote to your repo~

~```bash~
~cd ~/workspace/gpdb~
~git remote add <some-name> git@github.com:<your-github-userid>/gpdb~
~# Verify the remote to your repo has been added~
~git remote -v~
~```~

### ALL THE EXAMPLES BELOW ARE ON THE BRANCH 6X_STABLE

* Switch to branch 6X_STABLE to continue the rest of the work

```bash
cd ~/workspace/gpdb
git checkout 6X_STABLE
```

### Install dependencies for your operating systems

* [macOS](https://github.com/greenplum-db/gpdb/blob/master/README.macOS.md)
* [Linux Distributions](https://github.com/greenplum-db/gpdb/blob/master/README.Linux.md)

### Configure, Compiling and Installing Greenplum Binaries

* Configure
  
  Note: `--prefix` determines where the Greenplum binaries will be installed, so please ensure you have write permission
  on the directory provided.
  There may be errors due to missing libraries during the below steps, please keep a note of them. It will help if you can raise
  a PR to update the dependencies section to include the libraries into the installation scripts.
  
  ```bash
  # To enable debug and assert symbols: (If you want to attach to the database processes and step through the code)
  cd ~/workspace/gpdb
  ./configure --prefix=/usr/local/gpdb<version> --with-python --disable-orca -enable-cassert --enable-debug --enable-depend --enable-tap-tests --without-zstd --disable-gpfdist --disable-gpcloud CFLAGS='-fno-omit-frame-pointer -O0 -pthread -g -g3'

  ./configure --with-perl --with-python --prefix=/usr/local/gpdb --without-zstd --disable-gpfdist --disable-gpcloud --enable-debug --enable-cassert
  ```

* Compile and Install
  
  Setup an alias to `gmake` if it doesn't exist
  
  ```bash
  gmake --version
  alias gmake=`which make`
  ```
  
  ```bash
  cd ~/workspace/gpdb
  # For bear 2.x use: 
  bear --append gmake -s -j8 install --output-sync
  # For bear 3.x use:
  bear --append -- gmake -s -j8 install --output-sync
  ```
* After the successful completion of the above commands, you should see a compile_commands.json file in the ~/workspace/gpdb directory

```bash
ls ~/workspace/gpdb/compile_commands.json
```

### (Optional) Set up an IDE of your choice. The below lists the steps to set up CLion

* [Download and Install CLion for your Operating System](https://www.jetbrains.com/clion/download)
* Start CLion
* (Instead of New Project) Navigate and open the file `compile_commands.json` created in previous step to import the Greenplum
  Project. It will start importing the project and index it, check the bottom of CLion window it should show the progress.
* Search Google for CLion Reference Card for command shortcut

### Now let's create a Greenplum Database cluster

* Refer [gpdemo README for details](https://github.com/greenplum-db/gpdb/tree/master/gpAux/gpdemo)

```bash
cd ~/workspace/gpAux/gpdemo
# Source the Greenplum Environment Variables & demo cluster environment
source /usr/local/gpdb<version>/greenplum_path.sh && source gpAux/gpdemo/gpdemo-env.sh
make create-demo-cluster
```

### Connect to the cluster and verify if it works

```sql
psql
SELECT 1;
?column?
----------
        1
```

### Building Postgres
```bash
./configure --prefix=/usr/local/pgsql -enable-cassert --enable-debug --enable-depend --enable-tap-tests CFLAGS='-ggdb3 -O0 -fno-omit-frame-pointer'
make -j16 -s && make install -s
export PATH=/usr/local/pgsql/bin:$PATH
rm -rf /usr/local/pgsql/data && initdb -D /usr/local/pgsql/data
pg_ctl (start|restart|stop) -D /usr/local/pgsql/data -l /tmp/logfileEnable cores:
ulimit -c unlimited; mkdir /tmp/cores; sudo sh -c 'echo "/tmp/cores/core.%e.%p.%s" > /proc/sys/kernel/core_pattern'
```

### Enable Cores
```bash
ulimit -c unlimited; mkdir /tmp/cores; sudo sh -c 'echo "/tmp/cores/core.%e.%p.%s" > /proc/sys/kernel/core_pattern'
```

### Common Issues
Additional PERL/Python settings may be necessary depending on the OS env.
* Error 1
```bash
Traceback (most recent call last):
  File "/usr/local/gpdb7/bin/gpstop", line 9, in <module>
    from gppylib.mainUtils import *
  File "/usr/local/gpdb7/lib/python/gppylib/mainUtils.py", line 28, in <module>
    from gppylib.commands import gp, unix
  File "/usr/local/gpdb7/lib/python/gppylib/commands/gp.py", line 20, in <module>
    from gppylib.db import dbconn
  File "/usr/local/gpdb7/lib/python/gppylib/db/dbconn.py", line 15, in <module>
    from gppylib.commands.unix import UserId
  File "/usr/local/gpdb7/lib/python/gppylib/commands/unix.py", line 17, in <module>
    from gppylib.commands.base import *
  File "/usr/local/gpdb7/lib/python/gppylib/commands/base.py", line 32, in <module>
    from pg import DB
  File "/opt/homebrew/lib/python3.9/site-packages/pg/__init__.py", line 3
    async,
    ^
from .core import (
SyntaxError: invalid syntax
20211206:18:24:51:047387 gpinitsystem:ZZ-MacAir:huansongfu-[FATAL]:-Error from Greenplum instance shutdown, check log files Script Exiting!
========================================
gpinitsystem returned: 1
========================================
```
Solution: try to pip3 uninstall pg and do pip3 install pygresql

* Error 2
```bash
20211206:19:16:27:078497 gpstop:ZZ-MacAir:huansongfu-[CRITICAL]:-gpstop failed. (Reason='module 'pgdb' has no attribute 'OperationalError'') exiting...
```
Solution: this is due to different python versions being run on the master/segments. To get around this, try adding the desired python path to the shell rc file eg: add PATH=/usr/local/bin:$PATH to ~/.bashrc

### References 
* https://github.com/greenplum-db/gpdb/wiki/ORCA-Training-Boot-Camp#setting-up-your-development-environment)
* https://github.com/greenplum-db/gpdb/blob/master/README.md
* https://www.postgresql.org/docs/12/install-procedure.html


# Familiarize with Server Components
Greenplum Server encompasses various components. Based on your area of focus feel free to explore specific topics of your choice from below
## SQL Commands
* Each command (statement) has a data-structure
  * Refer to gram.y to see how we directly create these from the grammar
  * Populated in the parse and analyze stage
  * Eg: AlterTableStmt
* These data structures are passed to certain routines in src/backend/commands
  * Eg: CreatedbStmt gets passed to createdb(): CREATE DATABASE operation

## Storage
* [Table AM interface](https://www.postgresql.org/docs/12/tableam.html) for relation files
  * src/backend/access/{heap|AO|AOCO}
  * For a canonical implementation of the interface
  * [Mailing list](https://www.postgresql.org/message-id/flat/99fefcc5-8320-a5d1-5d6d-cbe339a2f151%40ww-it.cn#1b03cf483c1518b2d723f9fb11251be7)
  * PG 12 onwards
  * Heavily documented in code: src/include/access/tableam.h
  * Implemented by heap (PG), AO (GP) and AOCO (GP)
  * Also worthwhile looking at [Zedstore](https://github.com/greenplum-db/postgres/tree/zedstore)
  * Look at implementations of scan and insert as a good starting point.
  * Dummy implementation: https://github.com/michaelpq/pg_plugins/tree/main/blackhole_am
* Storage manager
  * Lowest layer of storage - all filesystem operations go through here
  * smgr.c/h
* Read [chapter 69](https://www.postgresql.org/docs/12/storage.html)
  * Physical location of a file: pg_relation_filepath()
  * Use tree command for listing files and visualizing dir structure
  * [Tablespaces](https://www.postgresql.org/docs/12/manage-ag-tablespaces.html)

## WAL
* 2 main purposes: crash recovery and replication
* Peripheral purposes: backup & restore (includes PITR)
* Extremely well documented in docs and code
* Read from documentation -> README -> code
* Read [chapter 29 of official documentation](https://www.postgresql.org/docs/12/wal.html)
* src/backend/access/transam/README
  * Read from “Write-Ahead Log Coding” up to “Transaction Emulation during Recovery”
* [Presentation on WAL internals + archiving](https://docs.google.com/presentation/d/1NPcpYoHEb5lo-FnZ9hcbI7woZzDUz7U_1ZAsHGlirkE/edit?usp=sharing)
  * Anatomy of a WAL record
  * StartupXLOG() - key routine of the WAL recovery process (aka the “startup” process)
  * WaitForWALToBecomeAvailable() - State machine used to cycle through sources of WAL
* Imp skill: Reading WAL files
  * [pg_waldump](https://www.postgresql.org/docs/12/pgwaldump.html) (pg_xlogdump in earlier versions) to inspect WAL files
* WAL reader/writer infrastructure:
  * Pretty confusing: Multiple functions/routines all named similar but perform different tasks
  * Mainly look at xlogreader.h, xloginsert.c to see interface
* Redo functions
  * Function that implements the replay logic for a WAL record
  * Of the form: <resource_manager>_redo (E.g. xlog_redo(), btree_redo() etc)
  * Each function is a large switch-case (switch() {case record_typei: …; case ...})
  * Each record type is captured as a macro
* Desc functions
  * WAL record print logic leveraged by pg_waldump
  * src/backend/rmgrdesc - has one file/resource manager
* [Lots of important GUCs!](https://www.postgresql.org/docs/12/runtime-config-wal.html)

## Backup & Restore
* Read [chapter 25](https://www.postgresql.org/docs/12/backup.html)
  * A bit of a mixed bag of very important topics
  * pg_dump and pg_restore - logical backups
  * Low level API used for basebackup - physical backups
  * Timelines
  * Continuous archiving and PITR

## Wal Replication
* Read [Chapter 26](https://www.postgresql.org/docs/12/high-availability.html) upto hot standby
  * Tread lightly! There are significant differences in terms of what’s supported in GP and special behavior for coordinator <-> standby coordinator
  * Streaming replication
  * Synchronous commit
* [Lots of important GUCs!](https://www.postgresql.org/docs/12/runtime-config-replication.html)

## Transaction Management
* Read [Chapter 13](https://www.postgresql.org/docs/12/runtime-config-replication.html)
  * Isolation levels
  * Explicit locking
  * Critical to form expectations from the documentation
  * Feel free to skip SERIALIZABLE isolation (not supported in GP)
* EXHAUSTIVE: src/backend/access/transam/README
* Must read: [Blog post](https://brandur.org/postgres-atomicity) for the best explanation of MVCC
  * Discusses quite a lot of internals as well
  * Nice to read/contrast along with the README
* Read some of the src/test/isolation tests to validate expectations
* Very imp GUC: gp_select_invisible to see dead rows!
* [Distributed snapshots & GDD presentation](https://www.youtube.com/watch?v=wUNnzGaJgEE&t=230s) - Asim, Hubert
* 2PC (Two-phase commit/abort)
  * Form expectations about the [prepared transaction interface](https://www.postgresql.org/docs/12/sql-prepare-transaction.html) in Postgres
  * Explained well in src/backend/access/transam/README
  * Also see src/backend/access/transam/twophase.c
* Best way to inspect the phases of a 2PC:
  * set client_min_messages to DEBUG5; and inspect the flow of events
* [Presentation on transam and hot standby](https://docs.google.com/presentation/d/1TifI2DzuaKno9ZSvuKeUkhBVeQKALH4mtT0_AUmmgXM/edit?usp=sharing)
  * MVCC
  * Prepared transactions
  * Distributed transactions
  * 2PC
* Dtx recovery process
  * Inspect what recovery happens to 2P transactions in PG first! (see StartupXLOG())
* Lock internals
  * Ensure you have read [chapter 13.3](https://www.postgresql.org/docs/12/explicit-locking.html) first
  * src/backend/storage/lmgr/README
    * Low level locks - such as spinlocks, LWLocks
    * User facing locks
    * Lock shmem and backend local data-structures (LOCK, PROCLOCK, LOCALLOCK etc)
  * Good idea to see process internals while we are here
    * src/include/storage/proc.h
    * src/include/storage/lmgr/proc.c
  * See how hash tables are implemented: src/backend/utils/hash/dynahash.c
    * As they are how lock tables are implemented

## Other Reference Material
* Great book on the C language: https://www.amazon.com/Primer-Plus-6th-Developers-Library/dp/0321928423
* Probably the best Linux Programming Interface reference out there
  * https://mwatler.github.io/unx511/The%20Linux%20Programming%20Interface%20-%20A%20Linux%20and%20UNIX%20System%20Programming%20Handbook.pdf
* https://man7.org/training/index.html
* https://github.com/Sunt-ing/database-system-readings
* https://www.interdb.jp/pg/



# Writing Tests
## Regress tests
* Located in src/test/regress
* Make change to sql/test.sql or input/test.out
  * E.g. @abs_srcdir@ (see struct replacements)
  * Put test in input as opposed to sql dir in case the test needs variable substitution
* Record expected output in answer file expected/test.out or output/test.out.
* When test is run, output in results/test.out will be smart diffed against answer file
  * Automatically ignoring sort order for rows if order by is not specified
  * Regex substitutions/ignores supplied in init file, test file
  * Try out perl regex here: https://regex101.com/r/uK4mH6/1
  * Keep in mind that substitutions in query output (vs. error message output) can affect column width, resulting in annoying whitespace diffs
    * Use regex_replace(...) in this case. That way the substitution is done server-side
  * Use vimdiff <expected> <results> to update expected answer file
  * Smart diff (Refer: [atmsort.pl](http://atmsort.pl/), [gpdiff.pl](http://gpdiff.pl/))
* Running one or more regress tests serially:
    ```bash
    make && make install
    ./pg_regress --init-file=init_file --load-extension=gp_inject_fault first_test second_test …
    ```
* Running everything:
  * make installcheck
* Small construct to repro flaky tests locally:
   ```bash
   for i in {1..10}; do    ./pg_regress --init-file=../regress/init_file --load-extension=gp_inject_fault <test name>; if [ $? -ne 0 ]; then    break; fi; done
   ```
* UAO tests: Enable you to test the same cases for both AO and AOCO tables w/ just one file (input/uao_ddl|dml/test.source).
  @amname@ is interpolated in these tests.
  Please set:
    ```
    create schema test_testname_@amname@;
    set default_table_access_method = @amname@;
    SET search_path="$user",test_mytest_@amname@,public;
    -- create objects like the following:
    CREATE TABLE test_mytesttable@amname@(i int, j int DEFAULT 2) WITH (appendonly=true) DISTRIBUTED BY (j);
    ...
    ```
And then add them to the schedule as follows: `test: uao_dml|ddl/testname_row` and `test: uao_dml|ddl/testname_column`
## Isolation2 tests
* located in src/test/isolation2
* Very similar to regress tests
* Regress syntax augmented with syntactic sugar to support multi-session tests
  * Refer to class SQLIsolationTestCase for documentation
* Neat: retcode to capture the return code from running an external binary
* Gotchas:
  * [UDF line terminators in isolation2 tests]. (https://vmware.slack.com/archives/C3B50AXB3/p1615502384052400)
  * ! (isolation2) vs \! (regress) for invoking external commands
  * Parser for isolation2 is very primitive so some psql style commands may not work.
* Running tests:
```bash
make & make install # inside src/test/regress first
make & make install # inside src/test/isolation2
./pg_isolation2_regress --init-file=../regress/init_file --init-file=init_file_isolation2 --load-extension=gp_inject_fault [test_names | --schedule = schedule]
```
* Run everything:
```bash
make installcheck
```

## Fault Injector tests
* gp_inject_fault module used heavily to cover hard-to-traverse code paths
  * But can be manipulated programmatically
  * Especially error conditions
  * Or to test in the face of concurrency
  * Used to suspend execution at a certain point in the code, akin to a breakpoint
* Refer to the README in gpcontrib/gp_inject_fault
* If a test uses fault injection, we can’t run it in parallel with another test
* There are version differences between 5X and 6X+ fault injection
  * 5X needs slightly more work
  * Refer to a commit that added a fault-injector test for boilerplate: https://github.com/greenplum-db/gpdb/commit/5c18e4fbad4eaef67f42d0de0714a985396e18e9

## TAP tests
* When will I need to touch one?
  * Are you changing WAL related code?
  * Or utilities?
  * Do you need to test replication? 
* You don’t need to know Perl!
  * Very easy to copy-pasta existing tests and constructs
* Read [chapter 32.4](https://www.postgresql.org/docs/12/regress-tap.html) on how to run these tests
* Setup Perl interpreter in your IDE for navigation and call hierarchy
* Look at [PostgresNode.pm](http://postgresnode.pm/) - main class and routines
  * Very well documented