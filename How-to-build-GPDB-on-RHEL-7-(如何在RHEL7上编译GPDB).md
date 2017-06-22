本文以 RHEL7 为例介绍如何编译、安装和运行开源 GPDB。

1. 下载 Greenplum Database 源代码

  ```bash
  $ git clone https://github.com/greenplum-db/gpdb
  ```

2. 安装依赖库

  Greenplum Database 编译和运行依赖于各种系统库和Python库。需要先安装这些依赖库（包括但不限于）。
  ```bash
  $ sudo yum install curl-devel bzip2-devel python-devel openssl-devel
  ```

  一种安装python库的方法是：
  ```bash
  $ wget https://bootstrap.pypa.io/get-pip.py
  $ sudo python get-pip.py
  $ sudo pip install psi lockfile paramiko setuptools epydoc
  ```

  另一种安装python库的方法是先安装easy_install, 在安装pip以及依赖的python libs
  ```bash
  $ yum install -y python-setuptools
  $ easy_install pip
  $ pip install psi paramiko
  ```

3. 编译 Greenplum Database 源代码并安装

  3.1 编译GPDB源代码
  假定安装到 $HOME/gpdb.master 目录下
  ```bash
  $ ./configure --with-openssl --with-python --enable-debug --enable-depend --prefix=$HOME/gpdb.master
  $ make
  $ make install
  ```
  3.2 编译GPDB扩展组件代码（以gpfdist为例）
 
  缺省一些组件的代码不是自动编译的，下面以gpfdist为例解释一下怎么编译GPDB的组件
  ```bash
  $ cd $HOME/gpdb.master/gpAux/extensions/gpfdist
  $ sudo yum install apr-devel libyaml-devel libevent-devel
  $ ./configure --enable-transformations --prefix=$HOME/gpdb.master
  $ make
  $ make install

  ```


4. 初始化 Greenplum Database 集群

  安装了二进制文件后，需要初始化数据库集群。下面在一台笔记本上安装一个GPDB的集群。集群包括一个master，两个segment。
  ```bash
  $ source $HOME/gpdb.master/greenplum_path.sh
  $ gpssh-exkeys -h `hostname`
  ```

  4.1 生成三个配置文件

  ```bash
  $ cat env.sh
  source $HOME/gpdb.master/greenplum_path.sh
  export PGPORT=5432
  export MASTER_DATA_DIRECTORY=$HOME/data/master/gpseg-1

  $ cat hostfile
  # ->  <your_hostname>

  $ cat gpinitsystem_config
  ARRAY_NAME="Open Source GPDB"

  SEG_PREFIX=gpseg
  PORT_BASE=40000

  # 根据需要，修改下面的路径和主机名
  declare -a DATA_DIRECTORY=(/path/to/your/data /path/to/your/data)
  MASTER_HOSTNAME=your_hostname
  MASTER_DIRECTORY=/path/to/your/data/master
  MASTER_PORT=5432

  TRUSTED_SHELL=ssh
  CHECK_POINT_SEGMENTS=8
  ENCODING=UNICODE
  MACHINE_LIST_FILE=./hostfile
  ```

  4.2 初始化 GPDB cluster

  ```bash
  $ source env.sh
  $ gpinitsystem -c gpinitsystem_config -a
  ```
  初始化成功后，运行一下命令验证系统状态：
  ```bash
  $ psql -l
  $ gpstate
  ```

5. 简单测试

  ```
  $ createdb test
  $ psql test
    test# CREATE TABLE t1 AS SELECT * FROM generate_series(1, 1000);
    test# SELECT gp_segment_id, count(1) FROM t1 GROUP BY gp_segment_id
    gp_segment_id  |  count
    ---------------+---------
            0      |  501
            1      |  499
  ```

6. 可能问题

  6.1 如果你的系统上已经安装了 PostgreSQL，有可能会有冲突，建议使用不同的端口和不同的

  6.2 GPDB github 主页上有怎么样初始化 demo cluster 的步骤，不过这个步骤假定安装 3 个primary，3 个mirror，一般笔记本上吃不消。 如果机器够强大，使用 demo cluster 更简单些。

  如果有什么问题，欢迎使用 GPDB 的邮件列表报告bug： greenplum.org