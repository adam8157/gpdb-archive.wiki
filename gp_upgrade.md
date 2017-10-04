# Feature Narrative - gp_upgrade

Problem Defined
[Pending | In-Progress | **Complete**]

Plan Scoped
[Pending | In-Progress | **Complete**]

Plan Incepted
[Pending | **In-Progress** | Complete]

Feature Released
[Pending | **In-Progress** | Complete]

## 1. Summary

Users expect Greenplum clusters to be able to be upgrade from one version to the next in order to take advantage of the latest features. Within a minor release the stance is that there are no incompatible pieces which would prevent a user from replacing the binary from one version to the other. When major upgrades take place though we are allowed to break this convention in order to make catalog changes, filesystem changes and reformat the format of the data saved on disk. The PostgreSQL utility pg_upgrade provides the ability to do this on a single database, the goal of the gp_upgrade feature is to create a tool that coordinates this in a Greenplum Cluster.

## 2. Problems this Solves

* Enables users to upgrade the database through major version
* Validates the ability of pg_upgrade to handle database upgrades
* Runs pre-flight checks to ensure the database is in a state in which it can be upgraded
* Give estimations on amount of time to upgrade

## 3. Business Goals (why do this?)

* Enabling movement from older version to newer version promotes adoption of new features
* Not all users have the ability to do Backup&Restore of the database
* As the Greenplum codebase moves forward sunsetting older versions helps reduce the necessary knowledge footprint

## 4. Preliminary Research (what do we need to know better)

* Ability to leverage pg_upgrade as a solution for Greenplum
* Which language to write the tool in that will allow for the features required, create a solid platform for reuse and interest developers in its creation
* Metrics around time necessary to complete the upgrade
* Preferences for CLI interactions and feedback

## 5. Product Goals (what solution will we implement?)
### Overview

gp_upgrade is a utility that will be written in Go in order to prep a Greenplum Database cluster for upgrade. Execute pg_upgrade in a distributed manner and then do a final cleanup of the database. 
 
### Implementation details

gp_upgrade will use an [orchestration framework](orchestration_framework.md) to help manage the Greenplum Database

gp_upgrade will be developed in a branch in the main Greenplum DB repository. In this manner development can be done in the open and not cause a major addition to the GPDB codebase (Go) until the utility enters a state in which it brings value.

gp_upgrade will leverage pg_upgrade in order to do the upgrade process. The main focus being on the copy version of pg_upgrade which duplicates data files over the link and modify version of pg_upgrade that will rewrite files as it goes through the process, essentially creating a non-reversible file change on data files.

A large part of the early work will go into setting up the pre-upgrade check so users can determine if there is a body of work that needs to be done previous to the upgrade. This will also help them decide if using gp_upgrade is the right process among other options ( backup & restore, gptransfer ) for their database.

The target of this feature is GPDB 5 to 6, though it will likely encompass migrating GPDB 4 clusters up too.

### Use Cases

Acme Corp has been running GPDB 5 for the past year and they would like to upgrade to GPDB 6. The amount of time that they need to upgrade does not allow them the downtime in order to take a backup and restore it into a fresh cluster. They need to find a way to do the upgrade in parallel and not transfer the data out and back into the database.

Jesse has been asked to look at ways to upgrade their Greenplum cluster and she needs to decide between which of a few different methods to complete the process.


### Feature Work

gp_upgrade is being broken into 4 large tracks of work: check/validate, orchestration, monitoring and cleanup. 

#### gp_upgrade check/validate

gp_upgrade will perform a variety of checks to see if the database cluster is in a state where it could be upgraded. The intention here is to help the database administrator have the system in the best possible state before embarking upon an upgrade and to help estimate that amount of time needed to do an upgrade.

Parts of check/validate

