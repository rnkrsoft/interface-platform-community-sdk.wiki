# 快速入门 - 搭建手册

接口平台搭建一共分为应用网关，客户端，远程配置中心三个组成部分，其中远程配置中心可选。

# 应用网关

应用网关是用于承担应用对外暴露服务能力的一种系统。参照百度百科的定义:

```
应用网关是将一个网络与另一个网络进行相互连通，提供特定应用的网络间设备，应用网关必须能实现相应的应用协议。应用网关可以看做是运行于要求特定业务的客户机与提供所需业务的服务器之间的中间过程。应用网关在这类过程中，从用户侧来看它起着服务器的作用，从服务器侧来看它是一个客户机。
```

根据这个定义应用网关要提供通信协议能力、数据转换能力、安全防护能力以及其他能力。这正是接口平台所擅长的。下面我们开始搭建演示环境。

1. 创建基于Maven的项目
2. 引用接口平台JAR
3. 配置接口定义
4. 启动服务

## 创建基于Maven的项目
## 打包格式

打包项目可进行两种格式的打包，一种是传统的基于war包格式，运行在Tomcat，JBoss这样的Servlet容器中。另一种是最近流行的FAT Jar格式，自带运行容器，仅仅一个JAR包。

## 基于WAR格式的演示项目

假设我们在D盘下的workspaces文件夹下新建一个名为“gateway-HelloWorld”的应用网关项目
### 1.创建D:\workspaces\war，具体参见gateway-helloworld项目。

项目结构为

```
D:
	\workspaces
		\war
			\gateway-helloworld-facade   	定义需要暴露接口的门面层信息
			\gateway-helloworld-service		对门面层定义的接口进行Service实现
			\gateway-helloworld-war			将服务打包为基于Tomcat的war应用
```

需要注意springmvc.xml文件中只需要配置api的控制器

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:c="http://www.springframework.org/schema/c"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/mvc
       http://www.springframework.org/schema/mvc/spring-mvc.xsd


		http://www.springframework.org/schema/beans
		http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/context
		http://www.springframework.org/schema/context/spring-context.xsd">

    <!-- 自动扫描且只扫描@Controller -->
    <context:component-scan base-package="com.**.api.web.controller;" use-default-filters="false">
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller" />
        <context:include-filter type="annotation" expression="org.springframework.web.bind.annotation.ControllerAdvice" />
    </context:component-scan>
    

    <!-- 当返回值为字符串时, 为了避免乱码问题, 将默认字符集设置为UTF-8(默认是ISO-8859-1) -->
    <mvc:annotation-driven>
        <mvc:message-converters register-defaults="true">
            <bean class="org.springframework.http.converter.StringHttpMessageConverter" c:defaultCharset="UTF-8" />
        </mvc:message-converters>
    </mvc:annotation-driven>

    <!-- 定义JSP文件的位置 -->
    <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver"
          p:viewClass="org.springframework.web.servlet.view.JstlView"
          p:prefix="/WEB-INF/views/"
          p:suffix=".jsp" />

    <!-- 容器默认的DefaultServletHandler处理 所有静态内容与无RequestMapping处理的URL -->
    <mvc:default-servlet-handler />
