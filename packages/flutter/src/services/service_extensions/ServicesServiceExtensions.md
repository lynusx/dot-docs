---
title: ServicesServiceExtensions
slug: ServicesServiceExtensions-enum
---

services 库的服务扩展常量。

框架在注册服务扩展时会使用这些常量，调用这些服务扩展的工具和服务同样也会用到它们。

应通过在枚举值上调用 `.name` 属性，获取每个扩展名对应的 String 值。

## 枚举值

### profilePlatformChannels

服务扩展的名称，调用后会切换是否定期向控制台打印有关 Platform Channels 使用情况的统计信息，同时 Timeline 事件会显示发送消息与接收消息之间的耗时（不含编码和解码时间）。

另请参阅：

- [debugProfilePlatformChannels]，此服务扩展所暴露的标志位。
- [ServicesBinding.initServiceExtensions]，该服务扩展在此处注册。

### evict

服务扩展的名称，调用后会从 rootBundle 缓存中驱逐某张图片，并导致图片缓存被清空。

热重载模式使用它来清除已发生变化的资源缓存。调用此服务扩展时应传入图片路径的 String 值（例如 foo.png）。

另请参阅：

- [ServicesBinding.initServiceExtensions]，该服务扩展在此处注册。
