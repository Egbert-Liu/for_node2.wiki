```java
Configuration:
  monitorinterval: 60
  properties:
    property:
      - name: system-log
        value: system          # 系统日志
      - name: app-log
        value: titans       # 业务日志
      - name: error-log
        value: error           # 错误日志
      - name: metric
        value: metric          # 统计日志

  Appenders:
    Console:  #输出到控制台
      name: CONSOLE #Appender命名
      target: SYSTEM_OUT
      PatternLayout:
        pattern: "%d{yyyy-MM-dd HH:mm:ss,SSS}:%4p %t (%c{1.1.1.1.1.1.*}:%L) - %m%n"
    RollingFile: # 输出到文件，超过256MB归档
      - name: LOG_FILE
        fileName: ./logs/${app-log}.log
        filePattern: "./logs/${app-log}-%d{yyyy-MM-dd}-%i.log"
        PatternLayout:
          pattern: "%d{yyyy-MM-dd HH:mm:ss,SSS}:%4p %t (%F:%L) - %m%n"
        Policies:
          SizeBasedTriggeringPolicy:
            size: "500MB"
          TimeBasedTriggeringPolicy:
            interval: 1 # rolling per day
            modulate: true #
        DefaultRolloverStrategy:
          max: 50
          Delete:
            basePath: ./logs
            IfLastModified:
              age: 5d
            IfFileName:
              glob: ${app-log}-*.log
      - name: SYS_FILE
        fileName: ./logs/${system-log}.log
        filePattern: "./logs/${system-log}-%d{yyyy-MM-dd}-%i.log"
        PatternLayout:
          pattern: "%d{yyyy-MM-dd HH:mm:ss,SSS}:%4p %t (%F:%L) - %m%n"
        Policies:
          SizeBasedTriggeringPolicy:
            size: "500MB"
          TimeBasedTriggeringPolicy:
            interval: 1 # rolling per day
            modulate: true #
        DefaultRolloverStrategy:
          max: 50
          Delete:
            basePath: ./logs
            IfLastModified:
              age: 5d
            IfFileName:
              glob: ${system-log}-*.log
      - name: ERROR_FILE
        fileName: ./logs/${error-log}.log
        filePattern: "./logs/${error-log}-%d{yyyy-MM-dd}-%i.log"
        Filters:
          ThresholdFilter:
            level: error
            onMatch: ACCEPT
            onMismatch: DENY
        PatternLayout:
          pattern: "%d{yyyy-MM-dd HH:mm:ss,SSS}:%4p %t (%F:%L) - %m%n"
        Policies:
          SizeBasedTriggeringPolicy:
            size: "200MB"
          TimeBasedTriggeringPolicy:
            interval: 1 # rolling per day
            modulate: true #
        DefaultRolloverStrategy:
          max: 50
          Delete:
            basePath: ./logs
            IfLastModified:
              age: 5d
            IfFileName:
              glob: ${error-log}-*.log
      - name: METRIC
        fileName: ./metric/${metric}.log
        filePattern: "./metric/${metric}-%d{yyyy-MM-dd}-%i.log"
        PatternLayout:
          pattern: "%m%n"
        Policies:
          SizeBasedTriggeringPolicy:
            size: "500MB"
          TimeBasedTriggeringPolicy:
            interval: 1 # rolling per day
            modulate: true #
        DefaultRolloverStrategy:
          max: 50
          Delete:
            basePath: ./metric
            IfLastModified:
              age: 5d
            IfFileName:
              glob: ${metric}-*.log

  Loggers:
    Root:
      level: info
      AppenderRef:
        - ref: SYS_FILE
        - ref: ERROR_FILE
    Logger: #单独设置某些包的输出级别
      - name: com.egbert #复数加上-
        additivity: false #去除重复的log
        level: info
        AppenderRef:
          - ref: LOG_FILE
          - ref: CONSOLE
          - ref: SYS_FILE
          - ref: ERROR_FILE
      - name: com.htsc.ueba.collector.metric #统计输出
        additivity: false #去除重复的log
        level: info
        AppenderRef:
          - ref: METRIC
      - name: org.springframework #复数加上-
        additivity: false #去除重复的log
        level: info
        AppenderRef:
          - ref: CONSOLE
          - ref: SYS_FILE
          - ref: ERROR_FILE
```