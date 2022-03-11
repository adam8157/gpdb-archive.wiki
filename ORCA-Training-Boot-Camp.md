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

### Create a fork for Greenplum Repository

* Refer [How to fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
* Every developer
  * Works on their own fork of Greenplum Repository
  * Creates branch on their own fork
  * Pushes to their own branch
  * Creates a PR against `greenplum-db/gpdb` for review
  * After PR is approved, merges the code to `greenplum-db/gpdb`

### Add the remote to your repo

```bash
cd ~/workspace/gpdb
git remote add <some-name> git@github.com:<your-github-userid>/gpdb
# Verify the remote to your repo has been added
git remote -v
```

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
  export CFLAGS="-fno-omit-frame-pointer -O0 -pthread -g -g3 $CFLAGS"
  ./configure --with-perl --with-python --prefix=/usr/local/gpdb --without-zstd --disable-gpfdist --disable-gpcloud --enable-debug --enable-cassert
  ```
  
  OR
  
  ```bash
  # To build with standard optimization
  cd ~/workspace/gpdb
  unset CFLAGS
  ./configure --with-perl --with-python --prefix=/usr/local/gpdb --without-zstd --disable-gpfdist --disable-gpcloud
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
# Source the Greenplum Environment Variables
source /usr/local/gpdb/greenplum_path.sh
# create the cluster with the default configuration as specfied in the Makefile
make cluster
# Source the Greenplum demo cluster environment
source ~/workspace/gpdb/gpAux/gpdemo/gpdemo-env.sh
```

### Connect to the cluster and verify if it works

```sql
psql
SELECT 1;
?column?
----------
        1
```

### Connect to the Greenplum Database backend using IDE and use a breakpoint

* Get the Process Id of the backend

```sql
SELECT pg_backend_pid();
pg_backend_pid
----------------
19214
```

* On CLion, go to: `Run->Attach to Process`, and enter the process id identified above.

[[images/ConnectBackendPidCLion.png]]

* Navigate to function `standard_planner` and set a breakpoint by clicking on a code line at the area indicated below
  (CLion macOS shortcut for searching symbol: Option + Command + O)

[[images/BreakPointEnabledExample.png]]

* Run a query on the database terminal, it should hit the breakpoint set at CLion and the SQL session will wait

```sql
SELECT 1;
```

* You should see something similar on your CLion. Additionally, you can go to the LLDB tab and use LLDB commands
  to print variables etc. Try `p optimizer`

[[images/BackendConnectedBreakpointExample.png]]

Now, you are all set to explore!

---
# Time for some video tutorial to get an overview of ORCA before we go further
[![Orca: A Modular Query Optimizer Architecture for VMware Greenplum](images/ORCA-Video.png)](https://www.youtube.com/watch?v=8NzvZ9X8inM&t=2179s "Orca: A Modular Query Optimizer Architecture for VMware Greenplum")

---

# What is ORCA?

* ORCA is an SQL Query Optimizer
  * Generates one or more query plan alternatives to execute the query
* Based on Cascade Optimization Framework, a top-down optimization
  * Start with the final outcome that you want, and then work down the tree to find the optimal plan that gets you the goal
* Greenplum Database has 2 query optimizers and user can choose either of the optimizer
  1) Legacy planner (inherited from Postgres, with enhancement to make the plan suitable for MPP)
  2) ORCA (Built specifically for Greenplum)
* Chooses the plan with best (cheapest) cost

# What is a Query Plan?

* Sequence of operation which will be performed to retrieve the query results
* Adding EXPLAIN keyword before the query and executing it, will show the Query Plan
* EXPLAIN framework prints the PLANNED STATEMENT in a user-friendly output
* EXPLAIN will not run the query, but will only show the plan.
* The below query plan indicates 2 operation
  * Step 1) Seq Scan --> The Table foo will be scanned on all the Segments
  * Step 2) Gather Motion --> All the scanned data in Step 1 will be Gathered at Master

```sql
EXPLAIN SELECT * FROM foo;
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=0.00..431.00 rows=2 width=12)
   ->  Seq Scan on foo  (cost=0.00..431.00 rows=1 width=12)
```

## Understanding EXPLAIN Plan example above

[[images/ExplainPlanAnnotated.png]]
[[images/BlockDiagramExplainPlanAnnotated.png]]

## Read More on EXPLAIN

https://www.postgresql.org/docs/current/using-explain.html

# Exercise:

1. Run a query using ORCA and Legacy planner, spot out differences between the plan
2. Find out in which file enum T_SeqScan defined
3. What are the other enums which has Scan in them (T_xxxxScan) in Plan nodes
4. Try out few setups and queries which uses Index Scan, Bitmap Scan, External Scan, etc.
5. What is the difference between EXPLAIN and EXPLAIN ANALYZE? What more information does EXPLAIN ANALYZE show?
6. Open 2 terminals, and _DO NOT_ connect to the database
   1. List the processes on your system which has both `postgres` and `con` in them
      Ex: On macOS, run the command `ps -ef | egrep postgres | egrep con`
   2. Start a `psql` session, and then run the command on the other terminal to the list the processes. Do you see any entries?
   3. On the `psql session`, now run `SELECT pg_backend_pid()` and list the processes
      1. Do you see a process with the same pid as listed by `SELECT pg_backend_pid()`?
      2. Run the query `SELECT * from pg_stat_activity` and see the value of `sess_id` column. Does it match with `conXX` number on the other terminal?
         1. Read about the `pg_stat_activity` catalog table.
      3. On what port is the process listed by `pg_backend_pid` running?
         1. Is that port representing the process at Greenplum Master or Greenplum Segment?
            (Hint: Table `gp_segment_configuration` if you want to see which port is associated with which segment)
   4. On the `psql session`, now run the command `CREATE TABLE bootcamp (a int);`
      1. Run the command to list the process, what all ports do you see the process running on? Which segment / master do these port indicate?
      2. Attach to the backend process which you see on the terminal which is running on a segment, and attach to the another process running at master.
      3. Put a breakpoint at `standard_planner`
      4. Run the query `EXPLAIN SELECT * FROM bootcamp;`? Does it hit the breakpoint at the Master Process or the Segment Process?

# What is a high level flow for a query?

[[images/QueryParsingRewritePlanningExecution.png]]

## Read More on Parsing, Rewrite, Planning and Execution

https://www.postgresql.org/docs/current/query-path.html

# How to use ORCA on Greenplum?

```sql
--- Login to the database
02:13 $ psql
Pager usage is off.
Timing is on.
psql (9.4.26)
Type "help" for help.

--- Create any table
CREATE TABLE foo (id int, name text) DISTRIBUTED RANDOMLY;

-- Set the configuration parameter OPTIMIZER to enable / disable use of ORCA
-- optimizer = on; enable ORCA
-- optimizer = off; disable ORCA
-- When ORCA is enabled, if ORCA fails to evaluate a plan, the query will then be sent to Legacy Planner

SET OPTIMIZER=on;

--- **** Pivotal Optimizer (GPORCA) **** indicates that the plan is generated by ORCA
EXPLAIN SELECT * FROM foo;
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=0.00..431.00 rows=2 width=12)
   ->  Seq Scan on foo  (cost=0.00..431.00 rows=1 width=12)
 Optimizer: Pivotal Optimizer (GPORCA)

SET OPTIMIZER=off;

--- **** Postgres query optimizer **** indicates that the plan is generated by Legacy Planner
EXPLAIN SELECT * FROM foo;
                                    QUERY PLAN
-----------------------------------------------------------------------------------
 Gather Motion 2:1  (slice1; segments: 2)  (cost=0.00..596.00 rows=49600 width=36)
   ->  Seq Scan on foo  (cost=0.00..596.00 rows=24800 width=36)
 Optimizer: Postgres query optimizer
```

# What is fallback?

* In cases where ORCA is not able to generate a plan, it may fall back to Legacy Planner to generate a plan.

```sql
--- ORCA is enabled
SHOW OPTIMIZER;
 optimizer
-----------
on

--- Set configuration parameter to see fallback messages (if any)
SET optimizer_trace_fallback=on;

--- **** Optimizer: Postgres query optimizer **** indicates that the plan is generated by Legacy Planner
--- even though ORCA is enabled.
EXPLAIN SELECT * FROM pg_class;
INFO:  GPORCA failed to produce a plan, falling back to planner
DETAIL:  Feature not supported: Queries on master-only tables
                         QUERY PLAN
-------------------------------------------------------------
 Seq Scan on pg_class  (cost=0.00..11.37 rows=437 width=202)
 Optimizer: Postgres query optimizer
```

# Where does Query Parsing and Planning occur?

* Query Parsing and Planning occurs at Greenplum Master (QD, i.e. Query Dispatcher)
  * SQL submitted to **Master** Node
  * **Master** validates SQL and parses query
  * Plan is produced at **Master** by ORCA or Legacy Planner
  * **Master** Node obtains metadata from Catalog and annotates the query plan with metadata that segments need for execution

# Who informs the Segments about the Query Plan?

* **Master** dispatches the plan to the Greenplum Segments (QE, i.e. Query Executor).
* All QE run the same plan.

# MPP Query Flow (Master -> Segments) showing location of Parsing, Query Optimization, Query Dispatch & Query Execution

[[images/QueryParserImage_QueryFlow.png]]

[[images/QueryOptimizerImage_QueryFlow.png]]

[[images/QueryDispatcherImage_QueryFlow.png]]

[[images/QueryExecutorImage_QueryFlow.png]]

# ORCA - Query Life Cycle

[[images/QueryLifeEndToEndORCA.jpg]]

### Visual Representation after each phase for Query Life Cycle

Here is the setup:

```sql
CREATE TABLE FOO (empName text, empId int) DISTRIBUTED BY (empName);
CREATE TABLE BAR (empName text, empLocation text) DISTRIBUTED RANDOMLY;
```

```sql
SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
```

The following trees represent the state of the above sql query during it's life cycle

## (1) Parse Tree

* Incoming SQL query is checked for syntax and is converted to the data structure represented by QUERY node
* Refer to `typedef struct Query` in `parsenodes.h` to understand the meaning of different nodes
* What do we know for the query `EXPLAIN SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';`
  
  * 2 Tables are being joined:
    * `BAR`
    * `FOO`
  * **Join Condition** is:
    * `FOO.empName=BAR.empName`
  * **Filter Condition** is:
    * `FOO.empName='Rambo'`
  * **Projection**: All the Columns of FOO and BAR are requested (or a.k.a projected)
    * `SELECT *`, where `*` represents all the columns.
* If you look at the below parse tree, it's the same SQL query but represented by QUERY node.
  
  * 3 `RTE` are referred in `rtable` list, `RTE` stands for `Range Table Entries`, and it represents the relations
    * You could see the name `:aliasname foo` and `:aliasname bar`. The other members in RTE node are basically the metadata for the table.
    * Note: The `RTE` entries could be the relation which are used in the query, or intermediate relations created by the parser
  * **Join Tree** `:jointree` contains the FROM part of the query (i.e `FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo'` ) where
    * **Join Condition**: Found under the node `:jointree` -> `FROMEXPR` -> `JOINEXPR`
      * `larg` or left argument is the relation referred by `RTE 1`, i.e FOO
      * `rarg` or right argument is the relation referred by `RTE 2`, i.e BAR
      * `rtindex` is the index into the `rtable` list which contains `RTE`
      * `quals` containing `OPEXPR` is the join condition which refers to `FOO.empName=BAR.empName`
        * `OPEXPR` contains `args` which has 2 `VARS`
        * `:varno 1` identifies which RTE this column / variable is coming from, in this case RTE at index 1, i.e FOO
        * `:varno 2` identifies which RTE this column / variable is coming from, in this case RTE at index 2, i.e BAR
        * `varattno 1` indicates the first column for `FOO`, check `:colnames ("empname" "empid")` in `RTE`  for Foo
        * `varattno 1` indicates the first column for `BAR`, check `:colnames :colnames ("empname" "emplocation")` in `RTE` for BAR
        * So basically `FOO INNER JOIN BAR on FOO.empName=BAR.empName`
    * **Filter Condition** under `:jointree`: `quals` under `FROMEXPR` contains `OPEXPR` which is the filter condition where
      * `OPEXPR` contains `args` which has
        * 1 VAR corresponding to `varno 1`, `varattno 1` which is FOO.empName
        * 1 CONST (Constant) corresponding to `'Rambo'`
        * So, basically `FOO.empName='Rambo'`
  * **Projection / Target List** contains the columns projected in the query `SELECT *`
    * Refer to the `:targetList` containing references to `varno 3`. Target List refers to columns output by this node
    * It has 4 entries for the columns, varattno 1 to 4.
    * `varno 3` refers to the RTE at index 3 i.e `:aliasname unnamed_join` in `rtable` list
    * `aliasname unnamed_join` contains the columns `:colnames ("empname" "empid" "empname" "emplocation")`
    * Parser created this entry to represent the join between FOO and BAR.
  * So, in this case, `Join Tree`, `Projection / Target List` node explained above are the primary objects which contains references to other supporting members like `rtable`

