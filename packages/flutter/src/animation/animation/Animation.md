---
title: Animation
slug: Animation-class
---

一个可能随时间变化的值，可以正向或反向移动。

一个动画拥有一个 [value]（类型为 [T]）和一个 [status]。该值在概念上位于某条路径上，而状态则表示该值当前沿路径移动的方式：正向、反向，或停止在终点或起点。这条路径可能会自我折返（例如动画使用了带回弹效果的曲线），因此即使动画在概念上正朝前推进，其值也未必单调变化。

动画的使用者可以通过 [addListener] 和 [addStatusListener] 监听值或状态的变化。监听器回调会在渲染管线的“动画”阶段被调用，即重建组件之前。

动画可以随时间自行正向或反向移动（比如用户点触按钮后，按钮的不透明度在固定时长内渐隐）；也可以由用户驱动（比如用户可以来回拖动滑块的位置）；还可以两者兼具（比如释放后会自动归位的开关，或响应拖动和快滑手势的 [Dismissible]）。这种行为通常通过对底层某个 [AnimationController] 调用方法来控制。当动画正在运行时，它通常由一个 [Ticker] 驱动，在每一帧都进行更新。

## 使用动画

对于简单的动画效果，可以考虑使用 [ImplicitlyAnimatedWidget] 的某个子类，例如 [AnimatedScale]、[AnimatedOpacity] 等。如果一个 [ImplicitlyAnimatedWidget] 就已经足够，就不需要再直接使用 [Animation] 或本节讨论的其他类。

否则，动画通常起始于一个 [AnimationController]（它本身就是一个 [Animation<double>]），该控制器由实现了 [TickerProvider] 的 [State] 创建。之后可以通过例如 [Tween] 或 [CurvedAnimation] 等方式，从这个动画派生出更多动画。这些动画既可以用来配置某个 [AnimatedWidget]（使用其众多子类之一，如 [FadeTransition]），也可以直接使用它们的值。

例如，[AnimationController] 可以表示动画从 0.0 到 1.0 的抽象进度；然后 [CurvedAnimation] 可以为其应用一条缓动曲线；接着分别应用 [SizeTween] 和 [ColorTween]，生成 [Animation<Size>] 和 [Animation<Color>]，用于控制某个组件在动画推进过程中收缩并变换颜色。

## 性能考量

由于 [Animation] 在动画推进过程中始终保持同一个实例，这为编排复杂动画的 [StatefulWidget] 提供了一种便捷的方式，可以把动画进度传达给它的各个子组件。建议让组件树中较高层级的组件把 [Animation] 本身、而不是它的值传给较低层级的组件，这样即便动画正在运行，也能避免高层组件在每一帧都重建。如果叶子组件同样忽略 [value]，而是把整个 [Animation] 对象传给渲染对象（就像 [FadeTransition] 所做的那样），它们也有可能避免重建乃至重新布局，这样动画每一帧唯一需要做的工作就只是重绘。

另请参阅：

- [ImplicitlyAnimatedWidget] 及其子类，无需手动使用 [Animation]、[AnimationController]，甚至 [State]，即可提供动画效果。
- [AnimationController]，一种可以正向或反向运行、停止，或设置为特定值的动画。
- [Tween]，可用于将 [Animation<double>] 转换为其他类型的 [Animation]。
- [AnimatedWidget] 及其子类，提供可由 [Animation] 控制的动画效果。

## 构造函数

### new

```dart
const Animation()
```

抽象的 const 构造函数。该构造函数使子类可以提供 const 构造函数，从而能在 const 表达式中使用。

### fromValueListenable

```dart
Animation.fromValueListenable(
  ValueListenable<T> listenable, {
  ValueListenableTransformer<T>? transformer,
})
```

根据一个 [ValueListenable] 创建一个新的动画。

返回的动画的动画状态始终为 [AnimationStatus.forward]。传入的 listenable 的值可以选择性地通过 [transformer] 函数进行转换。

{@tool snippet}

该构造函数可用于将 [ValueListenableBuilder] 组件替换为相应的动画组件，例如 [FadeTransition]。

修改前：

```dart
Widget build(BuildContext context) {
  return ValueListenableBuilder<double>(
    valueListenable: _scrollPosition,
    builder: (BuildContext context, double value, Widget? child) {
      final double opacity = (value / 1000).clamp(0, 1);
      return Opacity(opacity: opacity, child: child);
    },
    child: const ColoredBox(
      color: Colors.red,
      child: Text('Hello, Animation'),
    ),
  );
}
```

{@end-tool}
{@tool snippet}

修改后：

```dart
Widget build2(BuildContext context) {
  return FadeTransition(
    opacity: Animation<double>.fromValueListenable(_scrollPosition, transformer: (double value) {
      return (value / 1000).clamp(0, 1);
    }),
    child: const ColoredBox(
      color: Colors.red,
      child: Text('Hello, Animation'),
    ),
  );
}
```

{@end-tool}

## 实例属性

### isAnimating

no setter
该动画当前是否正在朝任一方向运行。

默认情况下，此值等于 `status.isAnimating`，但 [AnimationController] 重写了这个方法，使其结果取决于该控制器当前是否正在活跃地计时（ticking）。

