#Linux 相关脚本 与 JVM 脚本
```shell
nohup java  
-XX:+HeapDumpOnOutOfMemoryError 
-XX:HeapDumpPath=/home/appadmin/titans/worker
-Xloggc:/home/appadmin/titans/worker/gc.log 
-XX:+PrintGCDetails 
-XX:+PrintGCDateStamps 
-XX:+PreserveFramePointer
-Xms2G -Xmx4G -jar collector_00*.jar >>console.log 2>&1 &
```