The SQL is equivalent to the Parse Tree, just converted into a QUERY Node. In order to view the parse tree, do the following:

```sql
set debug_print_parse=on;
set client_min_messages=log;
SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
```

<details>
  <summary><b>Click to expand! Parse Tree</b></summary>

```js
parse tree:
DETAIL:     {QUERY
   :commandType 1
   :querySource 0
   :canSetTag true
   :utilityStmt <>
   :resultRelation 0
   :hasAggs false
   :hasWindowFuncs false
   :hasSubLinks false
   :hasDynamicFunctions false
   :hasFuncsWithExecRestrictions false
   :hasDistinctOn false
   :hasRecursive false
   :hasModifyingCTE false
   :hasForUpdate false
   :cteList <>
   :rtable (
      {RTE
      :alias <>
      :eref
         {ALIAS
         :aliasname foo
         :colnames ("empname" "empid")
         }
      :rtekind 0
      :relid 124170
      :relkind r
      :lateral false
      :inh true
      :inFromCl true
      :requiredPerms 2
      :checkAsUser 0
      :selectedCols (b 10 11)
      :modifiedCols (b)
      :forceDistRandom false
      :securityQuals <>
      }
      {RTE
      :alias <>
      :eref
         {ALIAS
         :aliasname bar
         :colnames ("empname" "emplocation")
         }
      :rtekind 0
      :relid 124176
      :relkind r
      :lateral false
      :inh true
      :inFromCl true
      :requiredPerms 2
      :checkAsUser 0
      :selectedCols (b 10 11)
      :modifiedCols (b)
      :forceDistRandom false
      :securityQuals <>
      }
      {RTE
      :alias <>
      :eref
         {ALIAS
         :aliasname unnamed_join
         :colnames ("empname" "empid" "empname" "emplocation")
         }
      :rtekind 2
      :jointype 0
      :joinaliasvars (
         {VAR
         :varno 1
         :varattno 1
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 1
         :varoattno 1
         :location -1
         }
         {VAR
         :varno 1
         :varattno 2
         :vartype 23
         :vartypmod -1
         :varcollid 0
         :varlevelsup 0
         :varnoold 1
         :varoattno 2
         :location -1
         }
         {VAR
         :varno 2
         :varattno 1
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 2
         :varoattno 1
         :location -1
         }
         {VAR
         :varno 2
         :varattno 2
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 2
         :varoattno 2
         :location -1
         }
      )
      :lateral false
      :inh false
      :inFromCl true
      :requiredPerms 2
      :checkAsUser 0
      :selectedCols (b)
      :modifiedCols (b)
      :forceDistRandom false
      :securityQuals <>
      }
   )
   :jointree
      {FROMEXPR
      :fromlist (
         {JOINEXPR
         :jointype 0
         :isNatural false
         :larg
            {RANGETBLREF
            :rtindex 1
            }
         :rarg
            {RANGETBLREF
            :rtindex 2
            }
         :usingClause <>
         :quals
            {OPEXPR
            :opno 98
            :opfuncid 67
            :opresulttype 16
            :opretset false
            :opcollid 0
            :inputcollid 100
            :args (
               {VAR
               :varno 1
               :varattno 1
               :vartype 25
               :vartypmod -1
               :varcollid 100
               :varlevelsup 0
               :varnoold 1
               :varoattno 1
               :location 36
               }
               {VAR
               :varno 2
               :varattno 1
               :vartype 25
               :vartypmod -1
               :varcollid 100
               :varlevelsup 0
               :varnoold 2
               :varoattno 1
               :location 48
               }
            )
            :location 47
            }
         :alias <>
         :rtindex 3
         }
      )
      :quals
         {OPEXPR
         :opno 98
         :opfuncid 67
         :opresulttype 16
         :opretset false
         :opcollid 0
         :inputcollid 100
         :args (
            {VAR
            :varno 1
            :varattno 1
            :vartype 25
            :vartypmod -1
            :varcollid 100
            :varlevelsup 0
            :varnoold 1
            :varoattno 1
            :location 66
            }
            {CONST
            :consttype 25
            :consttypmod -1
            :constcollid 100
            :constlen -1
            :constbyval false
            :constisnull false
            :location 78
            :constvalue 9 [ 0 0 0 9 82 97 109 98 111 ]
            }
         )
         :location 77
         }
      }
   :targetList (
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 1
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 3
         :varoattno 1
         :location 7
         }
      :resno 1
      :resname empname
      :ressortgroupref 0
      :resorigtbl 124170
      :resorigcol 1
      :resjunk false
      }
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 2
         :vartype 23
         :vartypmod -1
         :varcollid 0
         :varlevelsup 0
         :varnoold 3
         :varoattno 2
         :location 7
         }
      :resno 2
      :resname empid
      :ressortgroupref 0
      :resorigtbl 124170
      :resorigcol 2
      :resjunk false
      }
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 3
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 3
         :varoattno 3
         :location 7
         }
      :resno 3
      :resname empname
      :ressortgroupref 0
      :resorigtbl 124176
      :resorigcol 1
      :resjunk false
      }
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 4
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 3
         :varoattno 4
         :location 7
         }
      :resno 4
      :resname emplocation
      :ressortgroupref 0
      :resorigtbl 124176
      :resorigcol 2
      :resjunk false
      }
   )
   :withCheckOptions <>
   :returningList <>
   :groupClause <>
   :havingQual <>
   :windowClause <>
   :distinctClause <>
   :sortClause <>
   :scatterClause <>
   :isTableValueSelect false
   :limitOffset <>
   :limitCount <>
   :rowMarks <>
   :setOperations <>
   :constraintDeps <>
   :parentStmtType false
   }
```

</details>

**Exercise**:

1) What are the input parameters to the function `exec_simple_query`? Print them. (Ex: In LLDB you could do : p variable_name)
2) What is `nodeToString` function used for, what all nodes can you print using it? (Ex: In LLDB / GDB you could use it like: p nodeToString(parsetree_list))
   1) Also, try using `p pretty_format_node_dump(nodeToString(parsetree_list))`
      * If the content printed is lengthy, it may be trimmed, you set the following parameter for lldb
        
        ```lldb
        setting set target.max-string-summary-length 10000
        ```
        
        Put it in `~/.lldbinit` so that you don't have to set it every time.
3) Navigate and understand the methods used to parse and rewrite the query? What are the main functions?
4) What is a `:commandType 1`? What are the different values for it?
5) Read about the [query tree](https://www.postgresql.org/docs/current/querytree.html)
6) Write some queries which fails during Parsing, identify the related checks in code for it.
7) Analyze parse tree for `SELECT FOO.empName FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';` and identify the differences with the original query and rationale behind them?
8) What is `:resjunk`, `:vartype`, `:opno`, `:opresulttype` in the parse tree?
9) Play with queries using sort operation (i.e order by column) to see what members in the QUERY node are populated and understand them.
10) Play with queries using limit operation (i.e limit <number>) to see what members in the QUERY node are populated and understand them.
11) Write queries on the catalog table hinted below and see how you could correlate the information in the parse tree for the below entries
    1) `:relid 124176` -> `Relation: pg_class, Column: oid`
    2) `:vartype 25` -> `Relation: pg_type, Column oid`
    3) `:opfuncid 67` -> `Relation: pg_proc, Column oid`
    4) `:opno 98` -> `Relation: pg_operator, Column oid`

## (2) Rewritten Parse Tree

* There is no difference in `Parse Tree` and `Rewritten Parse Tree` in this particular case

In order to view the rewritten parse tree, do the following:

```sql
set debug_print_rewritten=on;
set client_min_messages=log;
SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
```

<details>
  <summary><b>Click to expand! Rewritten Parse Tree</b></summary>

```js
rewritten parse tree:
DETAIL:  (
   {QUERY
   :commandType 1
   :querySource 0
   :canSetTag true
   :utilityStmt <>
   :resultRelation 0
   :hasAggs false
   :hasWindowFuncs false
   :hasSubLinks false
   :hasDynamicFunctions false
   :hasFuncsWithExecRestrictions false
   :hasDistinctOn false
   :hasRecursive false
   :hasModifyingCTE false
   :hasForUpdate false
   :cteList <>
   :rtable (
      {RTE
      :alias <>
      :eref
         {ALIAS
         :aliasname foo
         :colnames ("empname" "empid")
         }
      :rtekind 0
      :relid 124170
      :relkind r
      :lateral false
      :inh true
      :inFromCl true
      :requiredPerms 2
      :checkAsUser 0
      :selectedCols (b 10 11)
      :modifiedCols (b)
      :forceDistRandom false
      :securityQuals <>
      }
      {RTE
      :alias <>
      :eref
         {ALIAS
         :aliasname bar
         :colnames ("empname" "emplocation")
         }
      :rtekind 0
      :relid 124176
      :relkind r
      :lateral false
      :inh true
      :inFromCl true
      :requiredPerms 2
      :checkAsUser 0
      :selectedCols (b 10 11)
      :modifiedCols (b)
      :forceDistRandom false
      :securityQuals <>
      }
      {RTE
      :alias <>
      :eref
         {ALIAS
         :aliasname unnamed_join
         :colnames ("empname" "empid" "empname" "emplocation")
         }
      :rtekind 2
      :jointype 0
      :joinaliasvars (
         {VAR
         :varno 1
         :varattno 1
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 1
         :varoattno 1
         :location -1
         }
         {VAR
         :varno 1
         :varattno 2
         :vartype 23
         :vartypmod -1
         :varcollid 0
         :varlevelsup 0
         :varnoold 1
         :varoattno 2
         :location -1
         }
         {VAR
         :varno 2
         :varattno 1
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 2
         :varoattno 1
         :location -1
         }
         {VAR
         :varno 2
         :varattno 2
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 2
         :varoattno 2
         :location -1
         }
      )
      :lateral false
      :inh false
      :inFromCl true
      :requiredPerms 2
      :checkAsUser 0
      :selectedCols (b)
      :modifiedCols (b)
      :forceDistRandom false
      :securityQuals <>
      }
   )
   :jointree
      {FROMEXPR
      :fromlist (
         {JOINEXPR
         :jointype 0
         :isNatural false
         :larg
            {RANGETBLREF
            :rtindex 1
            }
         :rarg
            {RANGETBLREF
            :rtindex 2
            }
         :usingClause <>
         :quals
            {OPEXPR
            :opno 98
            :opfuncid 67
            :opresulttype 16
            :opretset false
            :opcollid 0
            :inputcollid 100
            :args (
               {VAR
               :varno 1
               :varattno 1
               :vartype 25
               :vartypmod -1
               :varcollid 100
               :varlevelsup 0
               :varnoold 1
               :varoattno 1
               :location 36
               }
               {VAR
               :varno 2
               :varattno 1
               :vartype 25
               :vartypmod -1
               :varcollid 100
               :varlevelsup 0
               :varnoold 2
               :varoattno 1
               :location 48
               }
            )
            :location 47
            }
         :alias <>
         :rtindex 3
         }
      )
      :quals
         {OPEXPR
         :opno 98
         :opfuncid 67
         :opresulttype 16
         :opretset false
         :opcollid 0
         :inputcollid 100
         :args (
            {VAR
            :varno 1
            :varattno 1
            :vartype 25
            :vartypmod -1
            :varcollid 100
            :varlevelsup 0
            :varnoold 1
            :varoattno 1
            :location 66
            }
            {CONST
            :consttype 25
            :consttypmod -1
            :constcollid 100
            :constlen -1
            :constbyval false
            :constisnull false
            :location 78
            :constvalue 9 [ 0 0 0 9 82 97 109 98 111 ]
            }
         )
         :location 77
         }
      }
   :targetList (
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 1
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 3
         :varoattno 1
         :location 7
         }
      :resno 1
      :resname empname
      :ressortgroupref 0
      :resorigtbl 124170
      :resorigcol 1
      :resjunk false
      }
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 2
         :vartype 23
         :vartypmod -1
         :varcollid 0
         :varlevelsup 0
         :varnoold 3
         :varoattno 2
         :location 7
         }
      :resno 2
      :resname empid
      :ressortgroupref 0
      :resorigtbl 124170
      :resorigcol 2
      :resjunk false
      }
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 3
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 3
         :varoattno 3
         :location 7
         }
      :resno 3
      :resname empname
      :ressortgroupref 0
      :resorigtbl 124176
      :resorigcol 1
      :resjunk false
      }
      {TARGETENTRY
      :expr
         {VAR
         :varno 3
         :varattno 4
         :vartype 25
         :vartypmod -1
         :varcollid 100
         :varlevelsup 0
         :varnoold 3
         :varoattno 4
         :location 7
         }
      :resno 4
      :resname emplocation
      :ressortgroupref 0
      :resorigtbl 124176
      :resorigcol 2
      :resjunk false
      }
   )
   :withCheckOptions <>
   :returningList <>
   :groupClause <>
   :havingQual <>
   :windowClause <>
   :distinctClause <>
   :sortClause <>
   :scatterClause <>
   :isTableValueSelect false
   :limitOffset <>
   :limitCount <>
   :rowMarks <>
   :setOperations <>
   :constraintDeps <>
   :parentStmtType false
   }
)
```