- capture cluster config from master
- version validation, to make sure we can upgrade this version
- determine state of all segments and master ( currently in optimal primary/mirror state )
- get addons list - check for packages to help determine what needs to be done with them during upgrade
- disk-space - determine amount of disk space on cluster ( upgrade will write new files )
- catalog-health - look for a clean catalog ( gpcheckcat ) that doesn't have errors
- stats - collect stats on databases, tables, users
- vac-stats - look for last time tables were vac'd to determine if a pre-upgrade vac could optimize downtime
- object-count - count objects in the database and determine which are numerics. use this information to help estimate run time
- estimate - produce estimate of upgrade runtime

#### gp_upgrade prepare ( check/validate again + orchestration)

gp_upgrade will guide the system to the proper state in order to enact the upgrade process. Where check is done days to weeks ahead of time. Prepare would happen immediately before the system upgrade. Many of the check pieces would be run again to ensure their state has not changed. In addition we add

- config-target - capture ( and potentially create ) configuration information for the cluster which we are upgrading to
- state-target - ensure target health is in alignment with the source health. We are copying files from one master/segment directory to the new versions master/segment directory so they need to be in sync
- version validation - make sure the from and to version are compatible
- block access - reconfigure pg_hba so we don't have anyone sneaking in and trying to start and change the DB

#### gp_upgrade upgrade ( orchestration )

gp_upgrade at this point starts to upgrade the master and segment hosts. This is done by calling pg_upgrade on each of the postgres databases that make up the cluster. There will be options to use copy mode, which copies that data files and then transforms them or hard-link mode. Which create a link to the file and then transforms them. The second mode ( hard-link ) is a destructive mode in that one cannot reverse the process once it has been started as you are changing the format of the data files themselves the old database version would have used. 

The process will be setup such that it runs on the master first and then runs in parallel on all of the primary segments. Once that is done running it would be possible to run the database as the master and primaries will all be converted. Additionally one could fall back to the old system by using the standby master and all of the mirror segments. A second part of the process would be to then upgrade the mirrors and then the standby master.

#### gp_upgrade validate ( check/validate + orchestration )

This will be a set of tests to validate what has been upgraded matches what was originally there. Implementation paths here are still being discussed. Having matching object counts would be a first step. Checking number of rows per table would take this a bit deeper. Getting into doing an checksum of data in a table would be possible but we have generally found the time required to do this across hundreds of TBs of data is not something most are willing to wait for.

#### gp_upgrade monitor ( monitoring )

The overall goal here is a process to check in on how the pg_upgrade processes are running. It should give good feedback to the operator that is enacting the process and help keep them informed of how far along they are and in what state each of the process are. 

We are having a realization while working on this that there is some work that can be done on the manner in which GPDB generally handles tasks it needs to enact across the cluster. We may look at an implementation of a shared cluster state agent we use for the process.

#### gp_upgrade cleanup ( cleanup )

This phase will be do clean up the old GPDB version and associated files once it has been decided that the upgrade is successful. This might be run immediately after the upgrade or a user may wish to wait weeks or even months after the upgrade has happened to cleanup files.


## 6. Risks and Unknowns

Go as a programming language is new to Greenplum Database but provides a new set of capabilities and untangles some of the issues we have seen with using Python on the system. It also opens up the database to a new set of contributors to the ecosystem. 

Time estimation on a variety of platforms can be complicated. Creating best case numbers is not difficult, but try to be more dynamic and generate numbers that are specifically applicable to a given system presents a challenge.

## 7. Next Steps

The GPDB M&M is working along the tracks of work outlined within the Feature Work section.

PM/Design needs to do further work on CLI design and user testing

Work on a set of test to integrate with pg_upgrade and provide more feedback on command and control of that utility and any potential modifications that are needed

## 8. Feedback from Customers and Stakeholders

General feedback thus far has that been the safest way to upgrade to ideally be a backup and restore. We are aiming to provide similar level of confidence with this tool.

Feedback on user interface and potential tests to be ran is constantly evolving at this point.

## 9. Design Notes

Engineering is eager to take this opportunity to write any new utilities in Golang. We have reasonably strong buy-in that this is a good technical approach because of Golang’s concurrency primitives. We see this as a product feature as well, because GPDB utilities’ Python dependency proves to be a headache for many customers.
