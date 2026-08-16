---
title: DecoratedBoxTransition
slug: DecoratedBoxTransition-class
---

[DecoratedBox] 的动画版本，用于对其 [Decoration] 的各项属性做动画。

下图展示了 [DecoratedBoxTransition] 组件的效果，其 [decoration] 由设置为 [Curves.decelerate] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/decorated_box_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [DecoratedBoxTransition]：

** See code in examples/api/lib/widgets/transitions/decorated_box_transition.0.dart **
{@end-tool}

另请参阅：

- [DecoratedBox]：同样绘制 [Decoration]，但不带动画。
- [AnimatedContainer]：功能更完整的容器，同样能借助内部动画对装饰效果做动画。

## 构造函数

### new

```dart
const DecoratedBoxTransition({
  Key? key,
  required Animation<Decoration> decoration,
  DecorationPosition position = DecorationPosition.background,
  required Widget child,
})
```

创建一个动画版的 [DecoratedBox]，其 [Decoration] 动画会更新该组件。

另请参阅：

- [DecoratedBox.new]

## 实例属性

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### decoration

用于绘制装饰效果的动画。

可以使用 [DecorationTween] 创建，通常在两个 [BoxDecoration] 之间做插值。

### position

决定盒子装饰绘制在子组件之后还是之前。