</details>

**Exercise**:

1) Write a SQL query where you see a difference in `Parse Tree` and `Rewritten Parse Tree`?

## (3) Query DXL

Note: Instead of rewritten parse tree, will use the term `query tree` going forward.

* At a high level, the process is,
  
  1) Create an equivalent CDXLNode representation of the query tree Nodes bottom up.
  2) The Serialization helpers, ex: `CDXLTableDescr.cpp` to enable writing to the minidump file if `optimizer_minidump=always`
  3) The Deserialization helpers, ex: as listed in `CParseHandlerTableDescr.cpp` to enable reading from the minidump file
* Why Query DXL representation?
  
  * The intent is to allow pluggable interface for ORCA,i.e. if a xml file (i.e. minidump file) containing the serialized representation of the query is provided, one does not need
    a running database to generate the plan.
  * It could be plugged to any database provided the translating functions (i.e. query tree to dxl and dxl to planned statement) are written for the database.
* The file `CTranslatorQueryToDXL.cpp` as the name suggest, it contains the driving code for `query tree to dxl translation`.
* `Query Tree` To `DXL` translation is invoked via `COptTasks::OptimizeTask` by calling `query_to_dxl_translator->TranslateQueryToDXL();`
* In `COptTasks::OptimizeTask`, prior to translating the query tree into dxl representation, the query tree is sent for Normalization while creating the object for `query_to_dxl_translator`. During normalization the following modification to the query tree are done:
  
  * Flattening join alias vars
  * Converting Distinct clause to Grouping clause
  * Pulling up Having clause into a Select
  * Normalization of Group by and Window Operators project list
    Note: Refer to the function: `CQueryMutators::NormalizeQuery`
* The query could be of the types supported by `typedef enum CmdType`, ORCA supports the below 4 and fallbacks to planner for anything else. For the query in consideration the `commandType` is `1`. i.e. `CMD_SELECT`
  
  * CMD_SELECT
    * SELECT (Ex: SELECT * FROM table)
    * CTAS (Ex: CREATE TABLE mytable AS SELECT * FROM yourtable)
  * CMD_DELETE (Ex: DELETE FROM mytable)
  * CMD_UPDATE (Ex: UPDATE mytable SET col=10;)
  * CMD_INSERT (Ex: INSERT INTO mytable SELECT 1)
    Note: Refer to the function: `CTranslatorQueryToDXL::TranslateQueryToDXL()`
* During "Query Tree to DXL Translation" the operators are represented using an `CDXLNode` class object. Refer to `CDXLNode.cpp` for available constructors.
* For the query in consideration, as we noted during `Parse Tree` analysis, `Join Tree` and the `Projection List` were the primary members holding the crux of the query supported by members like `rtable`. In the DXL representation below,
  
  * The content between `<dxl:LogicalSelect>` represent `FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';`
    * The `LogicalSelect` has primarily 2 childs, i.e
      * `<dxl:Comparison` element that represents `FOO.empName='Rambo'`
      * `<dxl:LogicalJoin JoinType="Inner">` element that represents the join condition and relation involved i.e `FOO INNER JOIN BAR on FOO.empName=BAR.empName`
        * `CLogicalJoin` operator and its `JoinType` indicates that it's a join `INNER JOIN`
        * The 1st child is a `LogicalGet` element that indicates its a scan from a table. i.e from `FOO`
        * The 2nd child is another `LogicalGet` element that indicates its a scan from a table. i.e from `BAR`
        * The 3rd child is the `Comparision` element that indicates the join condition. i.e. `ON FOO.empName=BAR.empName`
        * So, it's equivalent to `FOO INNER JOIN BAR on FOO.empName=BAR.empName`
    * Example how CDXLLogicalSelect node is created.
      ```c++
      1. Create a CDXL Operator relevant for the node. The naming convention is CDXL<Operator>. ex: CDXLLogicalSelect, CDXLScalarComp, etc.
             CDXLNode *select_dxlnode = GPOS_NEW(m_mp) CDXLNode(m_mp, GPOS_NEW(m_mp) CDXLLogicalSelect(m_mp));
      2. Add CDXLNode representation of the childs 
             select_dxlnode->AddChild(condition_dxlnode); // condition_dxlnode has been created earlier
             select_dxlnode->AddChild(dxlnode); // dxlnode has been created earlier
      So, basically create the DXL Representation bottom-up, i.e Create child CDXLNode and then append them to parent CDXLNode
      ```
  * The dxl content between `<dxl:OutputColumns>` and `</dxl:OutputColumns>` is the projection / target list corresponding to `SELECT *`
    * The projection list contains 4 columns in query tree which is represented here in dxl representation. (FOO and BAR has 2 user columns each, so total 4)
    * `OutputColumns` element is on top of the `LogicalSelect` and filters out only the required 4 columns as per the query.
      * A table may have multiple columns and it has several system columns like `ctid`, `xmin`, `xmax`, `cmax`, `tableoid` and `gp_segment_id` which in this are not projected, so they should be excluded.
* If the GUC `optimize_minidump=always` is not set, the Query Tree is converted to the CDXLNode Representation only. It's not serialized to the file like below.
* The minidump file also contains the Serialized Plan and Serialized Metadata Sections which are not shown below.

In order to view the below serialized DXL Representation (generate the minidump) of the query tree, do the following:

```sql
--- 1. Set the GUC which will serialize the CDXLNode's
set optimizer_minidump=always;
--- 2. Run the query which you need to dump to a file a.k.a minidump file
SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
--- 3. After the query is executed, go to the directory $COORDINATOR_DATA_DIRECTORY/minidumps or
--- $MASTER_DATA_DIRECTORY/minidumps. You should see the latest file of the name Minidump_XXXXXXXX_XXXXXX_XX_XX.mdp.
--- If you view the file using xmllint --format Minidump_XXXXXXXX_XXXXXX_XX_XX.mdp, it should show you the Serialized Query DXL Tree.
```

<details>
  <summary><b>Click to expand! DXL Representation of Query Tree</b></summary>

```xml
DXL Representation of Query Tree
<dxl:Query>
    <dxl:OutputColumns>
        <dxl:Ident ColId="1" ColName="empname" TypeMdid="0.25.1.0"/>
        <dxl:Ident ColId="2" ColName="empid" TypeMdid="0.23.1.0"/>
        <dxl:Ident ColId="10" ColName="empname" TypeMdid="0.25.1.0"/>
        <dxl:Ident ColId="11" ColName="emplocation" TypeMdid="0.25.1.0"/>
    </dxl:OutputColumns>
    <dxl:CTEList/>
    <dxl:LogicalSelect>
        <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0">
            <dxl:Ident ColId="1" ColName="empname" TypeMdid="0.25.1.0"/>
            <dxl:ConstValue TypeMdid="0.25.1.0" Value="AAAACVJhbWJv" LintValue="3894216960"/>
        </dxl:Comparison>
        <dxl:LogicalJoin JoinType="Inner">
            <dxl:LogicalGet>
                <dxl:TableDescriptor Mdid="0.124170.1.0" TableName="foo">
                    <dxl:Columns>
                        <dxl:Column ColId="1" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/>
                        <dxl:Column ColId="2" Attno="2" ColName="empid" TypeMdid="0.23.1.0" ColWidth="4"/>
                        <dxl:Column ColId="3" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/>
                        <dxl:Column ColId="4" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/>
                        <dxl:Column ColId="5" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/>
                        <dxl:Column ColId="6" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/>
                        <dxl:Column ColId="7" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/>
                        <dxl:Column ColId="8" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/>
                        <dxl:Column ColId="9" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/>
                    </dxl:Columns>
                </dxl:TableDescriptor>
            </dxl:LogicalGet>
            <dxl:LogicalGet>
                <dxl:TableDescriptor Mdid="0.124176.1.0" TableName="bar">
                    <dxl:Columns>
                        <dxl:Column ColId="10" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/>
                        <dxl:Column ColId="11" Attno="2" ColName="emplocation" TypeMdid="0.25.1.0" ColWidth="8"/>
                        <dxl:Column ColId="12" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/>
                        <dxl:Column ColId="13" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/>
                        <dxl:Column ColId="14" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/>
                        <dxl:Column ColId="15" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/>
                        <dxl:Column ColId="16" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/>
                        <dxl:Column ColId="17" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/>
                        <dxl:Column ColId="18" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/>
                    </dxl:Columns>
                </dxl:TableDescriptor>
            </dxl:LogicalGet>
            <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0">
                <dxl:Ident ColId="1" ColName="empname" TypeMdid="0.25.1.0"/>
                <dxl:Ident ColId="10" ColName="empname" TypeMdid="0.25.1.0"/>
            </dxl:Comparison>
        </dxl:LogicalJoin>
    </dxl:LogicalSelect>
</dxl:Query>
```

</details>

**Exercise**:

1) Create a minidump file for the query: `SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';` and review the contents
   
   1) Does the minidump file also contain the Plan and Metadata? Review the metadata section in the minidump file to understand the information captured.
2) Review the method `CTranslatorScalarToDXL::CreateScalarCmpFromOpExpr` to see how a GPDB OpExpr is converted to a CDXLNode representation
3) Stop the database, and run the query using the minidump file generated in step 1)
   
   ```bash
   cd ~/workspace/gpdb/src/backend/gporca
   cmake -GNinja -D CMAKE_BUILD_TYPE=Debug -H. -Bbuild.debug
   ninja -C build.debug/
   cd build.debug
   ./server/gporca_test -d $COORDINATOR_DATA_DIRECTORY/minidumps/<minidump_file_name> -T 101001
   ```
   
   Note: -T 101001 or `EopttracePrintPlan` prints the Physical Plan for the query in minidump. Refer to `libnaucrates/include/naucrates/traceflags/traceflags.h` for viewing the traceflags available.
4) What are traceflags? Can you run the minidump again to print the Algebrized query too? (Hint: `EopttracePrintQuery`)
5) Review `COptimizer::PdxlnOptimize`, if `optimizer_minidump=always` is set, where does the serialization to dxl occur? (Attach a breakpoint to view)

## (4) Algebrized query

* In Algebrization phase `COptimizer::PdxlnOptimize` calls `CTranslatorDXLToExpr::PexprTranslateQuery` to convert the DXLNode representation to an Expression
  
  * There are no transformation rules applied during this translation to simplfy the query. It is a 1-to-1 representation of the DXL Query Tree.
* In ORCA, an Expression is represented by `CExpression` object. Some notes regarding an expression:
  
  * An Expression has an arity, i.e. the number of child expression. In the Algebrized query below `CLogicalSelect` has 2 childs, i.e  `CLogicalNAryJoin` and `CScalarCmp`
  * Expression has childs which are also expressions
  * Expression with 0 childs / arity are called leaf expressions. For ex: `CExpression` for `CScalarConst`
* An expression is essentially a wrapper on top of an Operator. There are 3 types of operators
  
  1) **Scalar Operators**: They yield a scalar result. For ex: `CScalarIdent`.
     * All the scalar operators in ORCA are defined in their own cpp/header files and has a naming convention of the form `CScalar<identifier>`. Ex: CScalarIdent.cpp, CScalarConst.cpp
  2) **Logical Operators**: They represent the logical operation, and does not indicate implementation. Logical operators are high level operators that specify data transformations without specifying the physical execution alogrithms to be used. In the relational model, logical oeprators generally take tables as inputs and produce a single table output.
     For ex: `CLogicalNAryJoin` indicates that it's a join of the several (in this case 2) childs with the `n-1` scalar child indicating the condition of the join. It does not indicate whether the join can be implemented using Hash Join, Nested Loop Join or Merge Join.
     * All the logical operators in ORCA are defined in their own cpp/header files and has a naming convention of the form `CLogical<identifier>`. Ex: CLogicalNAryJoin.cpp, CLogicalGet.cpp
  3) **Physical Operators**: They represent specific algorithm that implement a particular database operation. One or more physical execution algorithm can be used in a database for implementing a given logical operator. For instance, a logical join operator can be implemented using Hash Join, Nested Loop Join and Merge Join.
     For ex: `CLogicalNAryJoin` can be transformed to another logical operator `CLogicalInnerJoin` and it can be implemented using physical operators like `CPhysicalHashJoin` or `CPhysicalNLJoin` which represents the execution algorithm which will be used.
