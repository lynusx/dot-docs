---
title: ImplicitlyAnimatedWidgetState
slug: ImplicitlyAnimatedWidgetState-class
---

带隐式动画的组件的 `State` 基类。

[ImplicitlyAnimatedWidgetState] 要求子类自行响应动画。如果你希望在动画变化时自动调用 `setState()`，请使用 [AnimatedWidgetBaseState]。

子类选择要执行动画的属性由 [Tween] 实例表示。子类必须实现 [forEachTween] 方法，以便 [ImplicitlyAnimatedWidgetState] 遍历该组件的字段并对其执行动画。

## 实例属性

### animation

无 setter
驱动此组件隐式动画的动画对象。

### controller

驱动此组件隐式动画的动画控制器。

## 实例方法

### didUpdateTweens

```dart
void didUpdateTweens()
```

供子类使用的可选钩子，会在所有 tween 都通过 [forEachTween] 更新后运行。

任何依赖于 [forEachTween] 所创建 tween 的属性都应在 [didUpdateTweens] 内更新，而不是在 [forEachTween] 内更新。

这个方法会在以下两种情况下都被调用：

1. 在 tween 被 _初次_ 构造之后（通过传给 [forEachTween] 的 [TweenVisitor] 的 `constructor` 参数）。在这种情况下，tween 很可能只包含 [Tween.begin] 值，而没有 [Tween.end]。

2. 当 state 的 [widget] 被更新，并且 [forEachTween] 遍历到的一个或多个 tween 所指定的目标值与该组件的当前值不同，从而表明 [animation] 应该运行时。在这种情况下，每个 tween 的 [Tween.begin] 值会是该 tween 针对当前 [animation] 求值的结果，而每个 tween 的 [Tween.end] 值则会是目标值。

### forEachTween

```dart
void forEachTween(TweenVisitor<dynamic> visitor)
```

用指定的 `visitor` 函数遍历此 state 所控制的每个 tween。

### 子类的职责

要执行动画的属性由 state 中的 [Tween] 成员变量表示。对于每一个这样的 tween，[forEachTween] 的实现应当以适当的参数调用 `visitor`，并将结果重新存回该成员变量。`visitor` 的参数如下：

{@macro flutter.widgets.TweenVisitor.arguments}

### 此方法何时会被调用

[forEachTween] 会在 [initState] 期间被首次调用。此时预期 visitor 的 `tween` 参数会被设为 null，从而使 visitor 调用其 `constructor` 参数来首次构造该 tween。所得到的 tween 的 `begin` 值会被设为目标值，`end` 值会被设为 null。此时动画不会启动。

当此 state 的 [widget] 被更新时（从而触发 [didUpdateWidget] 方法被调用），[forEachTween] 会再次被调用，以检查目标值是否发生了变化。如果目标值发生了变化，表明 [animation] 应该启动，那么 visitor 会相应地更新该 tween 的 `start` 和 `end` 值，动画随之启动。

### 其他成员变量

包含基于 [forEachTween] 所创建 tween 的属性的子类，应重写 [didUpdateTweens] 来更新这些属性。依赖属性不应在 [forEachTween] 内更新。

{@tool snippet}

以下示例实现了一个隐式动画组件的 `State`。每当 `widget.targetColor` 发生变化时，该组件就会在颜色之间执行动画。

```dart
class MyWidgetState extends AnimatedWidgetBaseState<MyWidget> {
  ColorTween? _colorTween;

  @override
  Widget build(BuildContext context) {
    return Text(
      'Hello World',
      // 在任意给定时刻计算文本颜色的值。
      style: TextStyle(color: _colorTween?.evaluate(animation)),
    );
  }

  @override
  void forEachTween(TweenVisitor<dynamic> visitor) {
    // 使用提供的 visitor 函数更新 tween。
    _colorTween = visitor(
      // 最新的 tween 值，可以为 `null`。
      _colorTween,
      // 我们正在动画过渡到的目标颜色值。
      widget.targetColor,
      // 一个接受颜色值并返回从该值开始的 tween 的函数。
      (dynamic value) => ColorTween(begin: value as Color?),
    ) as ColorTween?;

    // 我们可以通过多次使用 visitor 来拥有多个 tween。
  }
}
```

{@end-tool}
