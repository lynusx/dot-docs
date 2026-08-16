---
title: AnimatedWidget
slug: AnimatedWidget-class
---

在给定的 [Listenable] 值发生变化时重建的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=LKKgYpC-EPQ}

[AnimatedWidget] 最常与 [Animation] 对象搭配使用（[Animation] 属于 [Listenable]），但它可以配合任何 [Listenable] 使用，包括 [ChangeNotifier] 和 [ValueNotifier]。

[AnimatedWidget] 最适合用在原本无状态的组件上。要使用 [AnimatedWidget]，需要对它进行子类化并实现 build 函数。

{@tool dartpad}
以下代码定义了一个名为 `Spinner` 的组件，用于持续旋转一个绿色方块。它由 [AnimatedWidget] 构建而成。

** See code in examples/api/lib/widgets/transitions/animated_widget.0.dart **
{@end-tool}

对于涉及额外状态的更复杂场景，可以考虑使用 [AnimatedBuilder] 或 [ListenableBuilder]。

## 与 [ImplicitlyAnimatedWidget] 的关系

[AnimatedWidget]（及其子类）需要传入一个显式的 [Listenable] 参数，该参数通常是由 [AnimationController] 派生出的 [Animation]。在大多数情况下，该 [AnimationController] 的生命周期都必须由开发者手动管理。与之相对，[ImplicitlyAnimatedWidget]（及其子类）会自动管理各自内部的 [AnimationController]，因此这些类更易用，开发者无需提供外部的 [Animation]。如果你只需要为动画设置一个目标值并配置其时长/曲线，可以考虑使用（[ImplicitlyAnimatedWidget] 的子类），而不是（本类的子类）。

## 常见的动画组件

框架内置了大量动画组件，它们通常命名为 `FooTransition`，其中 `Foo` 是对应非动画版本组件的名称。本类的子类不应与 [ImplicitlyAnimatedWidget]（见上文）的子类混淆，后者通常命名为 `AnimatedFoo`。常用的动画组件包括：

- [ListenableBuilder]：采用 builder 模式，适用于复杂的 [Listenable] 使用场景。
- [AnimatedBuilder]：采用 builder 模式，适用于复杂的 [Animation] 使用场景。
- [AlignTransition]：[Align] 的动画版本。
- [DecoratedBoxTransition]：[DecoratedBox] 的动画版本。
- [DefaultTextStyleTransition]：[DefaultTextStyle] 的动画版本。
- [PositionedTransition]：[Positioned] 的动画版本。
- [RelativePositionedTransition]：[Positioned] 的动画版本。
- [RotationTransition]：对组件旋转做动画。
- [ScaleTransition]：对组件缩放做动画。
- [SizeTransition]：对自身尺寸做动画。
- [SlideTransition]：对组件相对于其正常位置的位移做动画。
- [FadeTransition]：[Opacity] 的动画版本。
- [AnimatedModalBarrier]：[ModalBarrier] 的动画版本。

## 构造函数

### new

```dart
const AnimatedWidget({Key? key, required Listenable listenable})
```

创建一个在给定 listenable 变化时重建的组件。

[listenable] 参数为必填。

## 实例属性

### listenable

该组件正在监听的 [Listenable]。

通常是 [Animation] 或 [ChangeNotifier]。

## 实例方法

### build

```dart
Widget build(BuildContext context)
```

重写此方法以构建依赖于 listenable 状态（例如动画当前值）的组件。

### createState

```dart
State<AnimatedWidget> createState()
```

override
子类通常不需要重写此方法。