</beans>
```



### 2.运行gateway-helloworld-war的Maven插件的命令tomcat7:run，启动成功将看见出现如下日志提示：

```
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.beans.factory.support.DefaultListableBeanFactory - Returning cached instance of singleton bean 'org.springframework.web.servlet.view.InternalResourceViewResolver#0'
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.beans.factory.support.DefaultListableBeanFactory - Creating instance of bean 'org.springframework.web.servlet.support.SessionFlashMapManager'
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.beans.factory.support.DefaultListableBeanFactory - Finished creating instance of bean 'org.springframework.web.servlet.support.SessionFlashMapManager'
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.web.servlet.DispatcherServlet - Unable to locate FlashMapManager with name 'flashMapManager': using default [org.springframework.web.servlet.support.SessionFlashMapManager@51a1667d]
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.jndi.JndiTemplate - Looking up JNDI object with name [java:comp/env/spring.liveBeansView.mbeanDomain]
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.jndi.JndiLocatorDelegate - Converted JNDI name [java:comp/env/spring.liveBeansView.mbeanDomain] not found - trying original name [spring.liveBeansView.mbeanDomain]. javax.naming.NameNotFoundException: Name [spring.liveBeansView.mbeanDomain] is not bound in this Context. Unable to find [spring.liveBeansView.mbeanDomain].
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.jndi.JndiTemplate - Looking up JNDI object with name [spring.liveBeansView.mbeanDomain]
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.jndi.JndiPropertySource - JNDI lookup for name [spring.liveBeansView.mbeanDomain] threw NamingException with message: Name [spring.liveBeansView.mbeanDomain] is not bound in this Context. Unable to find [spring.liveBeansView.mbeanDomain].. Returning null.
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.core.env.PropertySourcesPropertyResolver - Could not find key 'spring.liveBeansView.mbeanDomain' in any property source
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.web.servlet.DispatcherServlet - Published WebApplicationContext of servlet 'springMVC' as ServletContext attribute with name [org.springframework.web.servlet.FrameworkServlet.CONTEXT.springMVC]
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] INFO  org.springframework.web.servlet.DispatcherServlet - FrameworkServlet 'springMVC': initialization completed in 1214 ms
2019-09-30 16:58:08 sessionId[] [localhost-startStop-1] DEBUG org.springframework.web.servlet.DispatcherServlet - Servlet 'springMVC' configured successfully
九月 30, 2019 4:58:08 下午 org.apache.coyote.AbstractProtocol start
信息: Starting ProtocolHandler ["http-bio-8090"]
```

当出现'九月 30, 2019 4:58:08 下午 org.apache.coyote.AbstractProtocol start
信息: Starting ProtocolHandler ["http-bio-8090"]'则表示应用启动成功。

### 3. 测试接口

#### 1. 首先我们使用浏览器
http://localhost:8090/api地址，这个地址是接口平台暴露服务的地址。访问后将返回如下信息：

      ```
      malicious attack, firewall rejected!
      ```
    
      这个提示信息的出现说明应用网关启动成功，这个提示出现的原因是因为接口平台所有暴露的服务均为post方式访问，不支持get方式，所以框架认为这可能是一个恶意访问。

#### 2. 使用测试工具Postman
[https://www.getpostman.com/](https://www.getpostman.com/) Postman这是一个测试HTTP的客户端工具。打开以后出现如下界面进行配置：![](images\1569835565.png)


单击后，服务器将返回如下的数据

   ```json
   {
       "data": "{\"channels\":[{\"channel\":\"test-channel\",\"interfaces\":[{\"channel\":\"test-channel\",\"txNo\":\"001\",\"version\":\"1.0.0\",\"verifyAlgorithm\":\"SHA512\",\"signAlgorithm\":\"SHA512\",\"decryptAlgorithm\":\"AES\",\"encryptAlgorithm\":\"AES\",\"firstVerifySecondDecrypt\":true,\"firstSignSecondEncrypt\":true,\"useTokenAsPassword\":false}]},{\"channel\":\"public\",\"interfaces\":[{\"channel\":\"public\",\"txNo\":\"000\",\"version\":\"1\",\"verifyAlgorithm\":\"\",\"signAlgorithm\":\"\",\"decryptAlgorithm\":\"\",\"encryptAlgorithm\":\"\",\"firstVerifySecondDecrypt\":false,\"firstSignSecondEncrypt\":false,\"useTokenAsPassword\":false}]}],\"rspCode\":\"0000\",\"rspDesc\":\"成功\"}",
       "updateMetadataTimestamp": 0,
       "updateConfigureTimestamp": 0,
       "code": "000",
       "desc": "成功"
   }
   ```

   这个接口是不需要定义就有的接口，是框架底层用于客户端自定交换加解密方式的元信息发布接口。可以从以上了解到接口平台的通信层协议是如下格式
  接口通信层请求格式

```json
{
	"channel": "public",//通道号
	"txNo": "000", //交易码
	"version": "1",//版本号
	"sessionId": "", //会话号
	"uid": null,   //用户号
	"uic": null,   //用户设备识别码
	"deviceManufacturer":"xiaomi", //设备厂商
	"deviceModel":"S2", //设备型号
	"deviceType":"Android", //设备类型
	"osVersion":"6.1.2", //设备版本
	"appVersion":"1.0.0", //如果移动端可传APP版本号
	"timestamp": "20180724155700743", //发送请求的时间戳 yyyyMMddhhmmssSSS
	"token": "", //TOKEN令牌
	"sign": "", //data对应的签字信息
	"lng": 0.0, //经度
	"lat": 0.0 //纬度
	"data": "{}", //业务对象序列化的JSON字符串  例如:LoginRequest
}
```

接口通信层应答格式

```json
{
	"data": "{}", //业务对象序列化的JSON字符串  例如:LoginResponse
	"sign":  "",   //data对应的签字信息
	"updateMetadataTimestamp": 0, //更新接口元信息的毫秒数
	"updateConfigureTimestamp": 0, //更新网关配置的毫秒数
	"code": "000", //通信层应答代码
	"desc": "通信成功" //通信层应答描述
}
```

   

由于通信格式使用基于HTTP+JSON，所以可以像以往开发接口那样自己编写解析。但是我们提供了接口平台配套的客户端项目interface-platform-client4j-sdk和interface-platform-client4ios-sdk。使得我们无需进行任何通信底层的开发工作。详细移步[客户端使用](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Client4j.md)，可以详细学习客户端的使用。

#### 3.使用客户端单元测试进行验证

客户端项目interface-platform-client4j-sdk支持安卓平台同时也支持PC平台的调用。我们在gateway-helloworld-facade模块下的test/java下新建包com.xxx.gateway.hello。然后创建HelloWorldFacadeTest测试类

```java
package com.xxx.gateway.helloworld.facade;

