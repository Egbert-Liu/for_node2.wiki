[相关链接](https://www.jianshu.com/p/0bff7c020af2)

```java
 .option(ChannelOption.MAX_MESSAGES_PER_WRITE,111111)//每次写入的最大消息数
                .option(ChannelOption.MESSAGE_SIZE_ESTIMATOR, DefaultMessageSizeEstimator.DEFAULT)//消息大小估计器
                .option(ChannelOption.WRITE_BUFFER_WATER_MARK, WriteBufferWaterMark.DEFAULT) //写缓冲区 水位标记
                .option(ChannelOption.SO_BACKLOG,111111)   //积压
                .option(ChannelOption.WRITE_BUFFER_HIGH_WATER_MARK,111111)   //写缓冲区高水位标记
                .option(ChannelOption.MAX_MESSAGES_PER_READ,111111)   //每次读的最大消息数
                .option(ChannelOption.WRITE_SPIN_COUNT,111111)   //写旋转计数
                .option(ChannelOption.WRITE_BUFFER_LOW_WATER_MARK,111111)   //写缓冲区高水位标记
                .option(ChannelOption.SO_SNDBUF,111111)
```