* Considering the 3 types of operators, there are 3 types of expression.
  
  1) **Scalar Expressions**:  A wrapper on Scalar operators.
     1) Scalar Expressions have **Scalar Properties**. Refer `CDrvdPropScalar::Derive` to view all the properties derived from Scalar Expressions. Some examples are:
        
        1) Used Columns, i.e the columns used in the Scalar Condition. For the query in consideration, `"empname" (0)` and `"empname" (9)`
        2) Existence of Subquery, i.e if the scalar condition has any subquery.
        3) Function Properties, i.e if the salar condition has any function and the type of function `IMMUTABLE`, `VOLATILE`, etc.
     2) Example of Scalar Properties for expression containing operator `CScalarIdent "empname" (0)`
        
        ```bash
        Defined Columns: [], Used Columns: ["empname" (0)], Set Returning Function Columns: [], Has Subqs: [0], Function Properties: [Immutable], Has Non-scalar Funcs: [0], ",
        ```
        
        Note: `IMMUTABLE` is the default for Function Properties for Scalar Operators, in this case the operator is not a function but a `CScalarIdent` so this is not relevant.
  2) **Logical Expressions**: A wrapper on Logical operators.
     1) Logical Expressions have **Relational Properties**. Refer to all the properties at `CDrvdPropRelational::Derive`. Some examples are:
        1) Output Columns, i.e the columns output from the Logical Expression
        2) Not Null Columns, i.e the columns which has `NOT NULL` constraints
     2) Example of Relational Properties for expression containing operator `CLogicalGet "foo" ("foo")`
        ```bash
        Output Cols: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)], Outer Refs: [], Not Null Cols: ["ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)], Corr. Apply Cols: [],  Keys: (["ctid" (2), "gp_segment_id" (8)]), Max Card: unbounded, Join Depth: 1, Constraint Property: [], FDs: [("ctid" (2), "gp_segment_id" (8)) --> ("empname" (0), "empid" (1), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7))], Function Properties: [Immutable], Part Info: [Part Consumers: , Part Keys: ], Has Partial Indexes",
        ```
  3) **Physical Expressions**: A wrapper on Physical operators.
     1) Physical Expression have **Plan Properties**. Refer to all the properties at `CDrvdPropPlan::Derive`. Some examples are:
        1) Order Spec, i.e what kind of ordering specification is delivered by this expression.
        2) Distribution Spec, i.e what kind of distribution is delivered by this expression. Ex: `Hash Distribution`, `Random Distribution`, etc.
     2) Example of Drvd Plan Properties for expression containing operator `CPhysicalTableScan "bar" ("bar")`. At this stage, the physical operators are not created. We will discuss more later during Implementation and Optimization Phase about Plan Properties.
        ```bash
        Drvd Plan Props (ORD: <empty>, DIST: RANDOM, REWIND: MARK-RESTORE NO-MOTION), Part-Index Map: [], Part Filter Map: , CTE Map: []"
        ```
* How an expression is created, refer to the constructors in `CExpression.cpp` for details. Ex:
  
  ```c++
  1) Create an operator
  CLogicalGet *popGet = GPOS_NEW(m_mp) CLogicalGet(m_mp, pname, ptabdesc);
  2) Create an expresion on top of the operator
  CExpression *pexpr = GPOS_NEW(m_mp) CExpression(m_mp, popGet);
  ```
* All the `Logical` operators contains a method `PxfsCandidates` which defines the list of transformation (xforms) rules applicable for this operator.
* In Algebrization phase, only Logical and Scalar Expression exists, thus Scalar are Physical Properties are derived and they don't change throughout their life cycle.
  In order to view the Algebrized Query and Algebrized Preprocessed Query do the following

```sql
set client_min_messages=log;
set optimizer_print_query=on;
SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
```

```js
Algebrized query:
+--CLogicalSelect
   |--CLogicalNAryJoin
   |  |--CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]}
   |  |--CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]}
   |  +--CScalarCmp (=)
   |     |--CScalarIdent "empname" (0)
   |     +--CScalarIdent "empname" (9)
   +--CScalarCmp (=)
      |--CScalarIdent "empname" (0)
      +--CScalarConst (3894216960.000)
```

**Exercise**

* Review the different function volatility properties: https://www.postgresql.org/docs/current/xfunc-volatility.html
* Write a query involving join of 3 tables and print out the Algebrized Query and Algebrized Preprocessed Query and review the tree
* Review the `Logical`, `Physical` and `Scalar` operators defined in the file `COperator.h` for the `enum EOperatorId`
* Review `CLogicalNAryJoin::DeriveMaxCard` and understand what does MaxCard mean?
* What is an xform? Review the method `CLogicalNAryJoin::PxfsCandidates` to view the applicable xform for `CLogicalNAryJoin` operator.

## (5) Algebrized preprocessed query

* During preprocessing, a set of established rules are applied to the incoming Algebrized Query.
* Refer `CExpressionPreprocessor::PexprPreprocess` to view the implementation of the preprocessing rules. Example rules:
  * **Remove unused CTE Anchors**. [What is CTE?](https://gpdb.docs.pivotal.io/6-19/admin_guide/query/topics/CTE-query.html)
  * **Remove intermediate superfluous limit which has 0 offset**
    * Ex: `SELECT * FROM FOO OFFSET 0` => `SELECT * FROM FOO`
  * **Remove intermediate superfluous distinct**
    * Ex: `SELECT max(distinct(a)) FROM FOO` => `SELECT max(a) FROM FOO;`
  * **Trim unnecessary existential subqueries**
    * Ex: `SELECT * FROM FOO WHERE EXISTS (SELECT SUM(1));` => `SELECT * FROM FOO`
  * **Infer Predicates**
    * Ex: `SELECT * FROM FOO WHERE empid = 1 and empid = <another column>` => `SELECT * FROM FOO WHERE empid = 1 and empid = <another column> and <another column> = 1`
  * and there are several more...
* Early application of the processing rule reduce the unnecessary operations or add meaningful information to the query so that downstream processing can make better decisions

In order to view the Algebrized Query and Algebrized Preprocessed Query do the following

```sql
set client_min_messages=log;
set optimizer_print_query=on;
SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
```

```js
Algebrized preprocessed query:
+--CLogicalNAryJoin
   |--CLogicalSelect
   |  |--CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]}
   |  +--CScalarCmp (=)
   |     |--CScalarIdent "empname" (0)
   |     +--CScalarConst (3894216960.000)
   |--CLogicalSelect
   |  |--CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]}
   |  +--CScalarCmp (=)
   |     |--CScalarIdent "empname" (9)
   |     +--CScalarConst (3894216960.000)
   +--CScalarCmp (=)
      |--CScalarIdent "empname" (0)
      +--CScalarIdent "empname" (9)
```

**Exercise**:

* For the query `SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';` what difference you see in Algebrized Query and Algebrized PreProcessed Query?
* Review why `SELECT max(distinct(a)) FROM FOO` => `SELECT max(a) FROM FOO;` can be done?
* Review why `SELECT * FROM FOO WHERE EXISTS (SELECT SUM(1));` => `SELECT * FROM FOO` can be done?
* Review what `CExpressionPreprocessor::PexprExistWithPredFromINSubq` preprocessing step does and why?
* Review what `CExpressionPreprocessor::PexprPruneEmptySubtrees` preprocessing step does and why?

## Before we go to the next stages, let's understand some important concepts

* In ORCA (which is based on Cascade framework), the optimization algorithm is broken into several parts which are called **"tasks"**
  
  * All such task are collected in a task like structure that is realized as a LIFO
  * Scheduling a task is very similar to invoking a function, the task is popped and the method to execute it is invoked.
  * At any time during the optimization there is a stack of tasks waiting to be performed
  * Performing a task may result in more tasks being placed on the stack
  * The entire optimization process is then triggered by a task to optimize the top group of the initial search space, which in turns triggers optimization of smaller and smaller subgroups in the search space.
  * Optimizing a group means finding the best plan in the group (which is called as optimization goal) and therefore applies rules to all expressions.
* **GROUP (CGroup)**
  
  * A set of logically-equivalent expressions corresponding to a specific node in the query plan tree
  * Each group represents the different sub-goals of a query plan
  * Ex:
    
    ```bash
    Group 10 (#GExprs: 3):
    0: CLogicalNAryJoin [ 4 8 9 ] 
    1: CLogicalInnerJoin [ 4 8 9 ]
    2: CLogicalInnerJoin [ 8 4 9 ]
    ```
  * **Design details for Group**
    
    * CGroup provides APIs for iterating on contained expressions, and finding the optimal expressions under a given optimization context.
    * In order to provide synchronized group access for multiple threads that modify the internal data structures of the same group, all data structure modification operations go through a proxy object that maintains a spin lock to provide isolation of conflicting operations.
    * CGroup maintains a container of relational properties that are delivered by all group expressions (e.g., schema).  Group’s relational properties are initialized when the first group expression is created and inserted to the group.
    * CGroup maintains a set of job queues to keep track of all active jobs with the same objective (e.g., exploring the group). The Scheduler component is responsible for scheduling the execution of jobs in the job queues during Memo population. The key idea is not to allow two jobs with the same objective to run concurrently.
    * CGroup has a state data member representing the current state of the group, which advances during optimization. The possible group states are Unexplored, Exploring, Explored, Implementing, Implemented, Optimizing and Optimized.
* **GROUP EXPRESSION (CGroupExpression)**
  
  * Each group expression is an operator having other groups as children.
  * Ex:
    ```bash
    0: CLogicalNAryJoin [ 4 8 9 ]
    ```
  * **Design detail of Group Expression**
    * Each CGroupExpression maintains a back pointer to its containing group, and an array of child groups.
    * CGroupExpression maintains the Id of the transformation rule that was used to generate the expression. This is important to avoid applying incompatible transformation rules to a given group expression.
    * CGroupExpression has a state data member representing the current state of the group expression, which advances during optimization. Similar to group states, the possible group expression states are Unexplored, Exploring, Explored, Implementing and Implemented.
* **MEMO (CMemo)**
  
  * Memo is a data structure that compactly encodes a search space representing the alternatives available to optimizer when optimizing a given query.
  * Memo maintains a set of groups
  * Each group expression is an operator having other groups as children.
  * Such recursive structure of the Memo allows implicit encoding of many possible operator trees, which provides a highly compact encoding of the optimization space.
  * Populating the memo starts by copying-in an algebrized preprocessed query, where every plan operator is mapped to one group.
  * A specific group, corresponding to plan’s root, is designated as the ROOT group.
  * The different alternatives of implementing the given query are then derived by applying transformation rules that can either produce equivalent expressions (e.g., Join (A,B) and Join (B,A)), or  physical implementations of existing expressions (e.g., Join(A,B) => Hash Join (A,B)).
  * The results of applying transformation rules are copied-in to the memo, which may result in creating new groups and/or adding new expressions to existing groups.
  * When all desired transformation rules are applied, the best execution plan is copied-out of the memo by picking the implementation alternative that provides lowest cost.
  * _For the preprocessed query in Step 5, the **MEMO** looks like the one shown below after it's initialized with the Algebrized Preprocessed Query._
    
    <details>
    <summary><b>Click to expand! Memo for the preprocessed query in Step 5</b></summary>
    
    ```bash
    ROOT
    Group 10 (#GExprs: 1):
    0: CLogicalNAryJoin [ 4 8 9 ]
    
    Group 9 ():
    0: CScalarCmp (=) [ 1 6 ]
    
    Group 8 (#GExprs: 1):
    0: CLogicalSelect [ 5 7 ]
    
    Group 7 ():
    0: CScalarCmp (=) [ 6 2 ]
    
    Group 6 ():
    0: CScalarIdent "empname" (9) [ ]
    
    Group 5 (#GExprs: 1):
    0: CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]} [ ]
    
    Group 4 (#GExprs: 1):
    0: CLogicalSelect [ 0 3 ]
    
    Group 3 ():
    0: CScalarCmp (=) [ 1 2 ]
    
    Group 2 ():
    0: CScalarConst (3894216960.000) [ ]
    
    Group 1 ():
    0: CScalarIdent "empname" (0) [ ]
    
    Group 0 (#GExprs: 1):
    0: CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]} [ ]
    ",
    ```
    
    </details>
    
    * Notes for the **Memo for the preprocessed query in Step 5**
      * `CLogicalNAryJoin [ 4 8 9 ]` is an example of group expression in **Group 10** or **ROOT** group.
        * [4 8 9] indicates the Group number of 0th, 1st and 2nd child respectively
        * Traversing from **ROOT** group and using the child group number you could traverse the whole query tree.
      * As mentioned previously, a group will contain all equivalent Group Expression Alternatives, thus at this stage all the Group currently have only 1 Group Expression.
      * During the Exploration, Implementation and Optimization phase, new Group Expression Alternatives will be inserted into the groups.
  * **Design Details for MEMO**
    
    * CMemo component encapsulates the details of the optimizer’s plan lookup structure. It provides APIs to copy expressions in and out of the memo. It also maintains an internal hash table that is used for looking up existing group expressions.
    * Memo maintains a pointer to the root group, which is set after engine initializes the Memo data structure.
    * The goal of the main optimization job is to optimize the root group.
    * Memo maintains a synchronized list of groups that can be created and inserted in parallel by multiple threads during Memo population.
    * Memo maintains a synchronized hashtable for looking up/inserting group expressions.
    * Inserting a new group expression to the Memo is done by first looking up the given group expression in the hashtable. If it exists, insertion request fails since another thread has already inserted the same group expression. Otherwise, the Memo API returns the group that contains the given group expression. The returned group might be created on the fly during group expression insertion, or it could be a group that already exists in the Memo.
* **Transform (CXform)**
  
  * A transform (transformation rule) transforms one expression into another, logically equivalent one.
  * There are 2 types of xforms
    * Exploration xform (CXformExploration) to transform a logical expression into another logical expression.
    * Implementation xform (CXformImplementation) to transform a logical expression into a physical expression.
    * CXformExploration and CXformImplementation are base classes.
* **Job (CJob)**
  
  * The process of optimizing a query is divided into jobs of various types.
  * Each job may generate additional jobs and it may wait for those other jobs to complete.
  * There are 7 basic job types:
    1) CJobGroupExploration
    2) CJobGroupImplementation
    3) CJobGroupOptimization
    4) CJobGroupExpressionExploration
    5) CJobGroupExpressionImplementation
    6) CJobGroupExpressionOptimization
    7) CJobTransformation