import com.rnkrsoft.platform.client.ServiceFactory;
import com.rnkrsoft.platform.compiler.DeviceType;
import com.rnkrsoft.platform.compiler.InterfacePlatformCompilerCli;
import com.xxx.gateway.helloworld.domains.HelloWorldRequest;
import com.xxx.gateway.helloworld.domains.HelloWorldResponse;
import org.junit.Test;


/**
 * Created by woate on 2019/9/30.
 */
public class HelloWorldFacadeTest {

    /**
     * 调用应用网关接口
     * @throws Exception
     */
    @Test
    public void testHelloWorld() throws Exception {
        ServiceFactory serviceFactory = ServiceFactory.getInstance();
        serviceFactory.settingFallback("public", false, "localhost", 8090, "api");
        serviceFactory.settingFallback("test-channel", false, "localhost", 8090, "api");
        serviceFactory.setPassword("1234567890");
        serviceFactory.setKeyVector("1234567890654321");
        serviceFactory.addServiceClasses(HelloWorldFacade.class);
        serviceFactory.init();
        HelloWorldFacade helloWorldFacade = serviceFactory.get(HelloWorldFacade.class);
        HelloWorldRequest request = new HelloWorldRequest();
        HelloWorldResponse response = helloWorldFacade.helloWorld(request);
        System.out.println(response);
    }
}
```

运行此方法后将会收到如下日志信息

```
1		2019-09-30 19:14:55,005 sessionId[17584ab6-80d5-4348-990a-de0bee7b54ed] [main] INFO set fallback setting, public --> http://localhost:8090/api
2		2019-09-30 19:14:55,358 sessionId[17584ab6-80d5-4348-990a-de0bee7b54ed] [main] INFO set fallback setting, test-channel --> http://localhost:8090/api
3		2019-09-30 19:14:55,367 sessionId[17584ab6-80d5-4348-990a-de0bee7b54ed] [main] DEBUG add service class interface com.xxx.gateway.helloworld.facade.HelloWorldFacade
4		2019-09-30 19:14:55,395 sessionId[17584ab6-80d5-4348-990a-de0bee7b54ed] [main] DEBUG register interface com.xxx.gateway.helloworld.facade.HelloWorldFacade.public abstract com.xxx.gateway.helloworld.domains.HelloWorldResponse com.xxx.gateway.helloworld.facade.HelloWorldFacade.helloWorld(com.xxx.gateway.helloworld.domains.HelloWorldRequest)-->test-channel:001:1.0.0
5		2019-09-30 19:14:55,543 sessionId[59ce74b5-70b4-44b8-a019-a140b5982de4] [Java AsyncTask #1] INFO remote configure 'http://localhost:80/config' request json '{"channels":["test-channel","public"],"deviceType":"Windows 10","lng":"0.0","lat":"0.0"}'!
6		FetchConfigureResponse(channels=[], keyVector=null, httpConnectTimeoutSecond=0, httpReadTimeoutSecond=0, asyncExecuteThreadPoolSize=0, debug=false, autoLocate=false, verboseLog=false, env=0, envDesc=null, mockLng=null, mockLat=null, code=035, desc=配置网关未发现)
7		2019-09-30 19:14:57,760 sessionId[17584ab6-80d5-4348-990a-de0bee7b54ed] [main] WARN 远程配置初始化失败, 启用本地配置
8		2019-09-30 19:14:57,764 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [main] DEBUG execute invoke method
9		2019-09-30 19:14:57,766 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [main] DEBUG asynchronous execute remote service request 'FetchPublishRequest(channels=[test-channel, public])'
10		2019-09-30 19:14:57,773 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG asynchronous call channel:'public' txNo:'000' version:1 
11		2019-09-30 19:14:57,777 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG asynchronous call ApiRequest:ApiRequest(channel=public, txNo=000, version=1, sessionId=1b708199-6219-47aa-957c-673a11d136a0, uid=null, uic=null, deviceManufacturer=null, deviceModel=null, macAddress=null, deviceType=null, osVersion=null, appVersion=null, data={"channels":["test-channel","public"]}, timestamp=20190930171457775, token=null, sign=null, lng=null, lat=null) 
12		2019-09-30 19:14:57,781 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG get Interface Connector class com.rnkrsoft.platform.client.connector.http.HttpInterfaceConnector
13		2019-09-30 19:14:57,786 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG call 'http://localhost:8090/api', request '{"channel":"public","txNo":"000","version":"1","sessionId":"1b708199-6219-47aa-957c-673a11d136a0","deviceManufacturer":"PC","deviceModel":"amd64","deviceType":"Windows 10","osVersion":"10.0","data":"{\"channels\":[\"test-channel\",\"public\"]}","timestamp":"20190930171457775","lng":0.0,"lat":0.0}' 
14		2019-09-30 19:15:00,308 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG call 'http://localhost:8090/api', success, response '{"data":"{\"channels\":[{\"channel\":\"test-channel\",\"interfaces\":[{\"channel\":\"test-channel\",\"txNo\":\"001\",\"version\":\"1.0.0\",\"verifyAlgorithm\":\"SHA512\",\"signAlgorithm\":\"SHA512\",\"decryptAlgorithm\":\"AES\",\"encryptAlgorithm\":\"AES\",\"firstVerifySecondDecrypt\":true,\"firstSignSecondEncrypt\":true,\"useTokenAsPassword\":false}]},{\"channel\":\"public\",\"interfaces\":[{\"channel\":\"public\",\"txNo\":\"000\",\"version\":\"1\",\"verifyAlgorithm\":\"\",\"signAlgorithm\":\"\",\"decryptAlgorithm\":\"\",\"encryptAlgorithm\":\"\",\"firstVerifySecondDecrypt\":false,\"firstSignSecondEncrypt\":false,\"useTokenAsPassword\":false}]}],\"rspCode\":\"0000\",\"rspDesc\":\"成功\"}","updateMetadataTimestamp":0,"updateConfigureTimestamp":0,"code":"000","desc":"成功"}' 
15		2019-09-30 19:15:00,356 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG asynchronous call ApiResponse:ApiResponse(data={"channels":[{"channel":"test-channel","interfaces":[{"channel":"test-channel","txNo":"001","version":"1.0.0","verifyAlgorithm":"SHA512","signAlgorithm":"SHA512","decryptAlgorithm":"AES","encryptAlgorithm":"AES","firstVerifySecondDecrypt":true,"firstSignSecondEncrypt":true,"useTokenAsPassword":false}]},{"channel":"public","interfaces":[{"channel":"public","txNo":"000","version":"1","verifyAlgorithm":"","signAlgorithm":"","decryptAlgorithm":"","encryptAlgorithm":"","firstVerifySecondDecrypt":false,"firstSignSecondEncrypt":false,"useTokenAsPassword":false}]}],"rspCode":"0000","rspDesc":"成功"}, sign=null, updateMetadataTimestamp=0, updateConfigureTimestamp=0, code=000, desc=成功) 
16		2019-09-30 19:15:00,428 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG asynchronous execute remote service response 'ApiResponse(data={"channels":[{"channel":"test-channel","interfaces":[{"channel":"test-channel","txNo":"001","version":"1.0.0","verifyAlgorithm":"SHA512","signAlgorithm":"SHA512","decryptAlgorithm":"AES","encryptAlgorithm":"AES","firstVerifySecondDecrypt":true,"firstSignSecondEncrypt":true,"useTokenAsPassword":false}]},{"channel":"public","interfaces":[{"channel":"public","txNo":"000","version":"1","verifyAlgorithm":"","signAlgorithm":"","decryptAlgorithm":"","encryptAlgorithm":"","firstVerifySecondDecrypt":false,"firstSignSecondEncrypt":false,"useTokenAsPassword":false}]}],"rspCode":"0000","rspDesc":"成功"}, sign=null, updateMetadataTimestamp=0, updateConfigureTimestamp=0, code=000, desc=成功)'
17		2019-09-30 19:15:00,534 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG asynchronous call success callback, json: '{"channels":[{"channel":"test-channel","interfaces":[{"channel":"test-channel","txNo":"001","version":"1.0.0","verifyAlgorithm":"SHA512","signAlgorithm":"SHA512","decryptAlgorithm":"AES","encryptAlgorithm":"AES","firstVerifySecondDecrypt":true,"firstSignSecondEncrypt":true,"useTokenAsPassword":false}]},{"channel":"public","interfaces":[{"channel":"public","txNo":"000","version":"1","verifyAlgorithm":"","signAlgorithm":"","decryptAlgorithm":"","encryptAlgorithm":"","firstVerifySecondDecrypt":false,"firstSignSecondEncrypt":false,"useTokenAsPassword":false}]}],"rspCode":"0000","rspDesc":"成功"}' 
18		2019-09-30 19:15:00,593 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [Java AsyncTask #2] DEBUG finish fetch remote metadata...
19		2019-09-30 19:15:00,645 sessionId[1b708199-6219-47aa-957c-673a11d136a0] [main] DEBUG get 'interface com.xxx.gateway.helloworld.facade.HelloWorldFacade' stub instance 
20		2019-09-30 19:15:00,646 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG execute invoke method
21		2019-09-30 19:15:00,650 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG synchronous execute remote service request 'HelloWorldRequest(name=null)'
22		2019-09-30 19:15:00,658 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG async call channel:'test-channel' txNo:'001' version:'1.0.0' 
23		2019-09-30 19:15:00,660 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG use fixed string as password, '1234567890'
24		2019-09-30 19:15:00,660 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG sign --> encrypt
25		2019-09-30 19:15:02,827 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG sync call ApiRequest:ApiRequest(channel=test-channel, txNo=001, version=1.0.0, sessionId=7b0e46a2-c007-4c90-8071-91b9a3a6fa30, uid=null, uic=null, deviceManufacturer=null, deviceModel=null, macAddress=null, deviceType=null, osVersion=null, appVersion=null, data=yjX7C6HZpDYYuc6SPz4C2Q==, timestamp=20190930171500657, token=null, sign=860180880f0fe2c0eb1587d9b3bb50423be8308ed951af481ffe6e2dee156637a43baa10239d6626b7fa953a8e665cceceef08eaf071ea2f5cdfe305c92f76c1, lng=null, lat=null) 
26		2019-09-30 19:15:02,829 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG get Interface Connector class com.rnkrsoft.platform.client.connector.http.HttpInterfaceConnector
27		2019-09-30 19:15:02,831 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG call 'http://localhost:8090/api', request '{"channel":"test-channel","txNo":"001","version":"1.0.0","sessionId":"7b0e46a2-c007-4c90-8071-91b9a3a6fa30","deviceManufacturer":"PC","deviceModel":"amd64","deviceType":"Windows 10","osVersion":"10.0","data":"yjX7C6HZpDYYuc6SPz4C2Q\u003d\u003d","timestamp":"20190930171500657","sign":"860180880f0fe2c0eb1587d9b3bb50423be8308ed951af481ffe6e2dee156637a43baa10239d6626b7fa953a8e665cceceef08eaf071ea2f5cdfe305c92f76c1","lng":0.0,"lat":0.0}' 
28		2019-09-30 19:15:04,803 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG call 'http://localhost:8090/api', success, response '{"data":"u+XUw8vNpl0UPY+Vdr88svSTLpb9tpxCyV8eKJI1z+kOWOtGVhYCEmAPOq4QJuj6ZXqeQJ0wZFLMWu4hR3wTwu9hjkEgLufIH503fnafLeJYuadaTntSN1ev2nlVEWh2","sign":"1ba3d9d2715eb586d297a50979a166f120ad23a4033209201ff1153dd1e6704fc33f8ac2528d64f0ddbb31e8203370c9557dd69758d5c4d992f2a3553d78ab22","updateMetadataTimestamp":0,"updateConfigureTimestamp":0,"code":"000","desc":"成功"}' 
29		2019-09-30 19:15:04,806 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG sync call ApiResponse:ApiResponse(data=u+XUw8vNpl0UPY+Vdr88svSTLpb9tpxCyV8eKJI1z+kOWOtGVhYCEmAPOq4QJuj6ZXqeQJ0wZFLMWu4hR3wTwu9hjkEgLufIH503fnafLeJYuadaTntSN1ev2nlVEWh2, sign=1ba3d9d2715eb586d297a50979a166f120ad23a4033209201ff1153dd1e6704fc33f8ac2528d64f0ddbb31e8203370c9557dd69758d5c4d992f2a3553d78ab22, updateMetadataTimestamp=0, updateConfigureTimestamp=0, code=000, desc=成功) 
30		2019-09-30 19:15:04,808 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG use fixed string as password, '1234567890'
31		2019-09-30 19:15:04,809 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG verify --> decrypt
32		2019-09-30 19:15:04,819 sessionId[7b0e46a2-c007-4c90-8071-91b9a3a6fa30] [main] DEBUG synchronous execute remote service response 'HelloWorldResponse(super=AbstractResponse(rspCode=002, rspDesc=请输入用户姓名), result=null)'
33		HelloWorldResponse(super=AbstractResponse(rspCode=002, rspDesc=请输入用户姓名), result=null)

```

这个客户端的日志可以反映出交换元信息正常，调用业务接口发生错误。

#### 4.错误分析

错误信息是002:请输入用户姓名。这个提示信息是因为业务接口请求对象中没有输入name字段情况下，校验框架自动返回的提示信息，这个提示信息正是我们定义时的信息，如下：

```java
package com.xxx.gateway.helloworld.domains;

import lombok.Data;

import javax.web.doc.AbstractRequest;
import javax.web.doc.annotation.ApidocElement;
import javax.web.validate.annotation.ValidateMessage;
import javax.web.validate.annotation.ValidateResult;

/**
 * Created by woate on 2019/9/30.
 */
@Data
public class HelloWorldRequest extends AbstractRequest {
    @ApidocElement(value = "姓名",
            maxLen = 10,
            minLen = 5,
            required = true,
            validateResult = @ValidateResult(
                	//如果此字段是必输，但是实际为空的情况，则返回该提示信息
                    isRequired = @ValidateMessage("请输入用户姓名") //提示的正是这个字段的中文信息
            )
    )
    String name;
}

```

知道错误后我们增加name输入

```java
    /**
     * 调用应用网关接口
     * @throws Exception
     */
    @Test
    public void testHelloWorld() throws Exception {
        ServiceFactory serviceFactory = ServiceFactory.getInstance();
        serviceFactory.settingFallback("public", false, "localhost", 8090, "api");
        serviceFactory.settingFallback("test-channel", false, "localhost", 8090, "api");
        serviceFactory.setPassword("1234567890");
        serviceFactory.setKeyVector("1234567890654321");
        serviceFactory.addServiceClasses(HelloWorldFacade.class);
        serviceFactory.init();
        HelloWorldFacade helloWorldFacade = serviceFactory.get(HelloWorldFacade.class);
        HelloWorldRequest request = new HelloWorldRequest();
        request.setName("woate");
        HelloWorldResponse response = helloWorldFacade.helloWorld(request);
        System.out.println(response);
    }
```

执行后返回的就已经是成功信息

```
2019-09-30 19:58:11,090 sessionId[cbf58581-7a73-41ed-979a-d5c11c10dac5] [main] DEBUG synchronous execute remote service response 'HelloWorldResponse(super=AbstractResponse(rspCode=0000, rspDesc=成功), result=Hello World,woate)'
HelloWorldResponse(super=AbstractResponse(rspCode=0000, rspDesc=成功), result=Hello World,woate)

```

返回信息Hello World,woate




# 搭建常见错误

1. 出现Caused by: java.lang.NoClassDefFoundError: org/apache/ibatis/transaction/TransactionFactory

   ```
   九月 30, 2019 1:46:40 下午 org.apache.catalina.core.StandardContext listenerStart
   严重: Exception sending context initialized event to listener instance of class org.springframework.web.context.ContextLoaderListener
   org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'ormScannerConfigurer' defined in file [D:\workspaces\gateway-helloworld\gateway-helloworld-war\target\classes\applicationContext-orm.xml]: Invocation of init method failed; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'ormSessionFactoryBean' defined in file [D:\workspaces\gateway-helloworld\gateway-helloworld-war\target\classes\applicationContext-orm.xml]: Instantiation of bean failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [com.rnkrsoft.framework.orm.spring.OrmSessionFactoryBean]: No default constructor found; nested exception is java.lang.NoClassDefFoundError: org/apache/ibatis/transaction/TransactionFactory
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1630)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:553)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:481)
   	at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:312)
   	at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:230)
   	at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:308)
   	at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:202)
   	at org.springframework.context.support.PostProcessorRegistrationDelegate.invokeBeanFactoryPostProcessors(PostProcessorRegistrationDelegate.java:115)
   	at org.springframework.context.support.AbstractApplicationContext.invokeBeanFactoryPostProcessors(AbstractApplicationContext.java:687)
   	at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:525)
   	at org.springframework.web.context.ContextLoader.configureAndRefreshWebApplicationContext(ContextLoader.java:443)
   	at org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:325)
   	at org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:107)
   	at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4939)
   	at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5434)
   	at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:150)
   	at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1559)
   	at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1549)
   	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
   	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
   	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
   	at java.lang.Thread.run(Thread.java:748)
   Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'ormSessionFactoryBean' defined in file [D:\workspaces\gateway-helloworld\gateway-helloworld-war\target\classes\applicationContext-orm.xml]: Instantiation of bean failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [com.rnkrsoft.framework.orm.spring.OrmSessionFactoryBean]: No default constructor found; nested exception is java.lang.NoClassDefFoundError: org/apache/ibatis/transaction/TransactionFactory
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.instantiateBean(AbstractAutowireCapableBeanFactory.java:1159)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:1103)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:511)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:481)
   	at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:312)
   	at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:230)
   	at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:308)
   	at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:197)
   	at org.springframework.context.support.AbstractApplicationContext.getBean(AbstractApplicationContext.java:1080)
   	at com.rnkrsoft.framework.orm.spring.OrmScannerConfigurer.afterPropertiesSet(OrmScannerConfigurer.java:163)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.invokeInitMethods(AbstractAutowireCapableBeanFactory.java:1688)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1626)
   	... 21 more
   Caused by: org.springframework.beans.BeanInstantiationException: Failed to instantiate [com.rnkrsoft.framework.orm.spring.OrmSessionFactoryBean]: No default constructor found; nested exception is java.lang.NoClassDefFoundError: org/apache/ibatis/transaction/TransactionFactory
   	at org.springframework.beans.factory.support.SimpleInstantiationStrategy.instantiate(SimpleInstantiationStrategy.java:85)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.instantiateBean(AbstractAutowireCapableBeanFactory.java:1151)
   	... 32 more
   Caused by: java.lang.NoClassDefFoundError: org/apache/ibatis/transaction/TransactionFactory
   	at java.lang.Class.getDeclaredConstructors0(Native Method)
   	at java.lang.Class.privateGetDeclaredConstructors(Class.java:2671)
   	at java.lang.Class.getConstructor0(Class.java:3075)
   	at java.lang.Class.getDeclaredConstructor(Class.java:2178)
   	at org.springframework.beans.factory.support.SimpleInstantiationStrategy.instantiate(SimpleInstantiationStrategy.java:80)
   	... 33 more
   Caused by: java.lang.ClassNotFoundException: org.apache.ibatis.transaction.TransactionFactory
   	at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1702)
   	at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1547)
   	... 38 more
   
   九月 30, 2019 1:46:40 下午 org.apache.catalina.core.StandardContext startInternal
   严重: Error listenerStart
   九月 30, 2019 1:46:40 下午 org.apache.catalina.core.StandardContext startInternal
   严重: Context [] startup failed due to previous errors
   九月 30, 2019 1:46:40 下午 org.apache.catalina.core.ApplicationContext log
   信息: Closing Spring root WebApplicationContext
   九月 30, 2019 1:46:40 下午 org.apache.catalina.loader.WebappClassLoader clearReferencesJdbc
   严重: The web application [] registered the JDBC driver [com.mysql.cj.jdbc.Driver] but failed to unregister it when the web application was stopped. To prevent a memory leak, the JDBC Driver has been forcibly unregistered.
   九月 30, 2019 1:46:40 下午 org.apache.catalina.loader.WebappClassLoader clearReferencesJdbc
   严重: The web application [] registered the JDBC driver [org.h2.Driver] but failed to unregister it when the web application was stopped. To prevent a memory leak, the JDBC Driver has been forcibly unregistered.
   九月 30, 2019 1:46:40 下午 org.apache.catalina.loader.WebappClassLoader clearReferencesThreads
   严重: The web application [] appears to have started a thread named [Log4j2-TF-3-Scheduled-1] but has failed to stop it. This is very likely to create a memory leak.
   九月 30, 2019 1:46:40 下午 org.apache.catalina.loader.WebappClassLoader clearReferencesThreads
   严重: The web application [] appears to have started a thread named [Log4j2-TF-2-AsyncLoggerConfig-2] but has failed to stop it. This is very likely to create a memory leak.
   九月 30, 2019 1:46:40 下午 org.apache.catalina.loader.WebappClassLoader clearReferencesThreads
   严重: The web application [] appears to have started a thread named [Abandoned connection cleanup thread] but has failed to stop it. This is very likely to create a memory leak.
   九月 30, 2019 1:46:40 下午 org.apache.coyote.AbstractProtocol start
   ```

   这个原因是来自于接口平台依赖的framework-standalone没有导入myBatis，需要在容器项目pom.xml增加如下：

   ```xml
   <!-- https://mvnrepository.com/artifact/org.mybatis/mybatis -->
   <dependency>
       <groupId>org.mybatis</groupId>
       <artifactId>mybatis</artifactId>
       <version>3.3.1</version>
   </dependency>
   ```

2. 出现nested exception is java.lang.NoClassDefFoundError: org/aspectj/lang/annotation/Pointcut

   ```
   九月 30, 2019 1:54:34 下午 org.apache.catalina.core.StandardContext listenerStart
   严重: Exception sending context initialized event to listener instance of class org.springframework.web.context.ContextLoaderListener
   org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'org.springframework.aop.config.internalAutoProxyCreator': Initialization of bean failed; nested exception is java.lang.NoClassDefFoundError: org/aspectj/lang/annotation/Pointcut
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:562)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:481)
   	at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:312)
   	at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:230)
   	at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:308)
   	at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:202)
   	at org.springframework.context.support.PostProcessorRegistrationDelegate.registerBeanPostProcessors(PostProcessorRegistrationDelegate.java:225)
   	at org.springframework.context.support.AbstractApplicationContext.registerBeanPostProcessors(AbstractApplicationContext.java:703)
   	at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:528)
   	at org.springframework.web.context.ContextLoader.configureAndRefreshWebApplicationContext(ContextLoader.java:443)
   	at org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:325)
   	at org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:107)
   	at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4939)
   	at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5434)
   	at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:150)
   	at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1559)
   	at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1549)
   	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
   	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
   	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
   	at java.lang.Thread.run(Thread.java:748)
   Caused by: java.lang.NoClassDefFoundError: org/aspectj/lang/annotation/Pointcut
   	at org.springframework.aop.aspectj.annotation.AbstractAspectJAdvisorFactory.<clinit>(AbstractAspectJAdvisorFactory.java:62)
   	at org.springframework.aop.aspectj.annotation.AnnotationAwareAspectJAutoProxyCreator.initBeanFactory(AnnotationAwareAspectJAutoProxyCreator.java:78)
   	at org.springframework.aop.framework.autoproxy.AbstractAdvisorAutoProxyCreator.setBeanFactory(AbstractAdvisorAutoProxyCreator.java:60)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.invokeAwareMethods(AbstractAutowireCapableBeanFactory.java:1648)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1617)
   	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:553)
   	... 20 more
   Caused by: java.lang.ClassNotFoundException: org.aspectj.lang.annotation.Pointcut
   	at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1702)
   	at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1547)
   	... 26 more
   
   九月 30, 2019 1:54:34 下午 org.apache.catalina.core.StandardContext startInternal
   严重: Error listenerStart
   九月 30, 2019 1:54:34 下午 org.apache.catalina.core.StandardContext startInternal
   严重: Context [] startup failed due to previous errors
   ```

   导致这个问题的原因是没有导入aop需要的依赖包aspectj，正常情况下spring-aop和spring-aspectj会传递aspectj

# 客户端

## Java客户端

提供同步调用远端接口和异步调用远端接口两种方式。此处的同步、移步与第一节介绍的同步、异步并不是一回事。这里的同步是指客户端调用内部服务器接口时必须等待服务器执行完成，才能继续进行其他操作，可理解为串行执行。而异步执行是指将请求放入一个线程池执行，执行结果由多线程设计模式中的future设计模式获取执行结果。可以同时发起多个接口的调用，而结果的处理采用回调方式进行处理，整个过程将调用转换为业务数据组装线程和一个以上的工作线程执行业务接口调用。同时支持与Spring的集成，可以对远端接口调用转换为接口声明的Spring Service调用，优点类似Dubbo的开发方式。详细参考[客户端使用](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Client4j.md)中的Spring集成用法章节。

## Android客户端

安卓客户端与Java客户端用法一致，客户端自动根据运行环境选择是Java环境还是安卓环境。详细参考[客户端使用](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Client4j.md)。

## iOS客户端

iOS客户端目前并未开源。

# 远程配置中心

远程配置中心是用于发布接口通道和接口交易信息的应用。其通信格式已定义在interface-platform-protocol。

```java
/**
 * Created by rnkrsoft.com on 2018/6/23.
 * 网关远程配置
 */
