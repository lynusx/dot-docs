---
title: reflect
slug: reflect-function
---

```dart
InstanceMirror reflect(dynamic reflectee)
```

反映一个实例。

返回反映 [reflectee] 的 [InstanceMirror]。如果 [reflectee] 是一个函数，或是一个具有 [:call:] 方法的类的实例，则返回的实例镜像将是 [ClosureMirror]。

请注意，由于无法从另一个 Isolate 获取对象，此函数只能用于获取当前 Isolate 中对象的镜像。
