---
title: TransformCallback
slug: TransformCallback-typedef
---

```dart
typedef TransformCallback = Matrix4 Function(double animationValue)
```

[MatrixTransition.onTransform] 回调的签名。

根据 [MatrixTransition.animation] 的值计算出一个 [Matrix4]，用于 [MatrixTransition] 中经过变换的组件。
