---
title: JsonCyclicError
slug: JsonCyclicError-class
---

报告由于存在循环引用而无法将对象字符串化。

自我引用的对象无法通过 [JsonCodec.encode]/[JsonEncoder.convert] 进行序列化。检测到循环引用时，会抛出 [JsonCyclicError]。

## 构造函数

### new

```dart
JsonCyclicError(super.object)
```

检测到的循环中第一个对象。
