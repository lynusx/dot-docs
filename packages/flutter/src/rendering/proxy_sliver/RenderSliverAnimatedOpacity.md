---
title: RenderSliverAnimatedOpacity
slug: RenderSliverAnimatedOpacity-class
---

使其 Sliver 子组件部分透明，透明度由 [Animation]（动画）驱动。

这是 [RenderSliverOpacity] 的一个变体，使用 [Animation<double>] 而非 [double] 来控制不透明度。

## 构造函数

### new

```dart
RenderSliverAnimatedOpacity({
  required Animation<double> opacity,
  bool alwaysIncludeSemantics = false,
  RenderSliver? sliver,
})
```

创建一个部分透明的渲染对象。
