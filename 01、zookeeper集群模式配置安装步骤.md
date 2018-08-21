## 下载Zookeeper程序包
到http://zookeeper.apache.org/ 下载zookeeper程序包，下载对应的版本。  
  
**注意：zookeeper的版本兼容不是特别友好 自行选择项目合适的版本**

这里以3.4.6版本示例,依赖JAVA的环境.  

## 安装Zookeeper

#### 1、解压软件包:
#### 2、conf目录下重命名 zoo_sample.cfg

<pre><code>tickTime=2000
dataDir= /bankapp/appsystems/bloan-zookeeper/zookeeper-3.4.10/data
dataLogDir=/var/lib/log
clientPort=2181
initLimit=5
syncLimit=2
 
autopurge.snapRetainCount=40
autopurge.purgeInterval=48
 
server.1=serverIP:2888:3888
server.2=serverIP:2888:3888
server.3=serverIP:2888:3888
</code></pre>

#### 3、修改zkEnv.sh文件

路径：/bankapp/appsystems/bloan-zookeeper/bin/zkEnv.sh  
修改ZOO_LOG_DIR目录为对应的日志目录   
修改ZOO_LOG4J_PROP输出到日志文件而不是CONSOLE  
<pre><code>
if [ "x${ZOO_LOG_DIR}" = "x" ]
then
    ZOO_LOG_DIR="."
fi
if [ "x${ZOO_LOG4J_PROP}" = "x" ]
then
    ZOO_LOG4J_PROP="INFO,CONSOLE"
fi
----------------修改为 -------------------------
if [ "x${ZOO_LOG_DIR}" = "x" ]
then
    ZOO_LOG_DIR="/bankapp/applogs/rtlog/bloan-zookeeper"
fi
if [ "x${ZOO_LOG4J_PROP}" = "x" ]
then
    ZOO_LOG4J_PROP="INFO,ROLLINGFILE"
fi
</code></pre>

#### 4、创建myid文件
创建集群myid文件在对应的dataDir目录下  
创建一个文件myid 将对应的id号写到文件里面 如 echo “1” > myid 那这个服务就是server.1 如果是第二台 那就 echo “2” > myid 以此类推  

#### 5、启动Zookeeper  
执行bin 目录下的 ./zkServer.sh start