* **Job Scheduler (CScheduler)**
  
  * The job scheduler drives the execution of the jobs.
  * The scheduler maintains has
    1) one currently executing job
    2) list of jobs that are ready to execute
    3) list of suspended jobs.
* Entry Point for Exploration, Implementation and Optimization is the function `COptimizer::PexprOptimize`. Based on the scheduler it triggers the relevant phase.

## Overview: Exploration and Implementation Phase (Have excluded the complexity of Scheduler, Jobs, etc. to keep it simple)

* Except the types of operator generated during Exploration (Logical => Logical) and Implementation (Logical => Physical) Phase, the process is similar
* There are no Transform / CXform for Optimization Phase, so have excluded it from the below diagram. Will talk about Optimization phase a little later.
* 10000 Feet High Level Exploration and Implementation Process depicted below is as follows:
  
  1) Get the Group Expression to optimize
  2) Get the CXform Applicable for it
  3) Xform `Pattern` directs the Expected Child Group Expression to be extracted from the MEMO for that transform (CXform). Example below:
     
     ```text
     exploration xform pattern code snippet:
     CXformExpandNAryJoinDPv2::CXformExpandNAryJoinDPv2(CMemoryPool *mp)
      : CXformExploration(
            // pattern
            GPOS_NEW(mp) CExpression(mp, GPOS_NEW(mp) CLogicalNAryJoin(mp),
                       GPOS_NEW(mp) CExpression(mp, GPOS_NEW(mp) CPatternMultiLeaf(mp)),
                       GPOS_NEW(mp) CExpression(mp, GPOS_NEW(mp) CPatternTree(mp))))
     {}
     Above exploration pattern represents the below tree shape
     +-CLogicalNAryJoin
       |--CPatternMultiLeaf
       +--CPatternTree
     
     implementation xform pattern code snippet:
     CXformImplementUnionAll::CXformImplementUnionAll(CMemoryPool *mp)
     :  // pattern
     CXformImplementation(GPOS_NEW(mp) CExpression(
               mp, GPOS_NEW(mp) CLogicalUnionAll(mp),
                               GPOS_NEW(mp) CExpression(mp, GPOS_NEW(mp) CPatternMultiLeaf(mp))))
     {}
     Above implementation pattern represents the below tree shape
     +--CLogicalUnionAll
        +--CPatternMultiLeaf
     ```
  4) Construct the expression tree by pulling out Group Expression from the MEMO matching the pattern.
     
     1) If there is no match, that's fine, it just means that the transform is not applicable in this case
  5) Apply the `::Transform` method of the xform to produce the resulting expressions
  6) Insert the resulting expression back to the MEMO
  7) Newly inserted expressions will be eligible to be pulled if they have `PxfsCandidates` to be applied, and will go through Step 1 -> 6

```text
                              ┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
                              │    6.Insert the resulting Expressions Back to the MEMO                                                                                                                                       │
                              │                                                                                                                                                                                              │
                              │                                                                                                                                                                                              │
                              ▼                                                                                                                                                                                              │
                                                                                                                                                                                                                             │
┌───────────────────────────────┐                                                                                                                                                                                            │
│MEMO                           │                                                                                                                                                                                            │
│                               │                                                                                                                                                                                            │
│                               │                                                                                                                                                                                            │
│  ROOT                         │ 4.Extract the Group Expressions from the MEMO based on                                                                                                                                     │
│ ┌───────────────────────────┐ │    the Xform Pattern                                                                                                                                                                       │
│ │ Group N                   │ │ ◄─────────────────────────────────────────────────────────────────────┐                                                                                                                    │
│ │ Group Expression 1[x x]   │ │                                                                       │                                                                                                                    │
│ │                           ├─┼──────┐                                                                │                                                                                                                    │
│ └───────────────────────────┘ │      │                                                                │                                                                                                                    │
│     .                         │      │                                                                │                                                                                                                    │
│     .                         │      │                                                                │                                                                                                                    │
│     .                         │      │                                                                │                                                                   Possible Number of Outputs >= 0                  │
│ ┌───────────────────────────┐ │      │1. Get the Group Expression                                     │                                                                                                                    │
│ │ Group 2                   │ │      │                                                                │                                                                                                                    │
│ │ Group Expression 2[x x x] │ │      │                                                                │                                                                   ┌─────────────────────────────────────────────┐  │
│ └───────────────────────────┘ │      ▼                                                                │                                                               ┌──►│ Output Logical / Physical Expression Tree 1 ├──┤
│                               │  ┌──────────────────────────────────┐      ┌──────────────────────────┴────────────────────────────┐   ┌───────────────┐              │   └─────────────────────────────────────────────┘  │
│ ┌───────────────────────────┐ │  │                                  │      │                            Xform Pattern              │   │4.Constructed  │              │                                                    │
│ │ Group 1                   │ │  │  Group Expression 2 - Xform 1    ├─────►│  Group Expression [x x x]  C<Operator><Identifier>    │   │   Logical     │     ┌────────┴───────────┐                                        │
│ │ Group Expression 3[x x x] │ │  │                                  │      │                                      +-CPatternLeaf   ├──►│     or        ├────►│   5.Apply Xform    │                                        │       
│ │                           │ │  │  Group Expression 2 - Xform 2    │      │                                      +-CPatternLeaf   │   │   Physical    │     └────────┬───────────┘                                        │
│ └───────────────────────────┘ │  │                                  │      │                                      +-CPatternTree   │   │   Expression  │              │                                                    │
│                               │  │  Group Expression 2 - Xform 3    │      │3.Take the 1st GE - Xform combination and lookup the   │   │               │              │   ┌─────────────────────────────────────────────┐  │
└───────────────────────────────┘  │  (All Combination for GE  )      │      │     child GEs from MEMO based on the Xform Pattern    │   │               │              └──►│ Output Logical / Physical Expression Tree 2 ├──┘
                                   └──────────────────────────────────┘      └──────────────┬────────────────────────────────────────┘   └───────────────┘                  └─────────────────────────────────────────────┘
┌───────────────────────────────┐      ▲                             ▲                      │
│ Xform PxfsCandidates for      │      │                             │                      │
│ operator of Group Expression  │      │                             │                      │
│                               │      │2. Get Exploration           │                      │
│  Exploration:                 │      │          or                 │                      │
│   Xform 1                     │      │   Implementation            └──────────────────────┘
│   Xform 2                     │      │         Xform                   7. Take the next combination
│   Xform 3                     │      │    for the Group
│                               │      │     Expression
│  Implementation:              │ ◄────┘
│   Xform 4                     │
│   Xform 5                     │
│   Xform n                     │
│                               │
└───────────────────────────────┘
```

## (6) Exploration

* During exploration, all the equivalent `Logical Expression Tree` are explored / created.
* In **Exploration**, there could be n transformation rules (a.k.a. Xform) applied on the `Logical Expression Tree` to produce 0 or n `Logical Expression Tree` output
* For the query in consideration, in order to view the **MEMO** you may do the following
  
  ```sql
  set optimizer_print_memo_after_exploration=on;
  set client_min_messages=log;
  SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
  ```
  
  The **MEMO** will be like below after **EXPLORATION**
  
  <details>
    <summary><b>Click to expand! MEMO after EXPLORATION</b></summary>
  
  ```js
  ROOT
  Group 10 (#GExprs: 3):
    0: CLogicalNAryJoin [ 4 8 9 ]
    1: CLogicalInnerJoin [ 4 8 9 ]
    2: CLogicalInnerJoin [ 8 4 9 ]
  
  Group 9 ():
    0: CScalarCmp (=) [ 1 6 ]
  
  Group 8 (#GExprs: 1):
    0: CLogicalSelect [ 5 7 ]
  
  Group 7 ():
    0: CScalarCmp (=) [ 6 2 ]
  
  Group 6 ():
  0: CScalarIdent "empname" (9) [ ]
  
  Group 5 (#GExprs: 1):
    0: CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]} [ ]
  
  Group 4 (#GExprs: 1):
    0: CLogicalSelect [ 0 3 ]
  
  Group 3 ():
    0: CScalarCmp (=) [ 1 2 ]
  
  Group 2 ():
    0: CScalarConst (3894216960.000) [ ]
  
  Group 1 ():
    0: CScalarIdent "empname" (0) [ ]
  
  Group 0 (#GExprs: 1):
    0: CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]} [ ]
  ```
  
  </details>
  
  * In the **MEMO** above, in the ROOT group there are 2 Group Expressions inserted during Exploration.
    
    * CLogicalInnerJoin [ **4 8** 9 ]
    * CLogicalInnerJoin [ **8 4** 9 ]
    
    Note: The difference in the Group Expression is the order of the 0th and 1st child
  * The alternative created as `CLogicalInnerJoin [ 4 8 9 ]` represents the below `Logical Operator` tree.
  
  ```js
  +--CLogicalInnerJoin
     |--CLogicalSelect
     |  |--CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]}   rows:1   width:42  rebinds:1   origin: [Grp:0, GrpExpr:0]
     |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
     |     |--CScalarIdent "empname" (0)   origin: [Grp:1, GrpExpr:0]
     |     +--CScalarConst (3894216960.000)   origin: [Grp:2, GrpExpr:0]
     |--CLogicalSelect
     |  |--CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]}   rows:1   width:46  rebinds:1   origin: [Grp:5, GrpExpr:0]
     |  +--CScalarCmp (=)   origin: [Grp:7, GrpExpr:0]
     |     |--CScalarIdent "empname" (9)   origin: [Grp:6, GrpExpr:0]
     |     +--CScalarConst (3894216960.000)   origin: [Grp:2, GrpExpr:0]
     +--CScalarCmp (=)
        |--CScalarIdent "empname" (0)   origin: [Grp:1, GrpExpr:0]
        +--CScalarIdent "empname" (9)   origin: [Grp:6, GrpExpr:0]
  ```
* For each operator, applicable Xform are defined in the `PxfsCandidates` method like below.
  
  ```c++
  CXformSet *
  CLogicalNAryJoin::PxfsCandidates(CMemoryPool *mp) const
  {
  CXformSet *xform_set = GPOS_NEW(mp) CXformSet(mp);
  (void) xform_set->ExchangeSet(CXform::ExfSubqNAryJoin2Apply);
  (void) xform_set->ExchangeSet(CXform::ExfExpandNAryJoin);
  (void) xform_set->ExchangeSet(CXform::ExfExpandNAryJoinMinCard);
  (void) xform_set->ExchangeSet(CXform::ExfExpandNAryJoinDP);
  (void) xform_set->ExchangeSet(CXform::ExfExpandNAryJoinGreedy);
  (void) xform_set->ExchangeSet(CXform::ExfExpandNAryJoinDPv2);
  
  return xform_set;
  }
  ```
  
  * `ExfSubqNAryJoin2Apply`, `ExfExpandNAryJoin`, etc. are the identifiers for the CXform which must be applied to `CLogicalNAryJoin`
  * PxfsCandidates can have both Exploration and Implementation Operators.

## (7) Implementation

