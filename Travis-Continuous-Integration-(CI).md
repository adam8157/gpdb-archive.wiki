The Greenplum Database Open Source project has a Travis Continuous Integration (CI) build setup for the *master* branch as well as all *Pull Requests*.  Here is the project's Travis-CI.org page:

Travis CI: https://travis-ci.org/greenplum-db/gpdb/branches

Notes:
* Due to the nature of the Travis CI container (Docker) build environment, the CI is only building the main gpdb server, gpMgmt, gpfdist, gpmapreduce and orafce components
* installcheck is not run.
* The gpdb server is currently built with the following configuration:
  * `./configure --with-openssl --with-ldap --with-libcurl --prefix=${TRAVIS_BUILD_DIR}/gpsql --with-apr-config=${TRAVIS_BUILD_DIR}/tools/bin/apr-1-config --disable-orca --disable-gpcloud --enable-pxf`
  * Ubuntu 14.04.5 LTS
  * GCC: (Ubuntu/Linaro 6.3.0-18ubuntu2~14.04) 6.3.0 20170519
  * More build system information: https://travis-ci.org/greenplum-db/gpdb#L7
