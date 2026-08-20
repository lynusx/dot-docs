---
title: ServiceExtensionResponse
slug: ServiceExtensionResponse-class
---

对服务协议扩展 RPC 的响应。

如果该 RPC 调用成功，使用 [ServiceExtensionResponse.result]；否则使用 [ServiceExtensionResponse.error]。

## 构造函数

### error

```dart
ServiceExtensionResponse.error(int errorCode, String errorDetail)
```

为服务协议扩展 RPC 创建一个错误响应。

要求 [errorCode] 为 [invalidParams]，或介于 [extensionErrorMin] 和 [extensionErrorMax] 之间。要求 [errorDetail] 是一个编码为字符串的 JSON 对象。在构造 JSON-RPC 消息时，[errorDetail] 将被直接内联。

### result

```dart
ServiceExtensionResponse.result(String result)
```

为服务协议扩展 RPC 创建一个成功响应。

要求 [result] 是一个编码为字符串的 JSON 对象。在构造 JSON-RPC 消息时，[result] 将被直接内联。

## 静态属性

### extensionError

通用扩展错误代码。

### extensionErrorMax

扩展所能提供的最大错误代码。

### extensionErrorMin

扩展所能提供的最小错误代码。

### invalidParams

无效的方法参数错误代码。

## 实例属性

### errorCode

与失败的服务协议扩展 RPC 关联的错误代码。

### errorDetail

失败的服务协议扩展 RPC 的详细信息。

### result

成功的服务协议扩展 RPC 的结果。

## 实例方法

### isError

```dart
bool isError()
```

判断此响应是否表示一个错误。