* During Implementation, `Physical Expression Tree` are created from `Logical Expression Tree`
* In **Implementation**, there could be n transformation rules (a.k.a. Xform) applied on the `Logical Expression Tree` to produce 0 or n `Physical Expression Tree` output
* For the query in consideration, in order to view the **MEMO** you may do the following
  
  ```sql
  set optimizer_print_memo_after_implementation=on;
  set client_min_messages=log;
  SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
  ```
  
  The **MEMO** will be like below after **IMPLEMENTATION**
  
  <details>
    <summary><b>Click to expand! MEMO after IMPLEMENTATION</b></summary>
  
  ```js
  2022-02-26 00:13:13:382561 PST,THD000,TRACE,"MEMO after implementation (stage 0)
  ",
  2022-02-26 00:13:13:383369 PST,THD000,TRACE,"
  ROOT
  Group 10 (#GExprs: 5):
  0: CLogicalNAryJoin [ 4 8 9 ]
  1: CLogicalInnerJoin [ 4 8 9 ]
  2: CLogicalInnerJoin [ 8 4 9 ]
  3: CPhysicalInnerHashJoin (High) [ 8 4 9 ]
  4: CPhysicalInnerHashJoin (High) [ 4 8 9 ]
  
  Group 9 ():
  0: CScalarCmp (=) [ 1 6 ]
  
  Group 8 (#GExprs: 2):
  0: CLogicalSelect [ 5 7 ]
  1: CPhysicalFilter [ 5 7 ]
  
  Group 7 ():
  0: CScalarCmp (=) [ 6 2 ]
  
  Group 6 ():
  0: CScalarIdent "empname" (9) [ ]
  
  Group 5 (#GExprs: 2):
  0: CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]} [ ]
  1: CPhysicalTableScan "bar" ("bar") [ ]
  
  Group 4 (#GExprs: 2):
  0: CLogicalSelect [ 0 3 ]
  1: CPhysicalFilter [ 0 3 ]
  
  Group 3 ():
  0: CScalarCmp (=) [ 1 2 ]
  
  Group 2 ():
  0: CScalarConst (3894216960.000) [ ]
  
  Group 1 ():
  0: CScalarIdent "empname" (0) [ ]
  
  Group 0 (#GExprs: 2):
  0: CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]} [ ]
  1: CPhysicalTableScan "foo" ("foo") [ ]
  ",
  ```
  
  </details>
  
  * In the **MEMO** above, in the ROOT group there are 2 Group Expressions inserted during Exploration.
    
    * CPhysicalInnerHashJoin (High) [ **8 4** 9 ]
    * CPhysicalInnerHashJoin (High) [ **4 8** 9 ]
    
    Note: The difference in the Group Expression is the order of the 0th and 1st child
  * The alternative created as `CLogicalInnerJoin [ 8 4 9 ]` represents the below `Physical Operator` tree.
  
  ```js
  +--CPhysicalInnerHashJoin   cost:-0.500000
     |--CPhysicalFilter   rows:1   width:46  rebinds:1   cost:431.000044   origin: [Grp:8, GrpExpr:1]
     |  |--CPhysicalTableScan "bar" ("bar")   rows:1   width:46  rebinds:1   cost:431.000013   origin: [Grp:5, GrpExpr:1]
     |  +--CScalarCmp (=)   origin: [Grp:7, GrpExpr:0]
     |     |--CScalarIdent "empname" (9)   origin: [Grp:6, GrpExpr:0]
     |     +--CScalarConst (3894216960.000)   origin: [Grp:2, GrpExpr:0]
     |--CPhysicalFilter   rows:1   width:42  rebinds:1   cost:431.000078   origin: [Grp:4, GrpExpr:1]
     |  |--CPhysicalTableScan "foo" ("foo")   rows:1   width:42  rebinds:1   cost:431.000023   origin: [Grp:0, GrpExpr:1]
     |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
     |     |--CScalarIdent "empname" (0)   origin: [Grp:1, GrpExpr:0]
     |     +--CScalarConst (3894216960.000)   origin: [Grp:2, GrpExpr:0]
     +--CScalarCmp (=)   origin: [Grp:9, GrpExpr:0]
        |--CScalarIdent "empname" (0)   origin: [Grp:1, GrpExpr:0]
        +--CScalarIdent "empname" (9)   origin: [Grp:6, GrpExpr:0]
  ```
* As mentioned earlier, Implementation Xforms are assigned in the `PxfsCandidates` method for the Logical Operators.
  
  ```c++
  CXformSet *
  CLogicalInnerJoin::PxfsCandidates(CMemoryPool *mp) const
  {
  	CXformSet *xform_set = GPOS_NEW(mp) CXformSet(mp);
  
  	(void) xform_set->ExchangeSet(CXform::ExfImplementInnerJoin);
  	(void) xform_set->ExchangeSet(CXform::ExfSubqJoin2Apply);  
  	(void) xform_set->ExchangeSet(CXform::ExfInnerJoin2PartialDynamicIndexGetApply);
  	(void) xform_set->ExchangeSet(CXform::ExfInnerJoinWithInnerSelect2PartialDynamicIndexGetApply);
  	(void) xform_set->ExchangeSet(CXform::ExfJoin2BitmapIndexGetApply);
  	(void) xform_set->ExchangeSet(CXform::ExfJoin2IndexGetApply);
  
  	(void) xform_set->ExchangeSet(CXform::ExfJoinCommutativity);
  	(void) xform_set->ExchangeSet(CXform::ExfJoinAssociativity);
  	(void) xform_set->ExchangeSet(CXform::ExfInnerJoinSemiJoinSwap);
  	(void) xform_set->ExchangeSet(CXform::ExfInnerJoinAntiSemiJoinSwap);
  	(void) xform_set->ExchangeSet(CXform::ExfInnerJoinAntiSemiJoinNotInSwap);
  
  	return xform_set;
  }
  ```

## (8) Optimization

Optimization phase refers to the enforcement of the physical properties. In ORCA, the below physical operators are enforced

|S.No | Property | Enforcer |
|:---|:--- | :--- |
|1. |  Distribution | Motion |
|2. |  Order | Sort |
|3. |  Rewindability and Motion Hazards | Spool |
|4. |  Partition Propagation | Partition Selector |
|5. |  CTEs | None |
|6. |  Output Columns | None |

At a high level, the optimization process looks like below:

1) Parent node asks it child to deliver a specific property requirement (Required Plan Properties)
   * ex: child should be distributed on column b
2) Child node returns the property which it can deliver (Derived Plan Properties)
   * ex: i am hash distributed by column a
3) Enforcement: If Derived property does not satisfy Required Property, add a node delivering the property on top of child
   * ex: Add a Hash Redistribute Motion on column b on top of Child node to meet the Parent requirement

The below diagram represents the flow of optimization process:

```flow js
Parent Group
   ┌──────────────────────────────┐
   │ Group N                      │
   │  Group Expression [1 2 3]    ├──────────────────────────────┐
   │                              │                              │1. Required Plan Property (CReqdPropPlan)
   └──────────────────────────────┘                              │
                                                                 │
                                                                 ▼
                                  ┌──────────────────────────────────────────────────────────────────┐
                                  │ 3.If Derived property does not satisfy Required Property         │
                                  │     Add a physical operator to deliver the required property     │
                                  │                                                                  │
                                  │                              Enforcer                            │
                                  └──────────────────────────────────────────────────────────────────┘
                                                                 ▲
                                                                 │
                                                                 │
                                                                 │ 2. Derived Plan Property (CDrvdPopPlan)
                                                                 │
                                                                 │
                                                       ┌─────────┴────────────────┐
                                                       │ Group  1                 │
                                                       │  Group Expression x      │
                                                       │                          │
                                                       └──────────────────────────┘
                                                            Child Group
```

Enforcement framework adds the Physical Operator to the Child Group where the Child of the Operator is the Group itself. So the Group 1 will now have 2 Group Expressions
where `Group Expression [1]` is pointing to the group itself, i.e `[1]`

```flow js
┌────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                    │
│  Group 1                                                                           │
│    Group Expression [x]                                                            │
│    Group Expression [1]   // This Physical Operator is added by the Enforcement    │
│                               framework.                                           │
│                              If you notice the Child of this Group Expression is   │
│                                [1], i.e the group itself                           │
│                                                                                    │
└────────────────────────────────────────────────────────────────────────────────────┘
```

Converting the above representation of Group Expression into a tree type hierarchy will appear like:

```flow js
Before Optimization               After Optimization
 
<Parent Node>         ===>        <Parent Node>
   Scan on a Table                    New Physical Operator   (Added by Enforcement framework)
                                            Scan on a Table
```

* Enforcer expressions are not added with xforms
* **Required Plan Properties (CReqdPropPlan):**
  
  * Required plan properties specify properties of a physical expression that are relevant to the optimization process.
  * They are used to ensure that physical expressions are combined in ways that produce the correct result and they are also used to keep track of valid alternatives during the optimization process.
  * These requirements may be specified on the query level such as an ORDER BY clause that specifies a required sort order to be satisfied by query results
* **Derived Plan Properties (CDrvdPropPlan):**
  
  * These are properties that are expression-specific and they depend on the physical implementation.
* **Optimization Context (COptimizationContext):**
  
  * A context is an optimization goal.
  * For a given group, it specifies a set of required plan properties.
  * Orca has methods to find the optimal physical expression that is a member of the group (is logically equivalent) and that provides the required plan properties with the lowest cost.
* For the query in consideration, in order to view the **MEMO** you may do the following
  
  ```sql
  set optimizer_print_memo_after_optimization=on;
  set client_min_messages=log;
  SELECT * FROM FOO INNER JOIN BAR on FOO.empName=BAR.empName where FOO.empName='Rambo';
  ```

  <details>
  <summary><b>Click to expand! MEMO after OPTIMIZATION</b></summary>
  
  ```js
  2022-02-28 21:01:42:171504 PST,THD000,TRACE,"MEMO after optimization (stage 0):
  ",
  2022-02-28 21:01:42:172664 PST,THD000,TRACE,"
  ROOT
  Group 10 (#GExprs: 6):
  0: CLogicalNAryJoin [ 4 8 9 ]
  1: CLogicalInnerJoin [ 4 8 9 ]
  2: CLogicalInnerJoin [ 8 4 9 ]
  3: CPhysicalInnerHashJoin (High) [ 8 4 9 ]
  4: CPhysicalInnerHashJoin (High) [ 4 8 9 ]
  5: CPhysicalMotionGather(master) [ 10 ]

  Group 9 ():
  0: CScalarCmp (=) [ 1 6 ]

  Group 8 (#GExprs: 5):
  0: CLogicalSelect [ 5 7 ]
  1: CPhysicalFilter [ 5 7 ]
  2: CPhysicalMotionGather(master) [ 8 ]
  3: CPhysicalMotionBroadcast  [ 8 ]
  4: CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "empname" (9), nulls colocated ], opfamilies: (1995,1.0), [ 8 ]

  Group 7 ():
  0: CScalarCmp (=) [ 6 2 ]

  Group 6 ():
  0: CScalarIdent "empname" (9) [ ]

  Group 5 (#GExprs: 2):
  0: CLogicalGet "bar" ("bar"), Columns: ["empname" (9), "emplocation" (10), "ctid" (11), "xmin" (12), "cmin" (13), "xmax" (14), "cmax" (15), "tableoid" (16), "gp_segment_id" (17)] Key sets: {[2,8]} [ ]
  1: CPhysicalTableScan "bar" ("bar") [ ]

  Group 4 (#GExprs: 4):
  0: CLogicalSelect [ 0 3 ]
  1: CPhysicalFilter [ 0 3 ]
  2: CPhysicalMotionGather(master) [ 4 ]
  3: CPhysicalMotionBroadcast  [ 4 ]

  Group 3 ():
  0: CScalarCmp (=) [ 1 2 ]

  Group 2 ():
  0: CScalarConst (3894216960.000) [ ]

  Group 1 ():
  0: CScalarIdent "empname" (0) [ ]

  Group 0 (#GExprs: 2):
  0: CLogicalGet "foo" ("foo"), Columns: ["empname" (0), "empid" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]} [ ]
  1: CPhysicalTableScan "foo" ("foo") [ ]

  ```
  </details>

* The Best Physical Plan (i.e with cheapest cost) extracted from the MEMO could be shown using the below 
  ```sql
  set optimizer_print_plan=on;
  set client_min_messages=log;
  ```

  ```js
  Physical
  +--CPhysicalMotionGather(master)   rows:1   width:88  rebinds:1   cost:862.000884   origin: [Grp:10, GrpExpr:5]
     +--CPhysicalInnerHashJoin   rows:1   width:88  rebinds:1   cost:862.000759   origin: [Grp:10, GrpExpr:3]
        |--CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "empname" (9), nulls colocated ], opfamilies: (1995,1.0),   rows:1   width:46  rebinds:1   cost:431.000075   origin: [Grp:8, GrpExpr:4]
        |  +--CPhysicalFilter   rows:1   width:46  rebinds:1   cost:431.000044   origin: [Grp:8, GrpExpr:1]
        |     |--CPhysicalTableScan "bar" ("bar")   rows:1   width:46  rebinds:1   cost:431.000013   origin: [Grp:5, GrpExpr:1]
        |     +--CScalarCmp (=)   origin: [Grp:7, GrpExpr:0]
        |        |--CScalarIdent "empname" (9)   origin: [Grp:6, GrpExpr:0]
        |        +--CScalarConst (3894216960.000)   origin: [Grp:2, GrpExpr:0]
        |--CPhysicalFilter   rows:1   width:42  rebinds:1   cost:431.000078   origin: [Grp:4, GrpExpr:1]
        |  |--CPhysicalTableScan "foo" ("foo")   rows:1   width:42  rebinds:1   cost:431.000023   origin: [Grp:0, GrpExpr:1]
        |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
        |     |--CScalarIdent "empname" (0)   origin: [Grp:1, GrpExpr:0]
        |     +--CScalarConst (3894216960.000)   origin: [Grp:2, GrpExpr:0]
        +--CScalarCmp (=)   origin: [Grp:9, GrpExpr:0]
           |--CScalarIdent "empname" (0)   origin: [Grp:1, GrpExpr:0]
           +--CScalarIdent "empname" (9)   origin: [Grp:6, GrpExpr:0]
  ```

## (9) Plan DXL

* Similar to Query to DXL translation, the best physical plan is converted to the DXL representation (CDXLNode)
* `COptimizer::PdxlnOptimize` calls Physical Plan to DXL translation via
  ```c++
			pdxlnPlan = CreateDXLNode(mp, md_accessor, pexprPlan,
									  pqc->PdrgPcr(), pdrgpmdname, ulHosts);
  ```
