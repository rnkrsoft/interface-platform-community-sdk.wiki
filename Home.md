[![Maven central](https://maven-badges.herokuapp.com/maven-central/com.rnkrsoft.platform/interface-platform-standalone/badge.svg)](http://search.maven.org/#search|ga|1|g%3A%22com.rnkrsoft.platform%22%20AND%20a%3A%22interface-platform-standalone%22)

```xml
<dependency>
    <groupId>com.rnkrsoft.platform</groupId>
    <artifactId>interface-platform-standalone</artifactId>
    <version>最新版本号</version>
</dependency>
```
## 接口平台场景

1. 外部系统请求一个对外暴露服务的内部系统

2. 内部系统主动请求一个外部系统

## 通信方式

1. 同步通信

   1. 请求后保持通信链路，在请求处理后返回应答

2. 异步通信

   1. 请求后直接返回，并不应答
   2. 处理完成后进行应答

## 幂等性

1. 在通信过程中同一个标识的请求可进行多次请求，保证有相同的结果返回

## 起源
- [起源](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Source.md)

## 设计

- [设计](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Design.md)

## 快速入门

- [快速入门](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Getting-Started.md)
- [API 手册](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/Api-Reference.md)

## 用户指南
- [1.0.x版本 用户指南](User-Guide.md)

## 关联项目
-  https://github.com/rnkrsoft/interface-platform-protocol
- https://github.com/rnkrsoft/interface-platform-community-sdk
- https://github.com/rnkrsoft/interface-platform-compiler
- https://github.com/rnkrsoft/interface-platform-client4j-sdk
- https://github.com/rnkrsoft/interface-platform-client4ios-sdk

## 联系
- [FAQ](FAQ.md)
- [Submit an issue](https://github.com/rnkrsoft/interface-platform-community-sdk/issues/new)
- [Open a pull request](https://github.com/rnkrsoft/interface-platform-community-sdk/compare)

## 变更日志
* [Change Log](https://github.com/rnkrsoft/interface-platform-community-sdk/wiki/CHANGELOG.md)