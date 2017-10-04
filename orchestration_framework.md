An Orchestration Framework for gp_upgrade, gpstart, gpstop, and similar cluster-wide Greenplum utilities.

May change over time! Contact: Management and Monitoring Team via slack: gpdb-mm or email: gpdb-mm@pivotal.io

Operating a Greenplum (GPDB) cluster often requires sending the same command to each segment. This document proposes an orchestration framework for such communication, including a "sidecar" database and an important “push” channel from segment host to master, to facilitate cloud-native operation of GPDB.

### Architectural Diagram

![image alt text](images/orchestration_framework_0.png)

### On Master

* The Command Process is a short-lived executable, initiated by typing a command such as "gp_upgrade" on the Master node, or standby node, or any node which has access to the sidecar database. The Command Process issues synchronous control commands to each of the segments via a gRPC Send Library, receiving a synchronous result that summarizes the results from each segment. The Command Process reads from, and writes information to, a sidecar database. Once a summary response is available from the gRPC Send Library, the Command Process terminates. To prevent multiple, simultaneous calls to commands like “gpstart”, the command process can hold some kind of database lock.

* The gRPC Send Library is a custom GPDB library that is statically linked to Command executables. It handles the multiplexing of one command to all N segment hosts, and summarizing the results. It also provides a seam for future features, such as reusing connections, or establishing a long-running Command Process as a service that would be an endpoint for a CLI interface for GPDB utilities.

* The State Listener is a service that receives messages via a well-defined gRPC API. The state updates it receives are pushed from the segment hosts, and the information is stored in the sidecar database. One example of such state would be the readiness state pushed from the segment host when it is rebooted, which is particularly important for cloud-native operation. The State Listener service may be redundantly served on Standby Master or elsewhere. The service itself is stateless. It is discoverable by segment hosts (see discoverability discussion below). The existence of this listener could be misinterpreted as a commitment to always use an asynchronous command flow, wherein commands from Master are all answered out-of-band via this listener. To the contrary, for simple situations, a synchronous flow, wherein Master gets responses directly, waiting for a synchronous answer, is often simpler and preferred. 

* The sidecar database may be implemented in various ways, including a separate Postgres instance (independent of GPDB), or a reuse of GPDB Master via utility-mode, or an instance of SQLite, or a cloud-provided, highly-available MySQL abstraction. An SQL interface is required by this design. Mirroring is advised for an enterprise environment. If the sidecar is Postgres, it is probably the same version as used by GPDB. Although the sidecar is shown as running on Master, it can be run on any host to which the Command Process and State Listener can connect. The sidecar DB may be shared with other tools like WLM and GPCC. The sidecar DB is the means by which distributed management is organized and synchronized.

### On Segment Hosts

* The Command Listener on each of the segment hosts is a persistent agent, with the responsibility to do each command’s work, such as starting a local pg_upgrade process in response to an incoming gp_upgrade command. The agent itself is stateless. On the diagram, the Command Listener agent has another responsibility, to register the presence of the host/segment(s) with the State Listener when the segment host boots up. This implies that the Command Listener will be able to discover the State Listener when it boots up. Given the ability to send state, the Command Listener agent could be given additional responsibilities, to push other state changes from segment to Master, whenever they happen (that optional flow of information is something to be designed at the next level of detail, not in this proposal). The Command Listener includes an API for being told to transmit (flush) its segment’s current state into a State Listener. In this way, the Command Listener facilitates a round-trip diagnostic, started on Master, that exercises both the segment’s Command Listener and its discovery of a State Listener.

* The gRPC Send Library within the segment host node indicates a reuse of the same statically-linked library used by the Command Process, and as such it also provides a seam for future features. However, the Send Library on the segment host does not multiplex since it has just one recipient, a single State Listener. 

### On Standby Master (or a Segment Host)

* The sidecar mirror is needed for fault-tolerance of the external database. It can reside on the Standby Master or on any segment host or on a separate VM entirely. 

* Not shown on this diagram, a redundant instance of the State Listener should be running, probably on the Standby Master, in parallel with the instance on Master.

### Discoverability

To provide discoverability of the State Listener on master, there are several possible techniques:

* via static IP address(es) as pre-configured information

* via well-known discovery endpoints

* via DNS

* via UDP broadcast to discover services within a given subnet

### Alternate Scenarios

In the future, the Controller Process can become a persistent agent itself in order to provide a server for a CLI client, like "fly" or “awscli” CLIs. In that way, a user could use a GPDB cli client on any external host (read “from home”) to connect with a Controller Process server that is in contact with the Greenplum cluster. If the Controller Process was long-lived, it could encapsulate and provide the State Listener service as well.

Another variation on this design is to require each segment node to connect to the sidecar database directly, skipping the State Listener. However, this would tightly couple the database logic and database authentication onto each segment node.

Another variation on this design is to use a publish/subscribe message channel in the "control" and “state” pathways.

