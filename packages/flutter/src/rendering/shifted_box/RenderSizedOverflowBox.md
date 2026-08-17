---
title: RenderSizedOverflowBox
slug: RenderSizedOverflowBox-class
---

一个具有特定尺寸的渲染对象，但会将其原始约束传递给子组件，并允许子组件溢出。

如果子组件最终得到的尺寸与此渲染对象的尺寸不同，则子组件会根据 [alignment] 属性进行对齐。

另请参阅：

- [RenderConstraintsTransformBox]，一个渲染对象，它会先对约束应用任意变换，再用新约束调整子组件的尺寸，并将任何溢出视为错误。
- [RenderConstrainedOverflowBox]，一个渲染对象，它对子组件施加的约束不同于从父级获得的约束，可能允许子组件溢出父级。

## 构造函数

### new

```dart
RenderSizedOverflowBox({
  RenderBox? child,
  required Size requestedSize,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
})
```

创建一个具有给定尺寸、并允许其子组件溢出的渲染盒（render box）。

如果 [alignment] 与方向相关，则 [textDirection] 参数不能为 null。

## 实例属性

### requestedSize

无设置器（setter）
此渲染盒应尝试达到的尺寸。
