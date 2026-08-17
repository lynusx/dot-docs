---
title: SemanticsBuilderCallback
slug: SemanticsBuilderCallback-typedef
---

```dart
typedef SemanticsBuilderCallback =
    List<CustomPainterSemantics> Function(Size size)
```

[CustomPainter.semanticsBuilder] 返回的函数的签名。

构建描述 [CustomPainter] 所绘图像的语义信息。返回列表中的每个 [CustomPainterSemantics] 会通过复制其属性转换为一个 [SemanticsNode]。

此函数完成后，不得再修改返回的列表。若要更改语义信息，该函数必须返回一个新的列表。