* In order to view the serialized version of Plan DXL, you may generate the minidump for the query.

<details>
  <summary><b>Click to expand! DXL Representation of Plan</b></summary>

```xml
<dxl:Plan Id="0" SpaceSize="0">
  <dxl:GatherMotion InputSegments="0,1" OutputSegments="-1">
    <dxl:Properties>
      <dxl:Cost StartupCost="0" TotalCost="862.000884" Rows="1.000000" Width="28"/>
    </dxl:Properties>
    <dxl:ProjList>
      <dxl:ProjElem ColId="0" Alias="empname">
        <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/>
      </dxl:ProjElem>
      <dxl:ProjElem ColId="1" Alias="empid">
        <dxl:Ident ColId="1" ColName="empid" TypeMdid="0.23.1.0"/>
      </dxl:ProjElem>
      <dxl:ProjElem ColId="9" Alias="empname">
        <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
      </dxl:ProjElem>
      <dxl:ProjElem ColId="10" Alias="emplocation">
        <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/>
      </dxl:ProjElem>
    </dxl:ProjList>
    <dxl:Filter/>
    <dxl:SortingColumnList/>
    <dxl:HashJoin JoinType="Inner">
      <dxl:Properties>
        <dxl:Cost StartupCost="0" TotalCost="862.000759" Rows="1.000000" Width="28"/>
      </dxl:Properties>
      <dxl:ProjList>
        <dxl:ProjElem ColId="0" Alias="empname">
          <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/>
        </dxl:ProjElem>
        <dxl:ProjElem ColId="1" Alias="empid">
          <dxl:Ident ColId="1" ColName="empid" TypeMdid="0.23.1.0"/>
        </dxl:ProjElem>
        <dxl:ProjElem ColId="9" Alias="empname">
          <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
        </dxl:ProjElem>
        <dxl:ProjElem ColId="10" Alias="emplocation">
          <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/>
        </dxl:ProjElem>
      </dxl:ProjList>
      <dxl:Filter/>
      <dxl:JoinFilter/>
      <dxl:HashCondList>
        <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0">
          <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
          <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/>
        </dxl:Comparison>
      </dxl:HashCondList>
      <dxl:RedistributeMotion InputSegments="0,1" OutputSegments="0,1">
        <dxl:Properties>
          <dxl:Cost StartupCost="0" TotalCost="431.000075" Rows="1.000000" Width="16"/>
        </dxl:Properties>
        <dxl:ProjList>
          <dxl:ProjElem ColId="9" Alias="empname">
            <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
          </dxl:ProjElem>
          <dxl:ProjElem ColId="10" Alias="emplocation">
            <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/>
          </dxl:ProjElem>
        </dxl:ProjList>
        <dxl:Filter/>
        <dxl:SortingColumnList/>
        <dxl:HashExprList>
          <dxl:HashExpr Opfamily="0.1995.1.0">
            <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
          </dxl:HashExpr>
        </dxl:HashExprList>
        <dxl:TableScan>
          <dxl:Properties>
            <dxl:Cost StartupCost="0" TotalCost="431.000044" Rows="1.000000" Width="16"/>
          </dxl:Properties>
          <dxl:ProjList>
            <dxl:ProjElem ColId="9" Alias="empname">
              <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
            </dxl:ProjElem>
            <dxl:ProjElem ColId="10" Alias="emplocation">
              <dxl:Ident ColId="10" ColName="emplocation" TypeMdid="0.25.1.0"/>
            </dxl:ProjElem>
          </dxl:ProjList>
          <dxl:Filter>
            <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0">
              <dxl:Ident ColId="9" ColName="empname" TypeMdid="0.25.1.0"/>
              <dxl:ConstValue TypeMdid="0.25.1.0" Value="AAAACVJhbWJv" LintValue="3894216960"/>
            </dxl:Comparison>
          </dxl:Filter>
          <dxl:TableDescriptor Mdid="0.124176.1.0" TableName="bar">
            <dxl:Columns>
              <dxl:Column ColId="9" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/>
              <dxl:Column ColId="10" Attno="2" ColName="emplocation" TypeMdid="0.25.1.0" ColWidth="8"/>
              <dxl:Column ColId="11" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/>
              <dxl:Column ColId="12" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/>
              <dxl:Column ColId="13" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/>
              <dxl:Column ColId="14" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/>
              <dxl:Column ColId="15" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/>
              <dxl:Column ColId="16" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/>
              <dxl:Column ColId="17" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/>
            </dxl:Columns>
          </dxl:TableDescriptor>
        </dxl:TableScan>
      </dxl:RedistributeMotion>
      <dxl:TableScan>
        <dxl:Properties>
          <dxl:Cost StartupCost="0" TotalCost="431.000078" Rows="1.000000" Width="12"/>
        </dxl:Properties>
        <dxl:ProjList>
          <dxl:ProjElem ColId="0" Alias="empname">
            <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/>
          </dxl:ProjElem>
          <dxl:ProjElem ColId="1" Alias="empid">
            <dxl:Ident ColId="1" ColName="empid" TypeMdid="0.23.1.0"/>
          </dxl:ProjElem>
        </dxl:ProjList>
        <dxl:Filter>
          <dxl:Comparison ComparisonOperator="=" OperatorMdid="0.98.1.0">
            <dxl:Ident ColId="0" ColName="empname" TypeMdid="0.25.1.0"/>
            <dxl:ConstValue TypeMdid="0.25.1.0" Value="AAAACVJhbWJv" LintValue="3894216960"/>
          </dxl:Comparison>
        </dxl:Filter>
        <dxl:TableDescriptor Mdid="0.124170.1.0" TableName="foo">
          <dxl:Columns>
            <dxl:Column ColId="0" Attno="1" ColName="empname" TypeMdid="0.25.1.0" ColWidth="8"/>
            <dxl:Column ColId="1" Attno="2" ColName="empid" TypeMdid="0.23.1.0" ColWidth="4"/>
            <dxl:Column ColId="2" Attno="-1" ColName="ctid" TypeMdid="0.27.1.0" ColWidth="6"/>
            <dxl:Column ColId="3" Attno="-3" ColName="xmin" TypeMdid="0.28.1.0" ColWidth="4"/>
            <dxl:Column ColId="4" Attno="-4" ColName="cmin" TypeMdid="0.29.1.0" ColWidth="4"/>
            <dxl:Column ColId="5" Attno="-5" ColName="xmax" TypeMdid="0.28.1.0" ColWidth="4"/>
            <dxl:Column ColId="6" Attno="-6" ColName="cmax" TypeMdid="0.29.1.0" ColWidth="4"/>
            <dxl:Column ColId="7" Attno="-7" ColName="tableoid" TypeMdid="0.26.1.0" ColWidth="4"/>
            <dxl:Column ColId="8" Attno="-8" ColName="gp_segment_id" TypeMdid="0.23.1.0" ColWidth="4"/>
          </dxl:Columns>
        </dxl:TableDescriptor>
      </dxl:TableScan>
    </dxl:HashJoin>
  </dxl:GatherMotion>
</dxl:Plan>
```

</details>

## (10) Planned Statement

* The Plan DXL (CDXLNode representation) is then converted into a Planned Statement which GPDB understands.
* `COptTasks::OptimizeTask` invokes conversion of Plan DXL to Planned Statement,
  ```c++
  // translate DXL->PlStmt only when needed
  if (opt_ctxt->m_should_generate_plan_stmt)
  {
  // always use opt_ctxt->m_query->can_set_tag as the query_to_dxl_translator->Pquery() is a mutated Query object
  // that may not have the correct can_set_tag
  opt_ctxt->m_plan_stmt =
  (PlannedStmt *) gpdb::CopyObject(ConvertToPlanStmtFromDXL(
  mp, &mda, plan_dxl, opt_ctxt->m_query->canSetTag,
  query_to_dxl_translator->GetDistributionHashOpsKind()));
  }
  ```
* Planned Statement is sent to the executor for execution.
* In order to view the planned statement for the query in consideration, you may do the following

```bash
set client_min_messages=log;
set debug_print_plan=on
```

<details>
 <summary><b>Click to expand! Planned Statement </b></summary>

