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

关于 `nohup` 相关讲解 链接
[nohup讲解](https://www.cnblogs.com/heroinss/p/11592860.html)

关于`netty` 简单讲解 链接 [netty简单](https://blog.csdn.net/weixin_39740283/article/details/111281330)

解压缩相关命令  
```shell
tar -zcvf xx.tar.gz  xxx.xx xxx     #将文件xxx.xx  以及文件夹xxx 压缩到 xx.tar.gz 中

tar -zxvf xx.tar.gz -C ../xxx    #将压缩包 xx.tar.gz  解压到 ../xxx 文件夹中


```


