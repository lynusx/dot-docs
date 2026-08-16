---
title: AnimatedSlide
slug: AnimatedSlide-class
---

只要给定的偏移量发生变化，就会自动过渡子组件相对于其正常位置偏移量的组件。

这个位移表示为相对于子组件自身大小缩放后的 [Offset]。例如，`dx` 为 0.25 的 [Offset] 会产生相当于子组件宽度四分之一的水平位移。

{@tool dartpad}
以下代码定义了一个组件，它使用 [AnimatedSlide]，通过拖动 X 轴和 Y 轴滑块，让 [FlutterLogo] 上下左右移动。

** See code in examples/api/lib/widgets/implicit_animations/animated_slide.0.dart **
{@end-tool}

另请参阅：

- [AnimatedPositioned]，作为 [Stack] 的子组件时，只要给定的位置发生变化，就会在给定的时长内自动过渡其子组件的位置。
- [AnimatedAlign]，只要给定的 [AnimatedAlign.alignment] 发生变化，就会在给定的时长内自动过渡其子组件的位置。

## 构造函数

### new

```dart
const AnimatedSlide({
  Key? key,
  Widget? child,
  required Offset offset,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其偏移位移执行动画的组件。

## 实例属性

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### offset

目标偏移量。子组件会水平方向平移 `width * dx`，垂直方向平移 `height * dy`