```js
plan:
    DETAIL:     {PLANNEDSTMT
        :commandType 1
    :planGen 1
    :queryId 0
    :hasReturning false
    :hasModifyingCTE false
    :canSetTag true
    :transientPlan false
    :oneoffPlan false
    :simplyUpdatable false
    :planTree
        {MOTION
            :motionID 2
        :motionType 1
        :sendSorted false
        :hashExprs <>
        :hashFuncs
            :isBroadcast 0
        :numSortCols 0
        :sortColIdx
            :sortOperators
            :collations
            :segidColIdx 0
        :plan_node_id 1
        :startup_cost 0.00
        :total_cost 862.00
        :plan_rows 1
        :plan_width 28
        :targetlist (
            {TARGETENTRY
        :expr
            {VAR
                :varno 65001
            :varattno 1
            :vartype 25
            :vartypmod -1
            :varcollid 100
            :varlevelsup 0
            :varnoold 2
            :varoattno 1
            :location -1
            }
        :resno 1
        :resname empname
            :ressortgroupref 0
        :resorigtbl 0
        :resorigcol 0
        :resjunk false
        }
            {TARGETENTRY
                :expr
                {VAR
                    :varno 65001
                :varattno 2
                :vartype 23
                :vartypmod -1
                :varcollid 0
                :varlevelsup 0
                :varnoold 2
                :varoattno 2
                :location -1
                }
            :resno 2
            :resname empid
                :ressortgroupref 0
            :resorigtbl 0
            :resorigcol 0
            :resjunk false
            }
            {TARGETENTRY
                :expr
                {VAR
                    :varno 65001
                :varattno 3
                :vartype 25
                :vartypmod -1
                :varcollid 100
                :varlevelsup 0
                :varnoold 1
                :varoattno 1
                :location -1
                }
            :resno 3
            :resname empname
                :ressortgroupref 0
            :resorigtbl 124176
            :resorigcol 1
            :resjunk false
            }
            {TARGETENTRY
                :expr
                {VAR
                    :varno 65001
                :varattno 4
                :vartype 25
                :vartypmod -1
                :varcollid 100
                :varlevelsup 0
                :varnoold 1
                :varoattno 2
                :location -1
                }
            :resno 4
            :resname emplocation
                :ressortgroupref 0
            :resorigtbl 124176
            :resorigcol 2
            :resjunk false
            }
        )
        :qual <>
        :extParam (b)
        :allParam (b)
        :flow <>
        :dispatch 2
        :nMotionNodes 2
        :nInitPlans 0
        :sliceTable <>
        :lefttree
            {HASHJOIN
                :plan_node_id 2
            :startup_cost 0.00
            :total_cost 862.00
            :plan_rows 1
            :plan_width 28
            :targetlist (
                {TARGETENTRY
            :expr
                {VAR
                    :varno 65000
                :varattno 1
                :vartype 25
                :vartypmod -1
                :varcollid 100
                :varlevelsup 0
                :varnoold 2
                :varoattno 1
                :location -1
                }
            :resno 1
            :resname empname
                :ressortgroupref 0
            :resorigtbl 0
            :resorigcol 0
            :resjunk false
            }
                {TARGETENTRY
                    :expr
                    {VAR
                        :varno 65000
                    :varattno 2
                    :vartype 23
                    :vartypmod -1
                    :varcollid 0
                    :varlevelsup 0
                    :varnoold 2
                    :varoattno 2
                    :location -1
                    }
                :resno 2
                :resname empid
                    :ressortgroupref 0
                :resorigtbl 0
                :resorigcol 0
                :resjunk false
                }
                {TARGETENTRY
                    :expr
                    {VAR
                        :varno 65001
                    :varattno 1
                    :vartype 25
                    :vartypmod -1
                    :varcollid 100
                    :varlevelsup 0
                    :varnoold 1
                    :varoattno 1
                    :location -1
                    }
                :resno 3
                :resname empname
                    :ressortgroupref 0
                :resorigtbl 124176
                :resorigcol 1
                :resjunk false
                }
                {TARGETENTRY
                    :expr
                    {VAR
                        :varno 65001
                    :varattno 2
                    :vartype 25
                    :vartypmod -1
                    :varcollid 100
                    :varlevelsup 0
                    :varnoold 1
                    :varoattno 2
                    :location -1
                    }
                :resno 4
                :resname emplocation
                    :ressortgroupref 0
                :resorigtbl 124176
                :resorigcol 2
                :resjunk false
                }
            )
            :qual <>
            :extParam (b)
            :allParam (b)
            :flow
                {FLOW
                    :flotype 0
                :req_move 0
                :locustype 0
                :segindex 0
                :numsegments 1
                :hashExprs <>
                :hashOpfamilies <>
                :flow_before_req_move <>
                }
            :dispatch 0
            :nMotionNodes 1
            :nInitPlans 0
            :sliceTable <>
            :lefttree
                {MOTION
                    :motionID 1
                :motionType 0
                :sendSorted false
                :hashExprs (
                    {VAR
                :varno 65001
                :varattno 1
                :vartype 25
                :vartypmod -1
                :varcollid 100
                :varlevelsup 0
                :varnoold 1
                :varoattno 1
                :location -1
                }
                )
                :hashFuncs 400
                :isBroadcast 0
                :numSortCols 0
                :sortColIdx
                    :sortOperators
                    :collations
                    :segidColIdx 0
                :plan_node_id 3
                :startup_cost 0.00
                :total_cost 431.00
                :plan_rows 1
                :plan_width 16
                :targetlist (
                    {TARGETENTRY
                :expr
                    {VAR
                        :varno 65001
                    :varattno 1
                    :vartype 25
                    :vartypmod -1
                    :varcollid 100
                    :varlevelsup 0
                    :varnoold 1
                    :varoattno 1
                    :location -1
                    }
                :resno 1
                :resname empname
                    :ressortgroupref 0
                :resorigtbl 124176
                :resorigcol 1
                :resjunk false
                }
                    {TARGETENTRY
                        :expr
                        {VAR
                            :varno 65001
                        :varattno 2
                        :vartype 25
                        :vartypmod -1
                        :varcollid 100
                        :varlevelsup 0
                        :varnoold 1
                        :varoattno 2
                        :location -1
                        }
                    :resno 2
                    :resname emplocation
                        :ressortgroupref 0
                    :resorigtbl 124176
                    :resorigcol 2
                    :resjunk false
                    }
                )
                :qual <>
                :extParam (b)
                :allParam (b)
                :flow <>
                :dispatch 0
                :nMotionNodes 1
                :nInitPlans 0
                :sliceTable <>
                :lefttree
                    {SEQSCAN
                        :plan_node_id 4
                    :startup_cost 0.00
                    :total_cost 431.00
                    :plan_rows 1
                    :plan_width 16
                    :targetlist (
                        {TARGETENTRY
                    :expr
                        {VAR
                            :varno 1
                        :varattno 1
                        :vartype 25
                        :vartypmod -1
                        :varcollid 100
                        :varlevelsup 0
                        :varnoold 1
                        :varoattno 1
                        :location -1
                        }
                    :resno 1
                    :resname empname
                        :ressortgroupref 0
                    :resorigtbl 124176
                    :resorigcol 1
                    :resjunk false
                    }
                        {TARGETENTRY
                            :expr
                            {VAR
                                :varno 1
                            :varattno 2
                            :vartype 25
                            :vartypmod -1
                            :varcollid 100
                            :varlevelsup 0
                            :varnoold 1
                            :varoattno 2
                            :location -1
                            }
                        :resno 2
                        :resname emplocation
                            :ressortgroupref 0
                        :resorigtbl 124176
                        :resorigcol 2
                        :resjunk false
                        }
                    )
                    :qual (
                        {OPEXPR
                    :opno 98
                    :opfuncid 67
                    :opresulttype 16
                    :opretset false
                    :opcollid 0
                    :inputcollid 100
                    :args (
                        {VAR
                    :varno 1
                    :varattno 1
                    :vartype 25
                    :vartypmod -1
                    :varcollid 100
                    :varlevelsup 0
                    :varnoold 1
                    :varoattno 1
                    :location -1
                    }
                        {CONST
                            :consttype 25
                        :consttypmod -1
                        :constcollid 100
                        :constlen -1
                        :constbyval false
                        :constisnull false
                        :location 0
                        :constvalue 9 [ 0 0 0 9 82 97 109 98 111 ]
                        }
                    )
                    :location 0
                    }
                    )
                    :extParam (b)
                    :allParam (b)
                    :flow
                        {FLOW
                            :flotype 0
                        :req_move 0
                        :locustype 0
                        :segindex 0
                        :numsegments 0
                        :hashExprs <>
                        :hashOpfamilies <>
                        :flow_before_req_move <>
                        }
                    :dispatch 0
                    :nMotionNodes 0
                    :nInitPlans 0
                    :sliceTable <>
                    :lefttree <>
                    :righttree <>
                    :initPlan <>
                    :operatorMemKB 0
                    :scanrelid 1
                    }
                :righttree <>
                :initPlan <>
                :operatorMemKB 0
                }
            :righttree
                {HASH
                    :plan_node_id 5
                :startup_cost 431.00
                :total_cost 431.00
                :plan_rows 1
                :plan_width 12
                :targetlist (
                    {TARGETENTRY
                :expr
                    {VAR
                        :varno 65001
                    :varattno 1
                    :vartype 25
                    :vartypmod -1
                    :varcollid 100
                    :varlevelsup 0
                    :varnoold 2
                    :varoattno 1
                    :location -1
                    }
                :resno 1
                :resname empname
                    :ressortgroupref 0
                :resorigtbl 0
                :resorigcol 0
                :resjunk false
                }
                    {TARGETENTRY
                        :expr
                        {VAR
                            :varno 65001
                        :varattno 2
                        :vartype 23
                        :vartypmod -1
                        :varcollid 0
                        :varlevelsup 0
                        :varnoold 2
                        :varoattno 2
                        :location -1
                        }
                    :resno 2
                    :resname empid
                        :ressortgroupref 0
                    :resorigtbl 0
                    :resorigcol 0
                    :resjunk false
                    }
                )
                :qual <>
                :extParam (b)
                :allParam (b)
                :flow <>
                :dispatch 0
                :nMotionNodes 0
                :nInitPlans 0
                :sliceTable <>
                :lefttree
                    {SEQSCAN
                        :plan_node_id 6
                    :startup_cost 0.00
                    :total_cost 431.00
                    :plan_rows 1
                    :plan_width 12
                    :targetlist (
                        {TARGETENTRY
                    :expr
                        {VAR
                            :varno 2
                        :varattno 1
                        :vartype 25
                        :vartypmod -1
                        :varcollid 100
                        :varlevelsup 0
                        :varnoold 2
                        :varoattno 1
                        :location -1
                        }
                    :resno 1
                    :resname empname
                        :ressortgroupref 0
                    :resorigtbl 124170
                    :resorigcol 1
                    :resjunk false
                    }
                        {TARGETENTRY
                            :expr
                            {VAR
                                :varno 2
                            :varattno 2
                            :vartype 23
                            :vartypmod -1
                            :varcollid 0
                            :varlevelsup 0
                            :varnoold 2
                            :varoattno 2
                            :location -1
                            }
                        :resno 2
                        :resname empid
                            :ressortgroupref 0
                        :resorigtbl 124170
                        :resorigcol 2
                        :resjunk false
                        }
                    )
                    :qual (
                        {OPEXPR
                    :opno 98
                    :opfuncid 67
                    :opresulttype 16
                    :opretset false
                    :opcollid 0
                    :inputcollid 100
                    :args (
                        {VAR
                    :varno 2
                    :varattno 1
                    :vartype 25
                    :vartypmod -1
                    :varcollid 100
                    :varlevelsup 0
                    :varnoold 2
                    :varoattno 1
                    :location -1
                    }
                        {CONST
                            :consttype 25
                        :consttypmod -1
                        :constcollid 100
                        :constlen -1
                        :constbyval false
                        :constisnull false
                        :location 0
                        :constvalue 9 [ 0 0 0 9 82 97 109 98 111 ]
                        }
                    )
                    :location 0
                    }
                    )
                    :extParam (b)
                    :allParam (b)
                    :flow <>
                    :dispatch 0
                    :nMotionNodes 0
                    :nInitPlans 0
                    :sliceTable <>
                    :lefttree <>
                    :righttree <>
                    :initPlan <>
                    :operatorMemKB 0
                    :scanrelid 2
                    }
                :righttree <>
                :initPlan <>
                :operatorMemKB 0
                :skewTable 0
                :skewColumn 0
                :skewInherit false
                :skewColType 0
                :skewColTypmod 0
                :rescannable false
                }
            :initPlan <>
            :operatorMemKB 0
            :prefetch_inner true
            :prefetch_joinqual false
            :prefetch_qual false
            :jointype 0
            :joinqual <>
            :hashclauses (
                {OPEXPR
            :opno 98
            :opfuncid 67
            :opresulttype 16
            :opretset false
            :opcollid 0
            :inputcollid 100
            :args (
                {VAR
            :varno 65001
            :varattno 1
            :vartype 25
            :vartypmod -1
            :varcollid 100
            :varlevelsup 0
            :varnoold 1
            :varoattno 1
            :location -1
            }
                {VAR
                    :varno 65000
                :varattno 1
                :vartype 25
                :vartypmod -1
                :varcollid 100
                :varlevelsup 0
                :varnoold 2
                :varoattno 1
                :location -1
                }
            )
            :location 0
            }
            )
            :hashqualclauses <>
            }
        :righttree <>
        :initPlan <>
        :operatorMemKB 0
        }
    :rtable (
            {RTE
    :alias <>
    :eref
        {ALIAS
            :aliasname bar
            :colnames ("empname" "emplocation")
        }
    :rtekind 0
    :relid 124176
    :relkind 000
    :lateral false
    :inh false
    :inFromCl true
    :requiredPerms 2
    :checkAsUser 0
    :selectedCols (b)
    :modifiedCols (b)
    :forceDistRandom false
    :securityQuals <>
    }
        {RTE
            :alias <>
        :eref
            {ALIAS
                :aliasname foo
                :colnames ("empname" "empid")
            }
        :rtekind 0
        :relid 124170
        :relkind 000
        :lateral false
        :inh false
        :inFromCl true
        :requiredPerms 2
        :checkAsUser 0
        :selectedCols (b)
        :modifiedCols (b)
        :forceDistRandom false
        :securityQuals <>
        }
    )
    :resultRelations <>
    :utilityStmt <>
    :subplans <>
    :rewindPlanIDs (b)
    :result_partitions <>
    :result_aosegnos <>
    :queryPartOids <>
    :queryPartsMetadata <>
    :numSelectorsPerScanId <>
    :rowMarks <>
    :relationOids (o 124176 124170 124170 124176)
    :invalItems <>
    :nParamExec 0
    :nMotionNodes 2
    :nInitPlans 0
    :intoPolicy <>
    :query_mem 0
    :intoClause <>
    :copyIntoClause <>
    :refreshClause <>
    :metricsQueryType 0
    }
```

</details>

### Planned Statement (Printed by Explain)

```sql
QUERY PLAN
-------------------------------------------------------------------------------------------------
 Gather Motion 2:1  (slice2; segments: 2)  (cost=0.00..862.00 rows=1 width=28)
   ->  Hash Join  (cost=0.00..862.00 rows=1 width=28)
         Hash Cond: (bar.empname = foo.empname)
         ->  Redistribute Motion 2:2  (slice1; segments: 2)  (cost=0.00..431.00 rows=1 width=16)
               Hash Key: bar.empname
               ->  Seq Scan on bar  (cost=0.00..431.00 rows=1 width=16)
                     Filter: (empname = 'Rambo'::text)
         ->  Hash  (cost=431.00..431.00 rows=1 width=12)
               ->  Seq Scan on foo  (cost=0.00..431.00 rows=1 width=12)
                     Filter: (empname = 'Rambo'::text)
 Optimizer: Pivotal Optimizer (GPORCA)
```

# Lifecyle during Exploration, Implementation and Optimization Phases

[[images/OptimizationImplemenationExploration.png]]

1) Start with a group optimization job for the ROOT group.
2) This first schedules a group implementation job and waits for it to finish.
3) The group implementation job first starts a group exploration job and waits for that to finish.
4) The group exploration job starts an expression exploration job for every logical expression in the group and suspends itself.
5) Each expression exploration job first starts a group exploration job for its child groups.
6) Once the group exploration of the children is done, the expression exploration job schedules all applicable exploration transforms for this expression.
7) Once the expression exploration jobs for our first group are all done, the group exploration job checks whether any new expressions have been created, and schedules additional expression exploration jobs for them. This process goes on until no more new expressions are being generated. At that point, exploration is finished for all groups and expressions in Memo.
8) With the exploration phase finished, we are back to the group implementation task for our root group. This can now proceed to scheduling expression implementation jobs for all the logical expressions in the group.
9) Each expression implementation job first implements a group implementation job for its child groups.
10) Once that is done, it schedules a transformation job for every applicable implementation xform. Once these xforms are done, the job is finished.
11) When all the expression implementation jobs are finished, the group implementation job is finished.
12) With the implementation phase finished, the group optimization job can now schedule an expression optimization job, each of which represents an optimization request, for every physical expression in the group. How many optimization requests (sets of child contexts) we try depends on the operator (CPhysical::UlOptRequests()).
13) Each expression optimization job iterates once over its non-scalar children (first to last or last to first, depending on the operator), generating a context for the child group. It then schedules a group optimization task for that context and waits for its completion (this process gets short-cut if the context has already been optimized). Once this current child group optimization task is complete, it checks whether it makes sense to continue (e.g. whether we found a valid plan for the previous child and whether we already exceeded the cost limit). If needed, the job is finished early at this point. Otherwise, we continue with the next child.
14) When we have optimized all the child groups, we add enforcers for required plan properties, if needed.
15) With that finished, the group optimization job can now schedule additional expression optimization jobs for any enforcers added to the group during optimization.
16) When no more new enforcers are being added to the group, the optimization phase is finished and we can extract the optimal plan.

