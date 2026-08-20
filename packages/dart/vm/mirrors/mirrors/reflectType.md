---
title: reflectType
slug: reflectType-function
---

```dart
TypeMirror reflectType(Type key, [List<Type>? typeArguments])
```

反映 [key] 所表示的类型。

如果 [key] 不是 [Type] 的实例，则此函数抛出 [ArgumentError]。

可选择为泛型类传入 [typeArguments] 列表。如果提供了该列表，则 [key] 必须是泛型类类型，且提供的类型参数数量必须等于该类所声明的类型变量数量。

请注意，由于无法从另一个 Isolate 获取 [Type] 对象，此函数只能用于获取当前 Isolate 中类型的类型镜像。
