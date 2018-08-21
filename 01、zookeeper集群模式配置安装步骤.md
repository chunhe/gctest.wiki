到http://zookeeper.apache.org/ 下载zookeeper程序包 下载对应的版本 注意zookeeper(下面简称zk)的版本兼容不是特别友好 自行选择项目合适的版本

这里以3.4.6版本示例

依赖JAVA的环境:

第一次安装时:

1、解压软件包:
2、conf目录下重命名 zoo_sample.cfg

``

**__`
tickTime=2000 
dataDir= /bankapp/appsystems/bloan-zookeeper/zookeeper-3.4.10/data 
dataLogDir=/var/lib/log
clientPort=2181 
initLimit=5 
syncLimit=2 
autopurge.snapRetainCount=40 autopurge.purgeInterval=48 server.1=serverIP:2888:3888 server.2=serverIP:2888:3888 server.3=serverIP:2888:3888`__**
<ol>
<li>Bird</li>
<li>McHale</li>
<li>Parish</li>
</ol>

