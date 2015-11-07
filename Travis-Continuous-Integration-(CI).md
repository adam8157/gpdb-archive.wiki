The Greenplum Database Open Source project has a Travis Continuous Integration (CI) build setup for the *master* branch as well as all *Pull Requests*.  Here is the project's Travis-CI.org page:

Travis CI: https://travis-ci.org/greenplum-db/gpdb

Note(s):
* Due to the nature of the Travis CI container (docker) build environment the CI is only building the main server, gpMgmt, gpfdist, gpmapreduce and orafce components.
* The testing processes take much more resources which are currently not available in the container.  I will see what options we have to get installcheck running.
* The server is currently built with the following configuration:
  * Ubuntu 12.04.5 LTS
  * GCC 4.6.3
  * configure --with-openssl --with-ldap --with-libcurl
