---
title: Expansible
slug: Expansible-class
---

一个可以展开和折叠的 [StatefulWidget]。

一个 [Expansible] 由一个始终显示的头部（header）和一个主体（body）组成，主体在折叠状态下隐藏，在展开状态下显示。

[Expansible] 通过由 [AnimationController] 驱动的动画来展开或折叠。当该组件展开时，其主体的高度会从 0 动画过渡到完全展开的高度。

该组件通常与 [ListView] 一起使用，以创建"展开/折叠"式的列表项。当与 [ListView] 这类可滚动组件一起使用时，必须为 [key] 指定一个唯一的 [PageStorageKey]，以便 [Expansible] 在滚出和滚回可视区域时能够保存和恢复其展开状态。

提供 [headerBuilder] 和 [bodyBuilder] 回调来构建头部和主体组件。还可以提供一个额外的 [expansibleBuilder] 回调，以进一步自定义该组件的布局。

[Expansible] 本身并不会自动切换展开状态。要切换展开状态，需要根据需要调用 [ExpansibleController.expand] 和 [ExpansibleController.collapse]，最典型的场景是在 [headerBuilder] 返回的头部被点击时调用。

{@tool dartpad}
此示例演示了如何使用 [Expansible] 组件，以及如何使用 [ExpansibleController] 以编程方式展开或折叠它。

** See code in examples/api/lib/material/expansible/expansible.0.dart **
{@end-tool}

另请参阅：

- [ExpansionTile]，一个采用 Material 风格、可展开和折叠的组件。

## 构造函数

### new

```dart
const Expansible({
  Key? key,
  required ExpansibleComponentBuilder headerBuilder,
  required ExpansibleComponentBuilder bodyBuilder,
  required ExpansibleController controller,
  ExpansibleBuilder expansibleBuilder = _defaultExpansibleBuilder,
  AnimationStyle? animationStyle,
  Duration duration = const Duration(milliseconds: 200),
  Curve curve = Curves.ease,
  Curve? reverseCurve,
  bool maintainState = true,
})
```

创建一个 [Expansible] 实例。

## 实例属性

### animationStyle

用于覆盖展开动画的曲线和持续时间。

如果提供了 [AnimationStyle.duration]，将使用它来代替 [duration]。如果未提供，则使用 [duration]，其默认值为 200ms。

如果提供了 [AnimationStyle.curve]，将用它来覆盖 [curve]。如果它为 null，则使用 [curve]。否则默认使用 [Curves.ease]。

如果提供了 [AnimationStyle.reverseCurve]，将用它来覆盖 [reverseCurve]。如果它为 null，则使用 [reverseCurve]。

要禁用主题动画，请使用 [AnimationStyle.noAnimation]。

### bodyBuilder

构建可折叠的主体。

当该组件展开时，其主体的高度会从 0 动画过渡到完全展开的高度。

### controller

用于展开和折叠该组件。

该控制器管理展开状态并切换展开与折叠。

### curve

展开动画的曲线。

默认值为 [Curves.ease]。

此属性已弃用，请改用 [animationStyle]。

### duration

展开动画的持续时间。

默认持续时间为 200ms。

此属性已弃用，请改用 [animationStyle]。

### expansibleBuilder

使用 [headerBuilder] 和 [bodyBuilder] 的结果来构建该组件。

默认会将头部和主体放置在一个 [Column] 中。

### headerBuilder

构建始终显示的头部。

许多使用场景会在此头部被点击时切换展开状态。要切换展开状态，请调用 [ExpansibleController.expand] 或 [ExpansibleController.collapse]。

### maintainState

当该组件展开或折叠时，是否保持主体的状态。

如果为 true，组件折叠时主体仍会保留在部件树中。否则，组件折叠时主体会从部件树中移除，并在展开时重新创建。

默认值为 true。

### reverseCurve

展开动画的反向曲线。

如果为 null，则两个方向都使用 [curve]。

此属性已弃用，请改用 [animationStyle]。
