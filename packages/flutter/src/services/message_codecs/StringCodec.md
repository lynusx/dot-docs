---
title: StringCodec
slug: StringCodec-class
---

使用 UTF-8 编码的 String 消息的 [MessageCodec]。

在 Android 上，消息将使用 `java.util.String` 表示。在 iOS 上，消息将使用 `NSString` 表示。

## 构造函数

### new

```dart
const StringCodec()
```

创建一个使用 UTF-8 编码的 String 消息的 [MessageCodec]。

