---
title: RenderAligningShiftedBox
slug: RenderAligningShiftedBox-class
---

抽象类，用于使用 [AlignmentGeometry] 对齐子组件的单子布局渲染盒（render box）。

## 构造函数

### new

```dart
RenderAligningShiftedBox({
  AlignmentGeometry alignment = Alignment.center,
  required TextDirection? textDirection,
  RenderBox? child,
})
```

为子类初始化成员变量。

如果 [alignment] 与方向相关，则 [textDirection] 不能为 null。

## 实例属性

### alignment

无设置器（setter）
如何对齐子组件。

对齐方式的 x 值和 y 值分别控制水平对齐和垂直对齐。x 值为 -1.0 表示子组件的左边缘与父级的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父级的右边缘对齐。其他值按线性方式进行插值（及外插）。例如，值为 0.0 表示子组件的中心与父级的中心对齐。

如果将其设置为 [AlignmentDirectional] 对象，则 [textDirection] 不能为 null。

### alignment

将对齐方式设置为新值，并触发布局更新。

### resolvedAlignment

无设置器（setter）
用于对齐子组件的 [Alignment]。

这是根据 [textDirection] 解析后的 [alignment]。子类在计算子组件的偏移量时，应使用 [resolvedAlignment] 而非直接使用 [alignment]。

该值发生变化时会调用 [performLayout] 方法。

### textDirection

无设置器（setter）
用于解析 [alignment] 的文本方向。

此值可以被更改为 null，但前提是 [alignment] 已被更改为不依赖方向的值。

## 实例方法

### alignChild

```dart
void alignChild()
```

将当前的 [alignment] 应用于 [child]。

如果子类具有子组件，应调用此方法，以让此类执行实际的对齐操作。如果没有子组件，则不要调用此方法。

此方法必须在子组件完成布局、且此对象自身的尺寸已设置之后调用。
