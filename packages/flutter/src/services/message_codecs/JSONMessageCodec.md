---
title: JSONMessageCodec
slug: JSONMessageCodec-class
---

使用 UTF-8 编码 JSON 消息的 [MessageCodec]。

支持的消息是以下几种形式的无环值：

- null
- [bool]
- [num]
- [String]
- 由受支持值组成的 [List]
- 从字符串映射到受支持值的 [Map]

在 Android 上，消息使用 `org.json` 库解码。在 iOS 上，消息使用 `NSJSONSerialization` 库解码。两种情况下，Flutter SDK 都支持使用顶层简单消息（null、[bool]、[num] 和 [String]）。解码后的值：对于 null 会是 null/nil，其余情况则与解码一个只含单个布尔值、数字或字符串值的 JSON 数组、再取出其中唯一元素得到的结果相同。

[decodeMessage] 返回的类型是 `dynamic`（而非 `Object?`），这意味着*不会对其返回值执行类型检查*。强烈建议立即将返回值转换为已知类型，以防止因拼写错误而产生本可被类型检查器捕获的运行时错误。

## 构造函数

### new

```dart
const JSONMessageCodec()
```

创建一个 [MessageCodec]，使用 UTF-8 编码 JSON 消息。
