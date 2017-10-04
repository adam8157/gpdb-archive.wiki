Example of usage of Orchestration Framework, using gp_upgrade

**gp_ugrade** has several subcommands that represent steps in the upgrade process.  Below are descriptions of each, with references to how the [Orchestration Framework](https://docs.google.com/document/d/1F8wGQHIMemXqfO0TY9dSRIHI1W_2cuwxvcRRwSG9AEw/edit?ts=59caea09), and in particular the sidecar DB, are employed during an upgrade. The steps below are described out of order in which they will proceed, to help with formatting images. Each step except the very first, "check" step, relies on the ones before it, and have validation via reading the upgrade status in the sidecar DB that the previous, required step was completed successfully.

# gp_upgrade upgrade

The "[upgrade](https://github.com/greenplum-db/gpdb/wiki/gp_upgrade#gp_upgrade-upgrade--orchestration-)" process kicks off the actual upgrade, after preliminary checks have succeeded. Consider the following timing diagram for the phases of upgrade. This is for the “Happy Path” only, wherein all requests succeed.

![image alt text](images/gp_upgrade_using_orchestration_framework_0.png)

* First, the GPDB master is upgraded while the gp_upgrade process synchronously waits. 

* Second, all the segments get their  upgrade command.

* Third, gp_upgrade starts a monitor process that will both update humans about current status and react to overall success or failure (see monitor section below).

* Finally, gp_upgrade exits, having started that monitor in its place.

Consider what that means if the sidecar is the GPDB Master running in "utility mode". The first phase of gp_upgrade calls for pg_upgrade of the Master database only. While the Master is down, gp_upgrade can be written to expect no communication with its read/write storage. Instead, it can monitor the progress and output of pg_upgrade, and after that success, restart and reconnect to an upgraded GPDB Master to move on to the next phases with the segments. 

What about failure by pg_upgrade on GPDB Master? In that case, gp_upgrade would report the failure of pg_upgrade and stop. But it would not be able to write state about that failure into its sidecar, nor will gp_upgrade be restartable without its sidecar. That may still be workable: gp_upgrade cannot automatically proceed in case the the Master failed to upgrade. It means that human intervention is necessary (to recover the Master via Standby or backup, and try again). Thus, if the use-case for a tool like gp_upgrade can be implemented in phases, it may be possible to accommodate GPDB Master, in utility mode, as a sidecar.

Thus, the GPDB Master running in "utility mode" is an option for implementing the “upgrade” subcommand, with a tradeoff that the phase that upgrades the GPDB Master itself must be a synchronous phase within the “upgrade” tool. If the sidecar is external and independent, then the GPDB Master and all its segment hosts can be upgraded in parallel.

# gp_upgrade check

The "[check](https://github.com/greenplum-db/gpdb/wiki/gp_upgrade#gp_upgrade-checkvalidate)" subcommand examines the existing, old system to see if an upgrade is possible and point out any steps, like vacuuming, that could help speed the future upgrade. Many of the steps of “check” are done on Master only, such as gpcheckcat and analyzedb. However, these can be very long-running processes, and the “check” process may exit early if the user is on a remote terminal to Master. Thus, the “check” subcommand should be written to daemonize the gpcheckcat and analyzedb processes, and be able to report back on their success or failure. That is a good use-case for an asynchronous call, employing a local CommandListener to monitor the progress of the long-running commands, and update the sidecar DB with the results via a message to the State Listener. 

# gp_upgrade prepare

 The "[prepare](https://github.com/greenplum-db/gpdb/wiki/gp_upgrade#gp_upgrade-prepare--checkvalidate-again--orchestration)" subcommand puts the cluster into a state ready to upgrade, so it should preserve the segment host information, etc., for later access when the GPDB instance is in the middle of the upgrade. It will store this important info in the sidecar DB. It has a set of criteria that must be true in order to succeed.

# gp_upgrade monitor

The "[monitor](https://github.com/greenplum-db/gpdb/wiki/gp_upgrade#gp_upgrade-monitor--monitoring-)" subcommand has the responsibilities to update users about the current state of each segment, and also to react to overall success and failure. At a minimum, it can send synchronous commands, as a Command Process to each segment to determine what state pg_update is in, including which database file is currently under process by pg_upgrade. It can also read and write to the sidecar DB for all segment state. This monitor process should be designed to be idempotent, to allow multiple users to be running it and watching updates on any host that has access to the Command Process and its sidecar DB. This implies that any reaction by the monitor process, to overall success or failure (such as running gpstart on a newly upgraded cluster), should be done with database locking, to prevent multiple reactions. Furthermore, if the upgrade takes many hours, it is important to implement the monitor process such that it can be terminated and restarted at will, to pick up where it left off.

# gp_upgrade validate

The "[validate](https://github.com/greenplum-db/gpdb/wiki/gp_upgrade#gp_upgrade-validate--checkvalidate--orchestration-)" subcommand is run after a successful upgrade, to exercise the cluster and validate its correct performance. Success or failure is written into the sidecar database.

# gp_upgrade cleanup

The "cleanup" subcommand is run after a successful upgrade, to remove unwanted, leftover components. Success or failure is written into the sidecar database.

