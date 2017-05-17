# Developer Overview of gpperfmon

gpperfmon is a built-in activity monitor that populates tables in the "gpperfmon" database with a variety of info, including a list of slow queries, database usage statistics, system properties, and various other metrics.

<span id="title-text">Design</span>
===================================================

-   [gpmmon](#gpmmon)
-   [gpsmon](#gpsmon)
-   [Query Data Flow](#queryData)

## gpmmon
<a name="gpmmon"></a>
gpmmon runs on the master host and is forked and monitored for restart from the postmaster.

gpmmon has 6 threads:

<span style="text-decoration: underline;">main thread</span>
The main thread has a loop that repeats the following until shutdown:

-   Send dump commands to the gpsmon processes every quantum
-   dump the information received from the gpsmon processes to the \_now and \_tail files
-   Every N quantum's move \_tail data into \_history table (this is called harvest)

<span style="text-decoration: underline;">Connection Manager Thread</span>
The connection manager thread will loop and check to see if there are any hosts that it does not maintain an active connection.

If a connection needs to be made it is made as such:

-   create a pipe and new process to ssh to host and start the gpsmon
-   create a TCP/IP socket connection to the gpsmon process

<span style="text-decoration: underline;">Event Handling Thread</span>
The event handling thread does initialization and error checking of libevent events to all hosts.
It also listens for messages from the gpsmon processes and parses them and adds them to the aggregrated data as they arrive

<span style="text-decoration: underline;">Message Thread</span>
The message thread takes messages from a queue and places sends them via gp\_elog.

<span style="text-decoration: underline;">Harvest Thread</span>
The harvest thread will sleep until the next harvest interval. When the harvest interval arrives it will do the following actions:

-   rename tail files to stage files
-   create new tail files
-   Append data from stage files into \_tail files
-   load data from \_tail files into system history using sql
-   delete \_tail files after successful data load

gpmmon has the following mutexes:

- **Agg mutex**
The agg mutex is used to protect the aggregate data which is accessed from both the main thread and event handling thread

- **Tail File mutex**
The tail file mutex is used to protect access to the physical tail files which are accessed in both the main thread and harvest thread

- **Per host mutex**
The per host mutex is used to protect per host socket state information which is accessed in all threads

- **Logfile mutex**
Protects debug logging to the gpmmon log output file from multiple threads and rotation.

The mutex dead-locking avoidance policy is that no 2 mutexes are held at the same time by a thread.

<span style="text-decoration: underline;">SNMP Thread</span>
This thread is activated only when running on an appliance

The thread has a loop and will do an SNMP report every time the loop repeats.

In between loops there is a delay which is configurable as a GUC

## gpsmon
<a name="gpsmon"></a>

gpsmon has a single thread with an event loop using libevent

gpsmon acts as a udp server to listen to events from postgres processes

gpsmon acts as a tcpip server to listen for Dump(getdata) requests from the gpmmon

Upon recieving udp messages from postgres, the data from postgres is consolidated into the gpsmon data structures

Upon receiving a tcpip message from gpmmon, the only expected message is 'D' (dump / getdata), the current data from gpsmon is sent overt tcpip to the gpmmon.

![gpsmon data flow](https://github.com/greenplum-db/gpdb/wiki/images/gpperfmon_qexec_packet_flow.png)



## Query Data Flow
<a name="queryData"></a>

Query status is sent from the dispatcher process on the master host as UDP packets to localhost

A gpsmon process on the master host picks up the UDP packets

Query text files are populated (with query text and query status) by the dispatcher process on the master host

Query text files are read by the gpmmon every quantuum, if the gpmmon knows about the existance of the query (from receiving a packet from the dispatcher)

Query details are sent by all segments over UDP to localhost and collected by gpsmon on the same box.

gpsmon sends a consolidated state of query detail info every quantuum to the gpmmon over TCP

## Compilation

To have gpperfmon work in gpdb, you must configure the gpdb build with --enable-gpperfmon before compiling.

## Configuration

Set configuration parameters in $MASTER_DATA_DIRECTORY/gpperfmon/conf/gpperfmon.conf

The database must be restarted in order for these to take effect

To see what options are available (by reading the code), look at gpmmon.c in the read_conf_file() function. Here’s a quick summary:

Debug configuration:

* qamode = 1

    * gives special ability to set some quantum, etc. outside of normal limits

* verbose = 1

    * more logging

* min_query_time = 2

    * defines what a "slow" query is.  Any query that lasts this many seconds or longer is a slow query, logged in the queries_history table, which should probably be named “slow_queries”. Similarly, this config should probably be named “slow_query_threshold”. Can be set to 0 to log all queries.

* quantum = 10

    * Quantum controls how frequently text files get their data put in external tables.

    * Note that only certain values are possible: 10, 15, 20, 30, 60.

    * Experimentally, we see that initially after startup, the incoming files are processed into external tables in the  *second* quantum

* harvest_interval = 5

    * how frequently the perfmon external tables are transferred into the *_history heap tables

## Harvest Flow

Take the example of a query that will end up available in `select * from queries_history`:

The first step is that the query needs to be slow -- slower than the configured `min_query_time`. When this happens, a text file gets written to $MASTER_DATA_DIRECTORY/gpperfmon/data/

* Each element is two lines long: first line is a key-value pair and the second line is more info

On the interval "quantum", these text files are gathered into the correct `.dat` file (for the metric type)

These `.dat` files are external tables available to the `gpperfmon` database, and typically start with an underscore.

On the interval "harvest_interval", the database consolidates information from these external tables into a heap table, typically named *_history (e.g. queries_history)

In code, search for gpmondb.c,

	**char*** all_tables[] = { "system", "queries", "iterators", "database", "segment", "filerep", "diskspace" };

This list is used to run through all of these history tables, harvesting info in the same way.

The control loop for harvesting is in gpmmon.c:

	**static void*** harvest_main(apr_thread_t* thread_, **void*** arg_)

## Alert Logging

The current alert log file is named and held in a global static in src/backend/postmaster/syslogger.c, with a name like "gpdb-alert-2017-04-26_155335.csv".

In that file,

    void write_syslogger_file_binary(const char *buffer, int count, int destination)

appears to do the actual write of messages into the file. This method is called by src/backend/utils/error/elog.c, which is in turn called from the global macro defined by elog.h:

	#define elog(elevel, ...)  \

You can find "elog" sprinkled around greenplum C code, logging at various levels including WARNING, ERROR, FATAL, etc. These logs translate into lines in that alert file, which is maintained for the duration of the current greenplum postgres process life.

### Log Harvesting is Different: Only Alerts from Previous Greenplum gpstart Runs Are Moved

As part of the harvest_main() loop in gpmmon.c, all OLD (N-1) alert log files (names like with real names like "gpdb-alert-2017-04-26_155335.csv") are dumped into log_alert_stage, which is defined as an external table of log_alert_tail and deleted. Then as part of the same harvest loop, gpmondb.c has a method

	static bool gpdb_insert_alert_log()

that runs sql

	QRY = "insert into log_alert_history select * from log_alert_tail;";

which moves entries from that tail table into history table.

Important:  the **current** alert file, according to the timestamp in the name, like "gpdb-alert-2017-04-26_155335.csv", is NOT PROCESSED for this harvesting into history. (The current file, most recent, is popped off the stack of all alert files). So the harvest interval will only process OLD files, moving them into history.  Thus, all alerts since the last startup of greenplum are found in the **current** file and will not go into log_alert_history until restart, at which time a new gpdb-alert-<timestamp> file is created. This N-1 logic is found in gpmondb.c, in method

    static void get_alert_log_tail_files(apr_array_header_t *tail_files, apr_pool_t *pool)

## Partitions of History Tables

History tables are generally partitioned by month. At Greenplum reboot time, when the gpmmon process is started, there is a one-time determination if a gpperfmon configuration for "partition_age" has been set. If that value is > 0, it represents a number of months of partitions to keep, and any partitions older than the value will be deleted.
