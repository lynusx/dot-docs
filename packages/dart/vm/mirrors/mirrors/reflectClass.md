---
title: reflectClass
slug: reflectClass-function
---

```dart
ClassMirror reflectClass(Type key)
```

反映一个类声明。

设 _C_ 为 [key] 所表示的类的原始类声明。此函数返回反映 _C_ 的 [ClassMirror]。

如果 [key] 不是 [Type] 的实例，则此函数抛出 [ArgumentError]。如果 [key] 是 dynamic 或函数类型定义（typedef）的 Type，同样抛出 [ArgumentError]。

请注意，由于无法从另一个 Isolate 获取 [Type] 对象，此函数只能用于获取当前 Isolate 中类的类镜像。
