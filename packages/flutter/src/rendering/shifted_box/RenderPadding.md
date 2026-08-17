---
title: RenderPadding
slug: RenderPadding-class
---

按给定的内边距（padding）向内收缩其子组件。

在向子组件传递布局约束时，内边距会按给定的内边距值缩小约束，从而使子组件以更小的尺寸进行布局。随后，内边距组件会将自身尺寸调整为其子组件的尺寸再加上内边距，从而在子组件周围有效地留出空白区域。

## 构造函数

### new

```dart
RenderPadding({
  required EdgeInsetsGeometry padding,
  TextDirection? textDirection,
  RenderBox? child,
})
```

创建一个向内收缩其子组件的渲染对象。

[padding] 参数的内边距值必须为非负数。

## 实例属性

### padding

无设置器（setter）
在每个维度上对子组件施加的内边距量。

如果将其设置为 [EdgeInsetsDirectional] 对象，则 [textDirection] 不能为 null。

### textDirection

无设置器（setter）
用于解析 [padding] 的文本方向。

此值可以被更改为 null，但前提是 [padding] 已被更改为不依赖方向的值。
