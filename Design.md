# 约定
* 交易方向(direction)：
* 通信类型(type)
# 思路
对于相同的业务交易，在不同渠道商那里定义的接口的格式是不一样的，甚至通信方式也不一样。如果针对每一个渠道商的接口都进行开发，势必造成重复建设的问题。如果我们针对同类型的相同业务含义的交易进行抽象，利用组合和分拆，将外部接口的一个聚合接口拆解为我们内部的多个不同业务含义的接口或者将外部一组相同的接口组合为一个我们内部的一个业务接口呢？经过仔细的分析和多次修改设计，设计出第一代的接口平台用于某国企P2P业务。从这个角度看都是"内部系统->外部系统"，但是也有外部系统采用异步通信方式，那么问题就变成了"外部系统->内部系统"。针对这两种类型的情况再叠加不同的通信类型，则可组合出四种通信场景。

|      | 交易方向 | 通信类型 | 备注                           |
| ---- | -------- | -------- | ------------------------------ |
| IS   | INNER    | SYNC     | 内部系统向外提供同步接口服务   |
| IA   | INNER    | ASYNC    | 内部系统向外提供异步接口服务   |
| OS   | OUTER    | SYNC     | 内部系统调用第三方同步接口服务 |
| OA   | OUTER    | ASYNC    | 内部系统调用第三方异步接口服务 |

下面为了简化描述，对所有场景采用第一列的简写描述。

# 流程

## IS场景

内部系统向外提供同步接口服务的场景实现的引擎为com.rnkrsoft.platform.InnerInterfaceEngine
1. 验证交易码是否为空

2. 验证IP的有效性，是否根据城市是否允许访问

3. 根据交易码获取交易定义信息

4. 根据交易定义检查是否验证TOKEN

5. 将接收到的报文填充到outerMessage

6. 获取安全服务实现

7. 根据相应算法进行验签和解密

8. 调用转换服务进行 从outerMessage-->innerObject

9. 创建请求记录

10. 根据服务类型（Local,SpringBean,Dubbo）调用服务，发生错误创建应答记录，并更新请求记录

11. 调用转换服务进行 从innerObject-->outerMessage

12. 根据相应算法进行加密和签字

13. 创建应答记录

14. 返回结果

## IA场景

目前未进行该场景的开发。

## OS场景

内部系统调用第三方同步接口服务场景实现的引擎为com.rnkrsoft.platform.OuterInterfaceEngine

1. 根据服务接口上标注注解的txNo创建请求对象
2. 验证交易码是否为空
3. 获取交易定义信息
4. 调用转换服务进行 从innerObject-->outerMessage
5. 根据相应算法进行加密和签字
6. 创建请求记录
7. 根据发送服务类型（HTTP,Dubbo）调用发送服务，发送错误创建应答记录，并更新请求记录
8. 接收到应答后，根据相应算法进行验签和解密
9. 调用转换服务进行 从outerMessage-->innerObject
10. 创建应答记录
11. 根据innerObject应答码更新请求记录
12. 返回innerObject对象



## OA场景

内部系统调用第三方异步接口服务场景实现的引擎为OuterAsyncRequestInterfaceEngine和OuterAsyncResponsetInterfaceEngine

​	TODO

# 核心类职责

# 数据转换

内外部数据转换使用com.rnkrsoft.platform.service.ConvertService完成，该服务用于将输入的数据从一个格式转化为另一种格式。

```java
package com.rnkrsoft.platform.service;

import com.rnkrsoft.platform.InterfaceContext;

/**
 * Created by rnkrsoft.com on 2018/6/23.
 * 数据格式转换服务
 */
public interface ConvertService {
    /**
     * 用于将内部格式编码成外部格式
     * @param ctx 上下文
     * @return 转换成功返回真
     */
    boolean code(InterfaceContext ctx);

    /**
     * 用于将外部格式编码为内部格式
     * @param ctx 上下文
     * @return 转换成功返回真
     */
    boolean decode(InterfaceContext ctx);
}

```

code(InterfaceContext)用于将内部格式编码成外部格式。decode(InterfaceContext)用于将外部格式编码为内部格式。

上下文中存放的数据均抽象为InterfaceData,其拥有主要的三个字段，如下：

```java
public final class InterfaceData {
    /**
     * 明文
     */
    String plainText;
    /**
     * 密文
     */
    String cipherText;
    /**
     * 参数签名
     */
    String sign;
}
```

plainText是用于承载未加密数据信息，cipherText是用于承载加密数据信息，sign用于对cipherText进行的消息签字。

在未配置转换服务情况下，使用com.rnkrsoft.platform.service.impl.DefaultConvertService实现,这是一个什么也不做的默认服务。

## 安全服务

数据的加密与解密之前的转换通过安全服务实现，其定义如下:

```java
package com.rnkrsoft.platform.service;

import com.rnkrsoft.platform.InterfaceContext;
import com.rnkrsoft.platform.InterfaceData;

/**
 * Created by rnkrsoft.com on 2018/6/23.
 * 安全服务
 */
public interface SecurityService {
    /**
     * 生成签字
     * @param context 上下文
     * @param data 数据
     * @return 通过返回真
     */
    boolean sign(InterfaceContext context, InterfaceData data);
    /**
     * 验证签字
     * @param context 上下文
     * @param data 数据
     * @return 通过返回真
     */
    boolean verify(InterfaceContext context, InterfaceData data);

    /**
     * 加密数据
     * @param context 上下文
     * @param data 数据
     * @return 加密成功返回真
     */
    boolean encrypt(InterfaceContext context, InterfaceData data);

    /**
     * 解密数据
     * @param context 上下文
     * @param data 数据
     * @return 解密成功返回真
     */
    boolean decrypt(InterfaceContext context, InterfaceData data);
}

```

