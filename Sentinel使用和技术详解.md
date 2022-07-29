# Sentinel使用和技术详解

## 1.Sentinel简介

随着微服务的流行，服务和服务之间的稳定性变得越来越重要。 Sentinel 以流量为切入点，从流量控制、熔断降级、系统负载保护等多个维度保护服务的稳定性。

Sentinel具有如下特性:

- 丰富的应用场景：承接了阿里巴巴近 10 年的双十一大促流量的核心场景，例如秒杀，可以实时熔断下游不可用应用；

- 完备的实时监控：同时提供实时的监控功能。可以在控制台中看到接入应用的单台机器秒级数据，甚至 500 台以下规模的集群的汇总运行情况；

- 广泛的开源生态：提供开箱即用的与其它开源框架/库的整合模块，例如与 Spring Cloud、Dubbo、gRPC 的整合；

- 完善的 SPI 扩展点：提供简单易用、完善的 SPI 扩展点。您可以通过实现扩展点，快速的定制逻辑。

  

## 2.安装Sentinel控制台

> Sentinel控制台是一个轻量级的控制台应用，它可用于实时查看单机资源监控及集群资源汇总，并提供了一系列的规则管理功能，如流控规则、降级规则、热点规则等。

- 我们先从官网下载Sentinel，这里下载的是`sentinel-dashboard-1.6.3.jar`文件，下载地址：https://github.com/alibaba/Sentinel/releases
- 下载完成后在命令行输入如下命令运行Sentinel控制台：



```bash
java -jar sentinel-dashboard-1.6.3.jar
```



- Sentinel控制台默认运行在8080端口上，登录账号密码均为`sentinel`，通过如下地址可以进行访问：http://localhost:8080/



nacos官网地址：

https://github.com/alibaba/nacos/releases



nacos启动报错（版本nacos-server-2.0.3（稳定版本））