Another variation on this design is that this orchestration framework, including the sidecar and State Listener, are running in a cluster separate from the Greenplum cluster which has access to that Greenplum cluster. In this way, the lifecycle of the management tools would be independent of the Greenplum cluster.

### Failure recoveries

Consider the following failure and recovery scenarios.

* If any control command fails, that synchronous command will display a failure message to the user, including information about the particular failing segment host.

* When the segment host is rebooted, the Command Listener will attempt to discover the State Listener and register itself. Upon a failure to discover, or failure to connect, the Command Listener can go into a loop of sleep plus retry to rediscover the State Listener.

* If the Master goes down with the sidecar running on it, the "gpactivatestandby" command would include any necessary reconfiguration of the Orchestration Framework itself, such as promoting a mirror of the sidecar database, resetting State Listeners to use that newly promoted database, etc.  

### Watchdog

The Command Listener, the State Listener, and the sidecar DB instances need entities to watch them for failures (to restart the processes for failover to mirrors). Ideally, these services are declaratively defined, so that various cluster management techniques, such as BOSH, can manage them automatically.

For Command Listener, the assumption is that the watchdog will be an external entity such as BOSH. BOSH can be configured to monitor a service endpoint like the gRPC API of the Command Listener, and restart the process or even recreate the VM in case of a failure. Alternatively, the executable could be controlled by systemd in order start and keep the process running.

For State Listener, again an external entity like BOSH could do the job, or the executable can be controlled by systemd. 

For the sidecar DB, the watchdog concept becomes a failover to a mirror. In an enterprise environment, replication of the sidecar is highly recommended. Any failover from sidecar to its mirror could be accomplished via new scripts, or other means like a cloud-supported, high-availability database. If scripts are used, they should be coded with care for automatic, declarative management, as with BOSH. 

### Logging

A plan is needed to collect logs in a consistent place on the segment hosts. There should be some way to transport them back to a user on Master. The logs of the sidecar DB could be maintained in the way that BOSH or whatever deployment tool might dictate. 

### Monitoring

Monitoring should be facilitated by the cluster state information stored in the sidecar database. The Master can always send a request for a segment to report its current state if a monitor wants fresh status.

### Command Ordering

When possible, commands that are multiplexed to the entire cluster will be designed to run in parallel on the segment hosts. Commands that require orderly phases, such as commands that act on primaries first and mirrors second, will require additional control logic, perhaps with locks in the sidecar database. Furthermore, as mentioned above, to prevent multiple, simultaneous calls to commands like "gpstart", the current command process can hold some kind of database lock.

### Questions and Answers

#### Q: Does gRPC handle retry logic if the first request gets dropped on the floor?

gRPC has no built-in retry feature, although there is a RFC proposal for it.

#### Q: Does gRPC do anything to prevent multiple messages from being sent?

gRPC has no built-in built-in support for preventing multiple calls.

#### Q: Does gRPC depend on certain NTP clock synchronization?

No, there is mention in gRPC docs of clock synchronization.

#### Q: How does the Send Library summarize results across segments?

There are two primary options when calling the Send Library, which affect its summary of the results it receives from multiplexing calls to each segment host. The options are 1) to fail fast (any failure of a segment means fail immediately), and 2) to wait for all replies (up to a timeout, tolerating failures and collecting all replies before returning). The calling executable will choose between these options depending on its context and requirements.

#### Q: This framework looks like an asynchronous design, and synchronous operation is also mentioned. What are some best practices?

The framework permits both synchronous and asynchronous implementations of a Command Process. Usually, synchronous logic is simpler, so it is generally preferred over asynchronous designs. The main "asynchronous" use-case mentioned above is for any segment host to announce its availability after reboot, which could kick off some cluster logic (e.g., the appearance of the last, missing segment host kicks off "gpstart")

#### Q: Which GPDB design persona would take responsibility of distributing the gRPC library and starting them with the right State Listener?

The "Natalie" persona would probably do the distribution as part of the basic GPDB installation procedure. Potentially BOSH or Puppet would start up the processes when the system is deployed.

#### Q: How are calls authenticated? How can a segment host authenticate itself as a valid segment for a given cluster? 

gRPC has built-in support for TLS and various related authentication methods based on public-key mechanisms, similar to how the current authentication works in GPDB, using key pairs that are created and exchanged at installation time.

#### Q: Can a segment host reach multiple State Listeners and register redundantly?

Yes, that could happen. The design explicitly mentions multiple State Listener endpoints for redundancy. There are several possible solutions to handle redundant calls. One solution, for certain state updates, is to consider them idempotent, like "I'm alive and want to register myself". These would be allowed to override any previous state. In other words, a strategy of "last caller wins". Other situations may require more complicated logic on part of the consumer of state information, which would be part of API design that is a follow-on exercise using this framework as a basis.

#### Q: For the reuse of the Send Library in the Command Listener, what similar / overlapping methods would exist to merit reuse?

Good point. The main goal of mentioning this particular reuse is to provide a seam for future features. The Send Library implies that messages are proxied, which provides a strong seam. Looking at the Command Process, the Send Library does lots of work to multiplex N commands out of one. In the case of sending from segment host to State Listener, the Send Library is a placeholder that may or may not be implemented in the MVP version.