public interface ConfigureService {
    /**
     * 拉取远程配置信息
     * @param request 请求对象
     * @param clientAddress 客户端地址
     * @param clientPort 客服端端口号
     * @return 应答
     */
    FetchConfigureResponse fetchConfigure(FetchConfigureRequest request, 
                                          String clientAddress, 
                                          int clientPort);
}

```

此接口作为后端提供配置服务的定义。其实质是提供请求数据格式为

```json
{
    "uic":"3203ff59-8693-450b-b7e0-7e79a41639b8",
    "channels":["public","test-channel"],
    "deviceType":"Android",
    "appVersion":"4.0.0",
    "lng":"12.34",
    "lat":"34.56"
}
```

应答格式为

```json
{
    "channels":[
        {
            "channel":"public",
         	"gatewayAddresses":[
                {
                    "areaCode":"",
                    "schema":"http",
                    "host":"127.0.0.1",
                    "port":8090,
                    "contextPath":"/api"
                }
            ]
        },
    	{
            "channel":"test-channel",
         	"gatewayAddresses":[
                {
                    "areaCode":"",
                    "schema":"http",
                    "host":"localhost",
                    "port":8090,
                    "contextPath":"/api"
                }
            ]
        }
    ],
    "keyVector":"1234567890123456",
    "httpConnectTimeoutSecond":30,
    "httpReadTimeoutSecond":30,
    "asyncExecuteThreadPoolSize":5,
    "debug":false,
    "autoLocate":true,
    "verboseLog":false,
    "env":1,
    "envDesc":"开发环境",
    "mockLng":"12.34",
    "mockLat":"45.67",
    "code":"000",
    "desc":"成功"
}
```

远程配置接口通过传入用户识别码(UIC)、设备类型、APP版本号、经纬度，综合确定一条唯一路由。路由指向特定通道对应的服务器。应答节点中的channels则正是这些信息。客户端将这些信息缓存在客户端中，在调用这些通道下的交易，则根据匹配的服务器发起调用特定的服务器地址。这些过程都已经集成在客户端中。只需要如下配置：

```java
ServiceFactory serviceFactory = ServiceFactory.getInstance();
 /*a.*/ serviceFactory.settingConfigure(false, "127.0.0.1", 8090, "/configure");//远程配置
 /*b.*/ serviceFactory.settingFallback("public", false, "localhost", 8090, "api");
 /*c.*/ serviceFactory.settingFallback("test-channel", false, "localhost", 8090, "api");
 /*d.*/ serviceFactory.setPassword("1234567890");
 /*3.*/ serviceFactory.setKeyVector("1234567890654321");
        serviceFactory.addServiceClasses(HelloWorldFacade.class);
        serviceFactory.init();
        HelloWorldFacade helloWorldFacade = serviceFactory.get(HelloWorldFacade.class);
        HelloWorldRequest request = new HelloWorldRequest();
        request.setName("woate");
        HelloWorldResponse response = helloWorldFacade.helloWorld(request);
        System.out.println(response);
}
```

a这行代码用于声明，当前客户端要连接的远程配置中心信息。

b行和c行用于声明在远程配置中信息获取失败的情况下，启用通道配置。具体的可以移步[客户端使用](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Client4j.md)，有更详细的介绍。