![image](https://user-images.githubusercontent.com/76513734/181676657-9c95899a-7209-4d1b-9dfd-3a11dc4ab45a.png)

问题原因：
由于nacos在1.3.2之后默认使用的【集群方式启动】，如果我们本地是单击模式的话，需要手动改回单机模式，如果用的是高版本且是单机模式的话，需要修改启动命令，改为【单机模式】，编辑startup.cmd文件，cmd文件可以右键使用文本编辑器打开，也可以直接把该文件拖拽到notepad++中，建议使用后者
找到 set MODE=“cluster”

修改为：set MODE=“standalone”
![image](https://user-images.githubusercontent.com/76513734/181676666-2a7c5ee1-f1bb-4172-b904-4affe12ace57.png)



## 3.技术详解：

### （1）@SentinelResource注解属性详解

![image-20220725172815139](https://user-images.githubusercontent.com/76513734/181676718-39f0824a-d975-4daf-a281-4fad5311c68c.png)





![image](https://user-images.githubusercontent.com/76513734/181676743-0761a2e9-1559-4606-8b8e-4be0364ccef8.png)
- 阈值类型:
- QPS :每秒请求数量 
- 线程数:并发请求数量 
- 单击阈值:阈值类型对应的数量

### （2）首先先请求这个接口

http://localhost:6601/rateLimit/byResource



![image-20220725165717701](https://user-images.githubusercontent.com/76513734/181676773-abd30f51-bfaa-4ace-8ae0-7df24e33d72f.png)



这时候设置

![image](https://user-images.githubusercontent.com/76513734/181676794-74b234b1-44b6-487f-9949-5b4da48da53d.png)

快速访问该接口  http://localhost:6601/rateLimit/byResource

![image](https://user-images.githubusercontent.com/76513734/181676805-951d8044-90ed-4296-a508-4b4304928a84.png)

这时候打断点，发现代码进入到Sentinel自定义异常处理blockHandler = "handleException"



![image](https://user-images.githubusercontent.com/76513734/181676820-bee94ece-5bcc-44e1-ae61-1e3d0a605bc8.png)

### （3）根据URL限流

- 在Sentinel控制台配置流控规则，使用访问的URL：

 ![image](https://user-images.githubusercontent.com/76513734/181676848-9f2180a0-9435-4129-ac4f-c1c5cc48b45d.png)

  - 多次访问该接口，会返回默认的限流处理结果：http://localhost:6601/rateLimit/byUrl

  ![image](https://user-images.githubusercontent.com/76513734/181676866-2e4e84bb-48bd-4dd3-8d05-cdc6061aa993.png)

    ### （4）自定义通用的限流处理逻辑

    设置阀值

   ![image](https://user-images.githubusercontent.com/76513734/181676888-4d299bb6-699a-49c2-a3f4-6156e83284d2.png)

 ![image](https://user-images.githubusercontent.com/76513734/181676900-e7f8131e-39e2-408c-9547-fd0e0bc81448.png)
![image](https://user-images.githubusercontent.com/76513734/181676909-d81fc1eb-1378-4a68-8bb4-194a7a1d1e80.png)

    注意：方法必须是static

    

    快速请求接口：http://localhost:6601/rateLimit/customBlockHandler

    

   ![image](https://user-images.githubusercontent.com/76513734/181676917-7d8d2860-5393-4b0d-be72-65f66b1b3ba4.png)



## 4. 熔断功能

Sentinel 支持对服务间调用进行保护，对故障应用进行熔断操作

### （1）首先 先把注解  @SentinelResource(value = "fallback",fallback = "handleFallback") 注释掉

![image](https://user-images.githubusercontent.com/76513734/181676926-79b34cc0-ff3f-471e-bd85-3fe180c9c101.png)

请求接口  http://localhost:6601/breaker/fallback/4 会报空指针异常  （ps：原因 我没有4这个用户id）

这时候把注解加上，再次请求该接口。会进行服务熔断

![image](https://user-images.githubusercontent.com/76513734/181676939-36b040a3-bb14-4eb4-ac9a-0a8533c26cc8.png)

![image](https://user-images.githubusercontent.com/76513734/181676955-7c86ee26-cf6f-4341-a7ca-d4f2aba72d55.png)



ps:如果是把这个服务直接关了，也是会发生服务降级

![image](https://user-images.githubusercontent.com/76513734/181676972-3b816ed5-b7fe-42c4-8bef-9f1d079d1cd3.png)

（2）自定义异常不进行服务熔断

由于我们使用了exceptionsToIgnore参数忽略了NullPointerException，我们访问接口报空指针时不会发生服务降级：http://localhost:6601/breaker/fallbackException/2

![image](https://user-images.githubusercontent.com/76513734/181676985-71035612-3f0a-4325-863d-c785623c8dd1.png)

![image](https://user-images.githubusercontent.com/76513734/181676995-32a87bf9-af9c-455d-8728-1a3b775b19c1.png)



## 5.与Feign结合使用

Sentinel也适配了Feign组件，我们使用Feign来进行服务间调用时，也可以使用它来进行熔断。

- 首先我们需要在pom.xml中添加Feign相关依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

- 在application.yml中打开Sentinel对Feign的支持：

```yaml
feign:
  sentinel:
    enabled: true #打开sentinel对feign的支持
```

- 在应用启动类上添加@EnableFeignClients启动Feign的功能；

  

  

  - 创建一个UserService接口，用于定义对demo-springCloud-sentinel-client服务的调用：

  ![image](https://user-images.githubusercontent.com/76513734/181677026-82c1e828-247d-4745-895f-9edfbed51a88.png)

- 创建UserFallbackService类实现UserService接口，用于处理服务降级逻辑：

 ![image](https://user-images.githubusercontent.com/76513734/181677037-840f4a42-f58a-4824-95ac-a25fdeaabda1.png)

  （2）开始调试

  - 调用如下接口会发生服务降级，返回服务降级处理信息：http://localhost:6601/user/4

 ![image](https://user-images.githubusercontent.com/76513734/181677051-4e63efd4-7dd2-4e8d-8b3b-1179ce666cdd.png)

 ![image](https://user-images.githubusercontent.com/76513734/181677061-2c6e192b-2a57-4599-8f0c-e88bb1ff5cb8.png)

    （3）sentinel配置持久化到nacos

    - 先在pom.xml中添加相关依赖：

    

    ```xml
    <dependency>
        <groupId>com.alibaba.csp</groupId>
        <artifactId>sentinel-datasource-nacos</artifactId>
    </dependency>
    ```

    - 修改application.yml配置文件，添加Nacos数据源配置：

    ```yaml
    spring:
      cloud:
        sentinel:
          datasource:
            ds1:
              nacos:
                server-addr: localhost:8848
                dataId: ${spring.application.name}-sentinel
                groupId: DEFAULT_GROUP
                data-type: json
                rule-type: flow
    ```

    

    - 在Nacos中添加配置：



  - 添加配置信息如下：

  

  ```json
  [
      {
          "resource": "/rateLimit/byUrl",
          "limitApp": "default",
          "grade": 1,
          "count": 1,
          "strategy": 0,
          "controlBehavior": 0,
          "clusterMode": false
      }
  ]
  ```

  

  - 相关参数解释：
    - resource：资源名称；
    - limitApp：来源应用；
    - grade：阈值类型，0表示线程数，1表示QPS；
    - count：单机阈值；
    - strategy：流控模式，0表示直接，1表示关联，2表示链路；
    - controlBehavior：流控效果，0表示快速失败，1表示Warm Up，2表示排队等待；
    - clusterMode：是否集群。
  - 发现Sentinel控制台已经有了如下限流规则：



  - 快速访问测试接口，可以发现返回了限流处理信息：



- resource：资源名称；

- limitApp：来源应用；

- grade：阈值类型，0表示线程数，1表示QPS；

- count：单机阈值；

- strategy：流控模式，0表示直接，1表示关联，2表示链路；

- controlBehavior：流控效果，0表示快速失败，1表示Warm Up，2表示排队等待；

- clusterMode：是否集群。



## 6.总结

1.sentinel是需要要服务熔断或者服务降级的时候后台才会出现这个服务



否则的话正常启动是这样的



## 7.问题报错

 Failed to fetch metric from <http://192.168.56.1:8721/metric?startTime=1658732108000&endTime=1658732114000&refetch=false> (ConnectionException: 连
接超时)


原因是 我sentinel部署在云上，可是我本地跑的服务确实本地。环境相同即可。