---
title: BoxConstraintsTransform
slug: BoxConstraintsTransform-typedef
---

```dart
typedef BoxConstraintsTransform =
    BoxConstraints Function(BoxConstraints constraints)
```

用于将一个 [BoxConstraints] 转换为另一个 [BoxConstraints] 的函数签名。

由 [RenderConstraintsTransformBox] 和 [ConstraintsTransformBox] 使用。通常调用方要求返回的 [BoxConstraints] 满足 [BoxConstraints.isNormalized]。
