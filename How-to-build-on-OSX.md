Basically follow the instructions from https://github.com/greenplum-db/gpdb/blob/master/README.md

If you got a brand new OSX, please follow instruction from (https://github.com/d/miniature-happiness) to install all the common developing environments (that might be more than you actually need)

After that installation, then you should be able to build with following steps:

Build: Run the following from the local repo of GPDB OSS cloned from https://github.com/xinzweb/gpdb, and switch to `fix_osx_orca` branch.

    make distclean
    ./configure --enable-orca --disable-gpfdist --with-perl --with-python --with-libxml --prefix=/usr/local/gpdb
    make

Install: This will install to /usr/local/gpdb

    make install
    source /usr/local/gpdb/greenplum_path.sh

Setup: This will setup the cluster

    cd gpAux/gpdemo
    make cluster
    source gpdemo-env.sh

Test run: You should be able to login to the GPDB cluster.

    createdb
    psql
