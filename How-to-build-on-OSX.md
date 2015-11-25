Please follow the following steps:

    cd gpAux
    git submodule init
    git submodule update
    make sync_tools
    make HOME=`pwd` devel

If you hit issue with **pljava**, make sure you have JAVA 1.6, since **pljava** doesn't work with JDK 1.7 or JDK 1.8 yet.

To get JAVA 1.6 for OSX, you can visit https://support.apple.com/kb/DL1572?locale=en_US