安全服务一共定义了两组操作，加解密一组，签字验签一组。操作的对象都是形参data，上下文是为其提供拓展使用的。

通常情况下使用com.rnkrsoft.platform.service.security.DefaultSecurityService。这是框架的默认实现，可以根据上下文配置的加解密算法和签字验签算法进行相关的安全处理。



## 通信消息持久化

转换数据前后数据是重要的通信数据，可以使用消息服务进行持久化，便于数据中台进行分析。消息服务定义如下：

```java
package com.rnkrsoft.platform.service;

import com.rnkrsoft.platform.InterfaceContext;
import com.rnkrsoft.platform.InterfaceData;
import com.rnkrsoft.platform.InterfaceResult;
import com.rnkrsoft.platform.enums.OrderStatusEnum;
import com.rnkrsoft.platform.enums.RspTypeEnum;
import com.rnkrsoft.platform.enums.WriteModeEnum;

import java.util.Date;

/**
 * Created by rnkrsoft.com on 2018/6/21.
 * 消息服务，用于对报文进行持久化
 */
public interface MessageService {
    /**
     * 设置是否异步写入
     * @param asyncWrite 是否异步写入
     */
    void setAsyncWrite(boolean asyncWrite);

    /**
     * 初始化消息服务
     */
    void init();
    /**
     * 创建请求订单数据
     *
     * @param context
     * @param writeOrderMode 写入模式
     * @param requestNo      请求订单号
     * @param responseNo      应答订单号
     * @param innerData      系统内侧报文
     * @param outerData      系统外侧报文
     * @param orderStatus    订单状态         @return 请求订单号
     */
    String createRequest(InterfaceContext context,
                         WriteModeEnum writeOrderMode,
                         String requestNo,
                         String responseNo,
                         InterfaceData innerData,
                         InterfaceData outerData,
                         OrderStatusEnum orderStatus,
                         Date createDate,
                         Date lastUpdateDate);


    /**
     * 创建应答订单
     *
     * @param context
     * @param writeOrderMode 写入模式
     * @param responseNo     应答订单号
     * @param requestNo      请求订单号
     * @param rspType        应答类型
     * @param innerData      系统内侧报文
     * @param outerData      系统外侧报文
     * @param innerResult    系统内侧结果
     * @param outerResult    系统外侧结果
     * @param createDate    创建日期
     * @return 应答订单号
     */
    String createResponse(InterfaceContext context,
                          WriteModeEnum writeOrderMode,
                          String responseNo,
                          String requestNo,
                          RspTypeEnum rspType,
                          InterfaceData innerData,
                          InterfaceData outerData,
                          InterfaceResult innerResult,
                          InterfaceResult outerResult,
                          Date createDate,
                          Date lastUpdateDate);
    /**
     * 创建应答订单
     *
     * @param context
     * @param writeOrderMode  写入模式
     * @param responseNo      应答订单号
     * @param requestNo       请求订单号
     * @param rspType         应答类型
     * @param innerData       系统内侧报文
     * @param outerData       系统外侧报文
     * @param innerResult     系统内侧结果
     * @param outerResult     系统外侧结果
     * @param causeStackTrace 发生异常堆栈
     * @param causeMessage    异常信息
     * @param createDate    创建日期
     * @return 应答订单号
     */
    String createResponse(InterfaceContext context,
                          WriteModeEnum writeOrderMode,
                          String responseNo,
                          String requestNo,
                          RspTypeEnum rspType,
                          InterfaceData innerData,
                          InterfaceData outerData,
                          InterfaceResult innerResult,
                          InterfaceResult outerResult,
                          String causeStackTrace,
                          String causeMessage,
                          Date createDate,
                          Date lastUpdateDate);
    /**
     * 更新订单状态
     *
     * @param writeOrderMode    写入模式
     * @param requestNo         请求号
     * @param expectOrderStatus 期望订单状态
     * @param orderStatus       修改订单状态
     * @return 影响记录条数
     */
    long updateRequestStatus(InterfaceContext context, 
	    						WriteModeEnum writeOrderMode, 
	    						String requestNo, 
	    						OrderStatusEnum expectOrderStatus, 
	    						OrderStatusEnum orderStatus);
	/**
     * 更新订单状态和应答订单号
     *
     * @param writeOrderMode    写入模式
     * @param requestNo         请求号
     * @param expectOrderStatus 期望订单状态
     * @param orderStatus       修改订单状态
     * @param responseNo        应答订单号
     * @return 影响记录条数
     */
    long updateRequestStatus(InterfaceContext context, 
	    						WriteModeEnum writeOrderMode, 
	    						String requestNo, 
	    						OrderStatusEnum expectOrderStatus, 
	    						OrderStatusEnum orderStatus, 
	    						String responseNo);
    /**
     * 根据会话号查询请求订单物理主键
     *
     * @param sessionId         会话号
     * @param expectOrderStatus 期望订单状态
     * @return 请求订单物理主键
     */
    String queryRequestBySessionId(InterfaceContext context, 
    								String sessionId, 
    								OrderStatusEnum expectOrderStatus);
}
```

消息的持久化本身是一种特别耗IO的操作，所以消息服务还定义了一个设置为异步执行的方法。异步的消息持久化请参阅com.rnkrsoft.platform.service.AbstractMessageService。对于使用消息中间件可以参阅com.rnkrsoft.platform.service.AsyncMessageQueueMessageService。

通常情况下系统可配置为实现类com.rnkrsoft.platform.service.impl.Slf4jMessageServiceImpl。这个类利用slf4j将通信日志按照格式打印到日志系统。