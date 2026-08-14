---
title: objectRuntimeType
slug: objectRuntimeType-function
---

```dart
String objectRuntimeType(Object? object, String optimizedValue)
```

框架代码应优先使用此方法，而不是对 [Object.runtimeType] 调用 `toString`。

对运行时类型调用 `toString` 是一个开销不小的操作，可能对性能造成负面影响。如果启用了断言，此方法将返回 `object.runtimeType.toString()`；否则将返回 [optimizedValue]，该参数必须是一个简单的常量字符串。
