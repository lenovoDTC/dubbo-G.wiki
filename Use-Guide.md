User Guide
* How to Use Mock?
* How to Use CircuitBreaker （熔断）?
* How to Use Degrade（降级）?
* How to Use Kryo?
* How to Use Fst?
* How to Use Two Protocol （TCP/HTTP）?
* How to Use Annotation for HTTP?
* How to Use Netty4?
1. How to Use Mock? 
``````API Interface 
 package com.foo;
 public interface DemoService {
 public String sayHello(String message);
}
2. Consumer
 <dubbo:reference id="demoService" interface="com.foo.DemoService" mock="return null" /> // 不建议使用
Or
// 建议使用
package com.foo;
 public class DemoServiceMock implements DemoService {
 public String sayHello (String message) {
 return "Hello Mock";
 }
 }
配置文件
<dubbo:reference id="demoService" interface="com.foo.DemoService" mock="com.foo.DemoServiceMock" />
``````

2. How to Use CircuitBreaker?
``````
Consumer
<dubbo:reference id="demoService" interface="com.foo.DemoService" mock="return null" errorrate="35"  retries="0" />
参数介绍
errorrate：失败率。当失败率达到设置的阈值（35），开启熔断机制。（如果需要熔断机制开启，需要配置该参数）。该参数与Mock参数结合使用
``````
3. How to Use Degrade?
``````
1. Consumer
<dubbo:reference id="demoService" interface="com.foo.DemoService" mock="return null" supervene="1000"  retries="0" />
2. 参数介绍
a. supervene: 并发数。该参数与Mock结合使用。当consumer 每秒访问的请求数超过该值，返回Mock。
备注：开启Mock，默认开启自动降级。会根据服务端的动态TPS，设置降级策略
``````
4. How to Use Kryo?
``````
1. Provider
<dubbo:service id="demoService" interface="com.foo.DemoService" serialization="kryo" />
or
<dubbo:protocol port="20880" serialization="kryo" />
or
dubbo.properties
dubbo.protocol.serialization=kryo

```````
5. How to Use Fst?
``````
1. Provider
<dubbo:service id="demoService" interface="com.foo.DemoService" serialization="Fst" />
or
<dubbo:protocol port="20880" serialization="fst" />
or
dubbo.properties
dubbo.protocol.serialization=fst
``````
6. How to Use Two Protocol （TCP/HTTP）?
``````
1、provider配置需要暴露接口信息，配置httpport参数如下：
<bean id="demoService" class="com.alibaba.dubbo.demo.provider.DemoServiceImpl" />
<dubbo:service interface="com.alibaba.dubbo.demo.DemoService" ref="demoService" httpport="true" />
<dubbo:annotation package="com.alibaba.dubbo.demo" /> // 配置HTTP 注解
```````
7. How to Use Annotation for HTTP?
``````
注解方式
@Request(name="sayHello", value="/demo/sayHello", method = {Request.Method.POST, Request.Method.GET})
@Response(headers = {""})
public byte[] sayHello2(@Parameter(value = "name", required = false) List<String> name) {
    return new byte[]{1,2,3,4};
}
```````
8. How to Use Netty4?
``````
1、provider和consumer 配置文件方式
         使用Netty4应在consumer，provider xml中配置:
         <dubbo:protocol transporter="netty4" server="netty4" client="netty4"/>
2、dubbo properties
         dubbo.protocol.transporter=netty4
         dubbo.protocol.server=netty4
         dubbo.protocol.client=netty4
``````