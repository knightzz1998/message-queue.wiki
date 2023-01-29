## Widows下安装RocketMQ



### 参考文章



https://developer.aliyun.com/article/656078

### 安装包下载



下载地址 : 

RocketMQ : https://www.apache.org/dyn/closer.cgi?path=rocketmq/5.0.0/rocketmq-all-5.0.0-bin-release.zip

RocketMQ控制台 : https://github.com/apache/rocketmq-externals/archive/refs/tags/rocketmq-console-1.0.0.zip



### 安装RocketMQ



压缩包下载完成以后, 解压下, 然后改个短一点的名字 

<img src="https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129194052713.png" alt="image-20230129194052713" style="zoom: 80%;" />

然后配置环境变量 

- 添加 `ROCKETMQ_HOME=E:\DevAppSpace\RocketMQ\RocketMQ5`

- 在 path 里面添加 `%ROCKETMQ_HOME%\bin`





### 启动RocketMQ



因为已经配置完环境变量, 所以可以直接在命令台执行, 否则需要在 bin 目录下执行

启动 **nameserver** : `start mqnamesrv.cmd` , 执行完命令会自动打开一个窗口

<img src="https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129194954266.png" alt="image-20230129194954266" style="zoom:67%;" />



启动 **broker** : `start mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true`



<img src="https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129195348847.png" alt="image-20230129195348847" style="zoom: 67%;" />





### 安装Web控制台



解压之下载的 `rocketmq-console-1.0.0.zip` 安装包以后 

<img src="https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129195548062.png" alt="image-20230129195548062" style="zoom:67%;" />

然后修改 `application.properties` 配置文件 : 

```java
server.contextPath=
server.port=7000
#spring.application.index=true
spring.application.name=rocketmq-console
spring.http.encoding.charset=UTF-8
spring.http.encoding.enabled=true
spring.http.encoding.force=true
logging.config=classpath:logback.xml
#if this value is empty,use env value rocketmq.config.namesrvAddr  NAMESRV_ADDR | now, you can set it in ops page.default localhost:9876
rocketmq.config.namesrvAddr=127.0.0.1:9876
#if you use rocketmq version < 3.5.8, rocketmq.config.isVIPChannel should be false.default true
rocketmq.config.isVIPChannel=
#rocketmq-console's data path:dashboard/monitor
# xxxx
rocketmq.config.dataPath=../data
#set it false if you don't want use dashboard.default true
rocketmq.config.enableDashBoardCollect=true
```

主要是, 以及修改web控制台的端口

- web控制台的端口 `server.port=7000`
- nameserver的地址 `rocketmq.config.namesrvAddr=127.0.0.1:9876`
- data的地址 : `rocketmq.config.dataPath=../data`



配置完成以后, 需要在 pom 文件里面添加下面的依赖 : 

```xml
		<dependency>
            <groupId>javax.xml.bind</groupId>
            <artifactId>jaxb-api</artifactId>
            <version>2.3.0</version>
        </dependency>
        <dependency>
            <groupId>com.sun.xml.bind</groupId>
            <artifactId>jaxb-impl</artifactId>
            <version>2.3.0</version>
        </dependency>
        <dependency>
            <groupId>com.sun.xml.bind</groupId>
            <artifactId>jaxb-core</artifactId>
            <version>2.3.0</version>
        </dependency>
        <dependency>
            <groupId>javax.activation</groupId>
            <artifactId>activation</artifactId>
            <version>1.1.1</version>
        </dependency>
```



添加完成以后, 在 根目录执行 `mvn clean install -DskipTests` 打包命令 

![image-20230129200339502](https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129200339502.png)



然后执行生成的 jar 包即可 

![image-20230129200751390](https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129200751390.png)



打开控制台 : http://localhost:7000/#/



![image-20230129200819545](https://haloos.oss-cn-beijing.aliyuncs.com/typero/image-20230129200819545.png)