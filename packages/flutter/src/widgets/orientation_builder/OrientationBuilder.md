---
title: OrientationBuilder
slug: OrientationBuilder-class
---

构建一个可以依赖父组件方向（不同于设备方向）的组件树。

另请参阅：

- [LayoutBuilder]：公开完整的约束信息，而不仅仅是方向。
- [CustomSingleChildLayout]：在布局过程中定位其子级。
- [CustomMultiChildLayout]：可用它在布局阶段精确定义一组子级的布局。
- [MediaQueryData.orientation]：公开设备当前处于横屏还是竖屏模式。

## 构造函数

### new

```dart
const OrientationBuilder({
  Key? key,
  required OrientationWidgetBuilder builder,
})
```

创建一个方向构建器。

## 实例属性

### builder

根据该组件的方向构建位于其下方的组件。

一个组件的方向取决于其宽度相对于高度的比例。例如，即使一个 [Column] 组件是以垂直方式排列其子级，只要其宽度超过高度，它的方向也会是横屏（landscape）。