### isCompleted

no setter
该动画当前是否停止在终点。

### isDismissed

no setter
该动画当前是否停止在起点。

### isForwardOrCompleted

no setter
{@macro flutter.animation.AnimationStatus.isForwardOrCompleted}

### status

no setter
该动画的当前状态。

### value

override
no setter
该动画的当前值。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

override
每当动画的值发生变化时，调用该监听器。

可以使用 [removeListener] 移除监听器。

### addStatusListener

```dart
void addStatusListener(AnimationStatusListener listener)
```

每当动画的状态发生变化时，调用该监听器。

可以使用 [removeStatusListener] 移除监听器。

### drive

```dart
Animation<U> drive(Animatable<U> child)
```

将一个 [Tween]（或 [CurveTween]）链接到此 [Animation]。

此方法仅对 `Animation<double>` 实例有效（即 `T` 为 `double` 时）。这意味着，例如它可以在 [AnimationController] 对象，以及 [CurvedAnimation]、[ProxyAnimation]、[ReverseAnimation]、[TrainHoppingAnimation] 等对象上调用。

此方法返回一个 [Animation]，其类型与方法参数（`child`）相同，为 `U`；该 [Animation] 的值是通过将给定的 [Tween] 应用于此 [Animation] 的值而得到的。

{@tool snippet}

给定一个 [AnimationController] `_controller`，下面的代码创建了一个 `Animation<Alignment>`，随着控制器从 0.0 变化到 1.0，它会从左上角摆动到右上角：

```dart
Animation<Alignment> alignment1 = _controller.drive(
  AlignmentTween(
    begin: Alignment.topLeft,
    end: Alignment.topRight,
  ),
);
```

{@end-tool}
{@tool snippet}

然后可以在组件的 build 方法中使用 `alignment1.value`，例如借助 [Align] 组件来定位子组件，使子组件的位置随时间从左上角逐渐移动到右上角。

对这类曲线添加缓动效果是很常见的做法，例如让过渡在开始时更慢、在结束时更快。下面的代码片段展示了一种方式，把前面示例中的对齐补间动画链接到一条缓动曲线（此处为 [Curves.easeIn]）上。在这个例子中，由于该补间动画的参数都不会变化，因此把它创建为一个可复用的变量，放在别处定义。

```dart
final Animatable<Alignment> tween = AlignmentTween(begin: Alignment.topLeft, end: Alignment.topRight)
  .chain(CurveTween(curve: Curves.easeIn));
// ...
final Animation<Alignment> alignment2 = _controller.drive(tween);
```

{@end-tool}
{@tool snippet}

下面的代码与之完全等价，当补间动画是内联创建时，这种写法通常更清晰，适用于补间动画的值依赖于其他变量的情况：

```dart
Animation<Alignment> alignment3 = _controller
  .drive(CurveTween(curve: Curves.easeIn))
  .drive(AlignmentTween(
    begin: Alignment.topLeft,
    end: Alignment.topRight,
  ));
```

{@end-tool}
{@tool snippet}

此方法可以与通过 [Animatable.fromCallback] 创建的 [Animatable] 搭配使用，以借助回调函数来转换动画。这对于实现没有明确起点或终点的动画很有用。下面的示例把当前的滚动位置转换成一个在红色数值区间循环变化的颜色。

```dart
Animation<Color> color = Animation<double>.fromValueListenable(_scrollPosition)
  .drive(Animatable<Color>.fromCallback((double value) {
    return Color.fromRGBO(value.round() % 255, 0, 0, 1);
  }));
```

{@end-tool}

另请参阅：

- [Animatable.animate]，作用相同。
- [AnimationController]，通常用于驱动动画。
- [CurvedAnimation]，是应用缓动曲线的另一种方式，可替代 [CurveTween]，并且支持为正向和反向分别指定不同的曲线。
- [Animatable.fromCallback]，允许通过任意转换函数创建一个 [Animatable]。

### removeListener

```dart
void removeListener(VoidCallback listener)
```

override
停止在动画值发生变化时调用该监听器。

如果 `listener` 当前并未注册为监听器，此方法不会执行任何操作。

可以使用 [addListener] 添加监听器。

### removeStatusListener

```dart
void removeStatusListener(AnimationStatusListener listener)
```

停止在动画状态发生变化时调用该监听器。

如果 `listener` 当前并未注册为状态监听器，此方法不会执行任何操作。

可以使用 [addStatusListener] 添加监听器。

### toStringDetails

```dart
String toStringDetails()
```

提供一个描述该对象状态的字符串，但不包含该对象自身的信息。

[Animation.toString] 使用此函数，以便 [Animation] 的子类可以提供额外的细节信息，同时确保所有 [Animation] 子类的 [toString] 风格保持一致。

此函数的结果中包含一个图标，用于描述该 [Animation] 对象的状态：

- “&#x25B6;”：[AnimationStatus.forward]（[value] 递增）
- “&#x25C0;”：[AnimationStatus.reverse]（[value] 递减）
- “&#x23ED;”：[AnimationStatus.completed]（[value] == 1.0）
- “&#x23EE;”：[AnimationStatus.dismissed]（[value] == 0.0）
</content>
