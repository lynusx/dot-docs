---
title: ImplicitlyAnimatedWidget
slug: ImplicitlyAnimatedWidget-class
---

一个用于构建能对其自身属性变化执行动画的组件的抽象类。

此类型的组件在首次添加到组件树中时不会执行动画。相反，当它们以不同的值被重建时，会通过在指定的 [duration] 内对这些 _变化_ 执行动画来响应。

具体哪些属性会执行动画由子类决定。子类的 [State] 必须继承 [ImplicitlyAnimatedWidgetState]，并提供一种遍历相关字段以对其执行动画的方式。

## 与 [AnimatedWidget] 的关系

[ImplicitlyAnimatedWidget]（及其子类）会在自身属性发生变化时自动对变化执行动画。为此，它们会创建并管理自己内部的 [AnimationController] 来驱动动画。虽然这些组件用起来很简单，不需要你手动管理 [AnimationController] 的生命周期，但也存在一定的局限：除了被动画属性的目标值以外，开发者只能为动画选择一个 [duration] 和 [curve]。如果你需要对动画有更多控制（例如想在动画进行到中途时停止它），可以考虑使用 [AnimatedWidget] 或其子类之一。这些组件接受一个 [Animation] 作为参数来驱动动画。这让开发者能完全控制动画，但代价是必须手动管理底层的 [AnimationController]。

## 常见的隐式动画组件

框架自带了不少隐式动画组件。它们通常命名为 `AnimatedFoo`，其中 `Foo` 是该组件非动画版本的名称。常用的隐式动画组件包括：

- [TweenAnimationBuilder]，对由 [Tween] 表示的任意属性执行动画，过渡到指定的目标值。
- [AnimatedAlign]，是 [Align] 的隐式动画版本。
- [AnimatedContainer]，是 [Container] 的隐式动画版本。
- [AnimatedDefaultTextStyle]，是 [DefaultTextStyle] 的隐式动画版本。
- [AnimatedScale]，是 [Transform.scale] 的隐式动画版本。
- [AnimatedRotation]，是 [Transform.rotate] 的隐式动画版本。
- [AnimatedSlide]，以隐式方式对组件相对于其正常位置的位置执行动画。
- [AnimatedOpacity]，是 [Opacity] 的隐式动画版本。
- [AnimatedPadding]，是 [Padding] 的隐式动画版本。
- [AnimatedPhysicalModel]，是 [PhysicalModel] 的隐式动画版本。
- [AnimatedPositioned]，是 [Positioned] 的隐式动画版本。
- [AnimatedPositionedDirectional]，是 [PositionedDirectional] 的隐式动画版本。
- [AnimatedTheme]，是 [Theme] 的隐式动画版本。
- [AnimatedCrossFade]，在两个给定的子组件之间交叉淡出淡入，并在它们的大小之间执行动画。
- [AnimatedSize]，在给定的时长内自动过渡其大小。
- [AnimatedSwitcher]，从一个组件淡出淡入到另一个组件。

## 构造函数

### new

```dart
const ImplicitlyAnimatedWidget({
  Key? key,
  Curve curve = Curves.linear,
  required Duration duration,
  VoidCallback? onEnd,
})
```

为子类初始化字段。

## 实例属性

### curve

对该容器的参数执行动画时所应用的曲线。

### duration

对该容器的参数执行动画所持续的时长。

### onEnd

每次动画完成时调用。

这在当前动画结束时触发额外操作（例如另一个动画）时很有用。
