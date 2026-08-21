---
title: FloatingActionButtonAnimator
slug: FloatingActionButtonAnimator-class
---

用于在不同 [FloatingActionButtonLocation] 之间移动 [FloatingActionButton] 的动画提供者。

[Scaffold] 使用 [Scaffold.floatingActionButtonAnimator] 来定义：

- 作为过渡动画一部分，[FloatingActionButton] 在旧、新 [FloatingActionButtonLocation] 之间的 [Offset]。
- 过渡期间用于缩放 [FloatingActionButton] 的 [Animation]。
- 过渡期间用于旋转 [FloatingActionButton] 的 [Animation]。
- 动画被中断时，新动画应从何处开始。

另请参阅：

- [FloatingActionButton]，通常显示在应用右下角的圆形按钮。
- [FloatingActionButtonLocation]，[Scaffold] 用它来在其布局中放置 [Scaffold.floatingActionButton]。

## 构造函数

### new

```dart
const FloatingActionButtonAnimator()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可用于 const 表达式。

## 静态属性

### noAnimation

创建一个 [FloatingActionButtonAnimator] 实例，当 [FloatingActionButtonLocation] 显示或隐藏、以及在不同 [FloatingActionButtonLocation] 之间过渡时，[FloatingActionButton] 都不会播放进入和退出动画。

<callout-box>

此示例展示了如何在 [Scaffold.floatingActionButtonAnimator] 中使用 [FloatingActionButtonAnimator.noAnimation] 来覆盖 [FloatingActionButton] 的进入和退出动画。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.floating_action_button_animator.0.dart#body}

</callout-box>

### scaling

通过先缩小后放大的方式，将 [FloatingActionButton] 移动到新的 [FloatingActionButtonLocation]。

该动画器会将 [FloatingActionButton] 缩小直至消失，然后在其新的 [FloatingActionButtonLocation] 处放大回原始尺寸。

这是 [FloatingActionButton] 的默认移动动画。

## 实例方法

### getAnimationRestart

```dart
double getAnimationRestart(double previousValue)
```

获取动画被中断后，重新开始播放移动动画时应使用的进度值。

[previousValue] 是动画被中断之前的值。

动画的重启会影响移动动画的所有三个部分：偏移动画、缩放动画和旋转动画。

如果 [Scaffold] 在两个先前的 [FloatingActionButtonLocation] 之间仍在播放过渡动画时被赋予新的 [FloatingActionButtonLocation]，就会触发中断。

一个合理的默认值通常是 0.0，这相当于无论动画原来处于什么状态，都从头开始重新播放动画。

### getOffset

```dart
Offset getOffset({
  required Offset begin,
  required Offset end,
  required double progress,
})
```

根据 [progress]，获取 [FloatingActionButton] 相对于 [Scaffold] 原点的位置。

[begin] 是先前 [FloatingActionButtonLocation] 提供的 [Offset]。

[end] 是新的 [FloatingActionButtonLocation] 提供的 [Offset]。

[progress] 是过渡动画的当前进度。当 [progress] 为 0.0 时，返回的 [Offset] 应等于 [begin]；当 [progress] 为 1.0 时，返回的 [Offset] 应等于 [end]。

### getRotationAnimation

```dart
Animation<double> getRotationAnimation({
  required Animation<double> parent,
})
```

为 [Scaffold.floatingActionButton] 的旋转设置动画。

该动画的起始值和结束值都应为 0.0 或 1.0。

动画值表示整圆的比例，0.0 和 1.0 对应 0 度和 360 度，0.5 则对应 180 度。

例如，要创建一个使 [FloatingActionButton] 旋转整整一圈的动画：

```dart
@override
Animation<double> getRotationAnimation({required Animation<double> parent}) {
  return Tween<double>(begin: 0.0, end: 1.0).animate(parent);
}
```

### getScaleAnimation

```dart
Animation<double> getScaleAnimation({
  required Animation<double> parent,
})
```

为 [FloatingActionButton] 的缩放设置动画。

该动画的起始值和结束值都应为 1.0。

例如，要创建一个先线性缩小再放大的动画，可以将两段互相交叉的动画拼接起来：

```dart
  @override
  Animation<double> getScaleAnimation({required Animation<double> parent}) {
    // 两段动画会在值为 0 处交叉，随后跟随另一段动画返回到 1.0。
    return TrainHoppingAnimation(
      Tween<double>(begin: 1.0, end: -1.0).animate(parent),
      Tween<double>(begin: -1.0, end: 1.0).animate(parent),
    );
  }
```