#### Q: Having a proxy to load balance between these two State Listeners would be cool. How would an operator know about a failure of a State Listener?

See the "watchdog" section for more on keeping processes running. Furthermore, consider that it is easy to have a synchronous round-trip validation command of both command and state channels combined. A synchronous command like "gpstate --listener" could invoke a round trip from Command Process, to segment host, to State Listener. This gpstate command would wait for all segments to successfully, synchronously send state updates to a State Listener. The gpstate command would report any failure to its user. With regards to speed: assuming the gRPC in the long-lived Command Listener maintains an open connection to its State Listener, then the round-trip time would largely be based on the connection speed between Command Process and each segment. In an implementation where the Command Process is also long-lived, the entire round-trip would be expected to be sub-second.

#### Q: Is a UDP discovery secure enough?

True, there is no secure UDP. All of the discovery mechanisms imply that the endpoints being discovered will advertise their existence in some way. However, the State Listener service will require authentication to use, even if it can be discovered publicly. Discovery mechanisms will probably vary widely between cloud native deployments and "naked iron" deployments, so the design and implementation should probably support several alternatives.

#### Q. How about a simpler architecture that eliminates the State Listener: each segment host could write to the sidecar database?

Yes, it would simplify to eliminate the State Listener service. However, having a service API in front of a database is a relatively strong pattern. Consider that without an API and its strong filter, a misbehaving client with direct access to the database would have the ability to write arbitrary records. 

#### Q. Why do we need a sidecar database?

Part of this framework’s duty is to organize and synchronize the control of a distributed system. Even for an MVP implementation, the data store should have consistent reads. Reads from SQL are consistent, which isn’t necessarily the case for simpler, flat files that can be written to at any time by parallel processes, or were being written when the Control Process is traumatically terminated. Furthermore, consider an example of synchronizing control, such as at the end of a successful gp_upgrade of Greenplum, when a monitor system might want to send an email or kick off a validation exercise. This action should be done just once, even if there are multiple monitoring processes running on the terminals of multiple DBAs. The locking mechanism of an SQL database is a standard means for synchronizing control, with ACID properties and well-understood locking semantics.  Instead of SQL, a new locking mechanism on top of some simpler data store could be invented, but the SQL data stores available off the shelf include very lightweight SQLite, all the way up to highly-available cloud-provided systems. From an application point of view, SQL drivers exist and are robust, versus rolling a new, home-grown connection system. Furthermore, the data store for gp_upgrade and other utilities should be replicated in an enterprise environment. Again, SQL alternatives offer this as part of a well-understood feature set.

#### Q. Where should the sidecar database be placed?

The sidecar can run anywhere to which the Command Process can connect. Users and GPDB operators have suggested running the sidecar on the Standby Master, to prevent any additional load on Master. Cloud operators may want a completely separate management cluster.

#### Q. What kind of databases were considered for the sidecar db?

Options like etcd, consul, Berkeley DB (BDB), and others were considered. An important criteria was that in very dynamic, cloud-native situations, VMs can pop into and out of existence rapidly. Any storage with the potential to become "split brained" or “consensus-disabled” has been filtered out on that criteria. In particular, etcd and consul have both shown vulnerabilities to those edge cases when operating in a very dynamic Cloud Foundry, even though the odds of these edge cases occurring is quite low. Furthermore, the application design has standardized on a multiuser/networkable SQL interface, filtering out key-value alternatives. SQL is well-known and available in many implementation alternatives, with ACID properties and well-understood locking semantics.

#### Q. If the sidecar db was implemented by utility-mode GPDB Master, how would that impact gp_upgrade, gpstart, etc.?

When using a "utility mode" connection, the GPDB Master behaves similarly to standard Postgres, storing data locally only, without consulting the segments. In that sense, utility-mode GPDB Master is a candidate as an implementation of the sidecar DB, if the use-cases that involve shutting down GPDB can be validated in each scenario. For example, consider the implementation of gp_upgrade. The first phase of gp_upgrade calls for pg_upgrade of the Master database only. While the Master is down, gp_upgrade can be written to expect no communication with its read/write storage. Instead, it could monitor the progress and output of pg_upgrade, and after that success, restart and reconnect to an upgraded GPDB Master to move on to the next phases with the segments. 

What about failure by pg_upgrade on GPDB Master? In that case, gp_upgrade would report the failure of pg_upgrade and stop. But it would not be able to write state about that failure into its sidecar, nor will gp_upgrade be restartable without its sidecar. That may still be workable: gp_upgrade cannot automatically proceed in case the the Master failed to upgrade. It means that human intervention is necessary (to recover the Master via Standby or backup, and try again). Thus, if the use-case for a tool like gp_upgrade can be implemented in phases, it may be possible to accommodate GPDB Master, in utility mode, as a sidecar. See [more detail about gp_upgrade](gp_upgrade_using_orchestration_framework.md).

