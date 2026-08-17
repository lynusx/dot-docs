---
title: MissingPluginException
slug: MissingPluginException-class
---

当平台交互未能找到处理插件时抛出。

另请参阅：

- [MethodChannel.invokeMethod]，如果没有找到该方法调用对应的插件处理程序，它会以 [MissingPluginException] 完成返回的 future。
- [OptionalMethodChannel.invokeMethod]，如果没有找到该方法调用对应的插件处理程序，它会以 null 完成返回的 future。

## 构造函数

### new

```dart
MissingPluginException([String? message])
```

创建一个 [MissingPluginException]，可选带有一条人类可读的错误消息。

## 实例属性

### message

一条人类可读的错误消息，可能为 null。
