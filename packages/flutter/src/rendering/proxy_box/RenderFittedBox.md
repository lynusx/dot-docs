---
title: RenderFittedBox
slug: RenderFittedBox-class
---

根据 [fit] 在自身范围内缩放并定位其子组件。

## 构造函数

### new

```dart
RenderFittedBox({
  BoxFit fit = BoxFit.contain,
  AlignmentGeometry alignment = Alignment.center,
  TextDirection? textDirection,
  RenderBox? child,
  Clip clipBehavior = Clip.none,
})
```

在自身范围内缩放并定位其子组件。

## 实例属性

### alignment

无设置器
如何在父组件的边界内对齐子组件。

对齐值 (0.0, 0.0) 会将子组件对齐到其父组件边界的左上角。对齐值 (1.0, 0.5) 会将子组件对齐到其父组件边界右边缘的中点。

如果将此属性设为 [AlignmentDirectional] 对象，则 [textDirection] 不能为 null。

### clipBehavior

无设置器
{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.none]。

### fit

无设置器
在布局分配的空间内如何嵌入子组件。

### textDirection

无设置器
用于解析 [alignment] 的文本方向。

可以将此属性改为 null，但前提是 [alignment] 已被改为不依赖文本方向的值。
