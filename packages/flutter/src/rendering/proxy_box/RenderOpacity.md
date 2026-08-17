---
title: RenderOpacity
slug: RenderOpacity-class
---

使其子组件部分透明。

此类将其子组件绘制到一个中间缓冲区中，然后以部分透明的方式将子组件混合回场景中。

对于 0.0 和 1.0 以外的透明度值，此类的开销相对较大，因为需要将子组件绘制到中间缓冲区中。当值为 0.0 时，子组件根本不会被绘制。当值为 1.0 时，子组件会直接绘制，无需中间缓冲区。

## 构造函数

### new

```dart
RenderOpacity({
  double opacity = 1.0,
  bool alwaysIncludeSemantics = false,
  RenderBox? child,
})
```

创建一个部分透明的渲染对象。

[opacity] 参数必须介于 0.0 到 1.0 之间（含两端）。

## 实例属性

### alwaysIncludeSemantics

无设置器
无论透明度如何，是否都包含子组件的语义信息。

如果为 false，当 [opacity] 为 0.0 时会排除语义信息。

默认值为 false。

### opacity

无设置器
用于缩放子组件 alpha 值的比例。

透明度为 1.0 表示完全不透明；透明度为 0.0 表示完全透明（即不可见）。

值为 1.0 和 0.0 时会走快速绘制路径。其他值则需要将子组件绘制到中间缓冲区中，开销较大。
