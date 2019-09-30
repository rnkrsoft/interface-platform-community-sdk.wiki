# 流程

## 外部请求内部系统

com.rnkrsoft.platform.InnerInterfaceEngine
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

## 内部请求外部系统

com.rnkrsoft.platform.OuterInterfaceEngine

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