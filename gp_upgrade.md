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
* Validates the ability of pg_upgrade to handles database upgrades
* Runs pre-flight checks to ensure the database is in a state in which it can be upgraded
* Give estimations on amount of time to upgrade

## 3. Business Goals (why do this?)

* Enabling movement from older version to newer version promotes adoption of new features
* Not all users have the ability to do Backup&Restore of the database
* As the Greenplum codebase moves forward sunsetting older versions helps reduce the necessary knowledge footprint

## 4. Preliminary Research (what do we need to know better)

* Ability to leverage pg_upgrade as a solution for Greenplum
* Which language to write the tool in that will allow for the features required, create a solid platform for reuse and interest developers in it’s creation
* Metrics around time necessary to complete the upgrade
* Preferences for CLI interactions and feedback

## 5. Product Goals (what solution will we implement?)
### Overview

gp_upgrade is a utility that will be written in Go in order to prep a Greenplum Database cluster for upgrade. Execute pg_upgrade in a distributed manner and then do a final cleanup of the database. 
 
### Implementation details

gp_upgrade will be developed in a branch in the main Greenplum DB repository. In this manner development can be done in the open and not cause a major addition to the GPDB codebase (Go) until the utility enters a state in which it brings value.

gp_upgrade will leverage pg_upgrade in order to do the upgrade process. The main focus being on the copy version of pg_upgrade which duplicates data files over the link and modify version of pg_upgrade that will rewrite files as it goes through the process, essentially creating a non-reversible file change on data files.

A large part of the early work will go into setting up the pre-upgrade check so users can determine if there is a body of work that needs to be done previous to the upgrade. This will also help them decide if using gp_upgrade is the right process among other options ( backup & restore, gptransfer ) for their database.

The target of this feature is GPDB 5 to 6, though it will likely encompass migrating GPDB 4 clusters up too.

### Use Cases

Acme Corp has been running GPDB 5 for the past year and they would like to upgrade to GPDB 6. The amount of time that they need to upgrade does not allow them the downtime in order to take a backup and restore it into a fresh cluster. They need to find a way to do the upgrade in parallel and not transfer the data out and back into the database.

Jesse has been asked to look at ways to upgrade their Greenplum cluster and she needs to decide between which of a few different methods to complete the process.


### Feature Work

gp_upgrade is being broken into 4 large tracks of work: check/validate, orchestration, monitoring and cleanup. 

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
