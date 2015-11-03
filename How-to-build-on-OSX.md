Please follow the following steps:

    cd gpAux
    git submodule init
    git submodule update
    make sync_tools
    make HOME=`pwd` devel

If you hit issue with **pljava**, just comment it out from the **gpAux/extensions/Makefile**.