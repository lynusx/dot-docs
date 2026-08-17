---
title: debugIsSerializableForRestoration
slug: debugIsSerializableForRestoration-function
---

```dart
bool debugIsSerializableForRestoration(Object? object)
```

当给定的 `object` 可用于状态恢复的序列化时，返回 true。

只应在断言内部调用。在非 debug 构建下始终返回 false。

