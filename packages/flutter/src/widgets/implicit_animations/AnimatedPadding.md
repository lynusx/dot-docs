---
title: AnimatedPadding
slug: AnimatedPadding-class
---

[Padding] 的动画版本，只要给定的内边距发生变化，就会在给定的时长内自动过渡缩进量。

{@youtube 560 315 https://www.youtube.com/watch?v=PY2m0fhGNz4}

下面是使用此组件效果的示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_padding.mp4}

{@tool dartpad}
以下代码实现了 [AnimatedPadding] 组件，使用了 [Curves.easeInOut] 作为 [curve]。

** See code in examples/api/lib/widgets/implicit_animations/animated_padding.0.dart **
{@end-tool}

另请参阅：

- [AnimatedContainer]，可以一次过渡更多的值。
- [AnimatedAlign]，只要给定的 [AnimatedAlign.alignment] 发生变化，就会在给定的时长内自动过渡其子组件的位置。

## 构造函数

### new

```dart
AnimatedPadding({
  Key? key,
  required EdgeInsetsGeometry padding,
  Widget? child,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对子组件的内边距值执行动画的组件。

## 实例属性

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### padding

用于内嵌子组件的空间量。
