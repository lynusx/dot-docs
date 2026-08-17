---
title: RenderAnimatedOpacity
slug: RenderAnimatedOpacity-class
---

使其子组件部分透明，透明度由一个 [Animation] 驱动。

这是 [RenderOpacity] 的一个变体，使用 [Animation<double>] 而非 [double] 来控制透明度。

## 构造函数

### new

```dart
RenderAnimatedOpacity({
  required Animation<double> opacity,
  bool alwaysIncludeSemantics = false,
  RenderBox? child,
})
```

创建一个部分透明的渲染对象。
