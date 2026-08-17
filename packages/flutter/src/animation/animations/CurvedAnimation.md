---
title: CurvedAnimation
slug: CurvedAnimation-class
---

将曲线应用于另一个动画的动画。

当需要将非线性 [Curve] 应用于动画对象时，[CurvedAnimation] 十分有用，尤其是在需要动画正向和反向运行时使用不同曲线的情况下。

根据给定曲线的不同，[CurvedAnimation] 的输出范围可能比其输入范围更宽。例如，像 [Curves.elasticIn] 这样的弹性曲线会明显超出或不及 0.0 到 1.0 的默认范围。

如果想将 [Curve] 应用于 [Tween]，请考虑使用 [CurveTween]。

不再需要 [CurvedAnimation] 时应将其释放，以清理它可能添加的所有监听器。释放父动画（通常是 [AnimationController]）也会一并清理此对象。不要在 `build` 方法内创建 [CurvedAnimation]，因为这会导致每次重建时都泄漏已添加的监听器。如果不需要 [reverseCurve]，则优先使用 `parent.drive(CurveTween(curve: curve))`，它无需单独释放。

{@tool snippet}

下面的代码片段展示了如何将曲线应用于由 [AnimationController] `controller` 生成的线性动画。

```dart
final Animation<double> animation = CurvedAnimation(
  parent: controller,
  curve: Curves.ease,
);
```

{@end-tool}
{@tool snippet}

第二个代码片段展示了如何在正向和反向使用不同的曲线。这无法通过 [CurveTween] 实现（因为 [Tween] 在应用时并不知道动画的方向）。

```dart
final Animation<double> animation = CurvedAnimation(
  parent: controller,
  curve: Curves.easeIn,
  reverseCurve: Curves.easeOut,
);
```

{@end-tool}

默认情况下，[reverseCurve] 与正向的 [curve] 相同。

另请参阅：

- [CurveTween]，可用另一种方式表达上面的第一个示例。
- [AnimationController]，其中有创建和释放 [AnimationController] 的示例。
- [Curve.flipped] 和 [FlippedCurve]，可提供 [Curve] 的反向效果。

## 构造函数

### new

```dart
CurvedAnimation({
  required Animation<double> parent,
  required Curve curve,
  Curve? reverseCurve,
})
```

创建一个曲线动画。

## 实例属性

### curve

正向使用的曲线。

### isDisposed

如果此 CurvedAnimation 已被释放，则为 true。

### parent

重写
此动画应用曲线的目标动画。

### reverseCurve

反向使用的曲线。

如果父动画在到达 [AnimationStatus.completed] 或 [AnimationStatus.dismissed] 状态之前就改变了方向，[CurvedAnimation] 会保持在同一条曲线上（只是方向相反），以避免视觉上的不连续。

由于 [CurvedAnimation] 可能会向其父动画添加监听器，因此必须只创建一次（例如在 [State.initState] 中），并在 [State.dispose] 中释放。不要在每次构建时都重新创建它，否则会导致每次重建时都泄漏已添加的监听器。如果不需要 [reverseCurve]，则优先使用 `parent.drive(CurveTween(curve: curve))`，它无需单独释放。

如果此字段为 null，则正向和反向都使用 [curve]。

## 实例方法

### dispose

```dart
void dispose()
```

清理此 CurvedAnimation 添加的所有监听器。
