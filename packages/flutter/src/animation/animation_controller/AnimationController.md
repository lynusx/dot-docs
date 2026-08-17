---
title: AnimationController
slug: AnimationController-class
---

动画的控制器。

此类可让你执行以下任务：

- 让动画 [forward]（正向播放）或 [reverse]（反向播放），或 [stop]（停止）动画。
- 将动画设置为某个特定的 [value]。
- 定义动画的 [upperBound]（上限值）和 [lowerBound]（下限值）。
- 使用物理模拟创建 [fling]（快速滑动）动画效果。

默认情况下，[AnimationController] 会在给定的时长内线性生成介于 0.0 到 1.0 之间的值。

当动画正在活跃运行时，每当运行应用的设备准备好显示新的一帧（通常这个频率约为每秒 60 到 120 个值），动画控制器就会生成一个新值。如果动画控制器通过 [TickerProvider] 与某个 [State] 相关联，那么当该 [State] 的子树按 [TickerMode] 的定义被禁用时，控制器的更新会被静默；此时时间仍会继续流逝，[forward] 和 [stop] 等方法仍可被调用并会改变值，但控制器不会自行生成新值。

## Ticker 提供者

[AnimationController] 需要一个 [TickerProvider]，通过构造函数上的 `vsync` 参数来配置。构造函数会使用该 [TickerProvider] 创建一个 [Ticker]，[AnimationController] 借助它来推进所控制的动画。

关于如何获取 Ticker 提供者的建议，请参阅 [TickerProvider]。通常情况下，相关的 [State] 在应用了合适的混入（如 [SingleTickerProviderStateMixin]）之后即可充当 Ticker 提供者，使该 [State] 子类实现 [TickerProvider]。

## 生命周期

不再需要 [AnimationController] 时应对其调用 [dispose]。这样可以降低发生资源泄漏的可能性。当与 [StatefulWidget] 一起使用时，通常会在 [State.initState] 方法中创建 [AnimationController]，然后在 [State.dispose] 方法中将其释放。

## 在 [AnimationController] 中使用 [Future]

用于启动动画的方法会返回一个 [TickerFuture] 对象，该对象会在动画成功完成时结束（complete），并且永远不会抛出错误；如果动画被取消，该 Future 将永远不会结束。此对象还具有一个 [TickerFuture.orCancel] 属性，它返回一个 Future：该 Future 在动画成功完成时结束，在动画被中止时则以错误结束。

利用这一点，可以编写出如下面 `fadeOutAndUpdateState` 方法这样的代码。

{@tool snippet}

下面是一个有状态的 `Foo` 组件。它的 [State] 使用 [SingleTickerProviderStateMixin] 实现所需的 [TickerProvider]，在 [State.initState] 方法中创建控制器，并在 [State.dispose] 方法中将其释放。控制器的时长根据 `Foo` 组件中的一个属性配置；当该属性发生变化时，使用 [State.didUpdateWidget] 方法来更新控制器。

```dart
class Foo extends StatefulWidget {
  const Foo({ super.key, required this.duration });

  final Duration duration;

  @override
  State<Foo> createState() => _FooState();
}

class _FooState extends State<Foo> with SingleTickerProviderStateMixin {
  late AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this, // 即 SingleTickerProviderStateMixin
      duration: widget.duration,
    );
  }

  @override
  void didUpdateWidget(Foo oldWidget) {
    super.didUpdateWidget(oldWidget);
    _controller.duration = widget.duration;
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Container(); // ...
  }
}
```

{@end-tool}
{@tool snippet}

下面的方法（用于某个 [State] 子类）使用 Dart 中等待 [Future] 对象的异步语法来驱动两个动画控制器：

```dart
Future<void> fadeOutAndUpdateState() async {
  try {
    await fadeAnimationController.forward().orCancel;
    await sizeAnimationController.forward().orCancel;
    setState(() {
      dismissed = true;
    });
  } on TickerCanceled {
    // 动画被取消了，可能是因为我们已被释放（disposed）
  }
}
```

{@end-tool}

上面代码的前提假设是，这些动画控制器会在 [State] 子类重写的 [State.dispose] 方法中被释放。由于释放控制器会取消动画（抛出 [TickerCanceled] 异常），因此这里的代码在每一步都无需验证 [State.mounted] 是否仍为 true。（同样，这里假设控制器是按照上一节所述，在 [State.initState] 中创建、在 [State.dispose] 中释放的。）

{@tool dartpad}
此示例展示了如何使用 [AnimationController] 和 [SlideTransition] 创建一个类似老式弹球机或汽车里程表上的动态数字效果。新的数字值从下方滑入到位，旧的数字值则向上滑出视野。如果在控制器已经处于动画过程中发生了点击，会缩短控制器的 [AnimationController.duration]，以避免画面表现滞后。

** 代码见 examples/api/lib/animation/animation_controller/animated_digit.0.dart **
{@end-tool}

另请参阅：

- [Tween]，将 [AnimationController] 转换为其他类型取值范围的基类。

## 构造函数

### new

```dart
AnimationController({
  double? value,
  Duration? duration,
  Duration? reverseDuration,
  String? debugLabel,
  double lowerBound = 0.0,
  double upperBound = 1.0,
  AnimationBehavior animationBehavior = AnimationBehavior.normal,
  required TickerProvider vsync,
})
```

创建一个动画控制器。

- `value` 是动画的初始值。若未指定，默认为下限值。

- [duration] 是此动画应持续的时长。

- [debugLabel] 是一个字符串，用于在调试时帮助识别此动画（由 [toString] 使用）。

- [lowerBound] 是此动画可取得的最小值，也是此动画被判定为已解除（dismissed）时的值。

- [upperBound] 是此动画可取得的最大值，也是此动画被判定为已完成（completed）时的值。

- `vsync` 是当前上下文所需的 [TickerProvider]，为必填参数，可通过调用 [resync] 更改。关于如何获取 Ticker 提供者的建议，请参阅 [TickerProvider]。

### unbounded

```dart
AnimationController.unbounded({
  double value = 0.0,
  Duration? duration,
  Duration? reverseDuration,
  String? debugLabel,
  required TickerProvider vsync,
  AnimationBehavior animationBehavior = AnimationBehavior.preserve,
})
```

创建一个值没有上限或下限的动画控制器。

- [value] 是动画的初始值。

- [duration] 是此动画应持续的时长。

- [debugLabel] 是一个字符串，用于在调试时帮助识别此动画（由 [toString] 使用）。

- `vsync` 是当前上下文所需的 [TickerProvider]，为必填参数，可通过调用 [resync] 更改。关于如何获取 Ticker 提供者的建议，请参阅 [TickerProvider]。

此构造函数最适用于将通过物理模拟驱动的动画，尤其是在该物理模拟没有预先确定边界的情况下。

## 实例属性

### animationBehavior

当 [AccessibilityFeatures.disableAnimations] 为 true 时，此控制器的行为方式。

对于 [AnimationController.new] 构造函数，默认为 [AnimationBehavior.normal]；对于 [AnimationController.unbounded] 构造函数，默认为 [AnimationBehavior.preserve]。

### debugLabel

用于 [toString] 输出中的标签。旨在帮助在调试输出中识别动画控制器实例。

### duration

此动画应持续的时长。

如果指定了 [reverseDuration]，那么 [duration] 只会在 [forward]（正向播放）时使用；否则，它会指定两个方向上的时长。

### isAnimating

重写
无设置器
此动画当前是否正在正向或反向播放。

这与它是否正在活跃地打点（ticking）是两回事。动画控制器的 Ticker 可能会被静音，此时即便时间仍在继续流逝，动画控制器的回调也不会再触发。参见 [Ticker.muted] 和 [TickerMode]。

如果动画已被停止（例如通过 [stop] 或设置一个新的 [value]），[isAnimating] 将返回 `false`，但 [status] 不会随之改变，因此 [AnimationStatus.isAnimating] 的值可能仍为 `true`。

### lastElapsedDuration

无设置器
自动画开始到最近一次动画打点之间经过的时间。

如果控制器当前未在动画中，则最近经过时长为 null。

### lowerBound

此动画被判定为已解除（dismissed）时的值。

### reverseDuration

此动画在 [reverse]（反向播放）时应持续的时长。

如果未指定 [reverseDuration] 或将其设置为 null，则使用 [duration] 的值。

### upperBound

此动画被判定为已完成（completed）时的值。

### value

重写
无设置器
此动画的当前值。

设置此值会通知所有监听器该值已发生变化。

如果控制器当前正在运行，设置此值还会停止控制器；如果发生这种情况，还会通知所有状态监听器。

### value

停止动画控制器，并设置动画的当前值。

新值会被限制（clamp）在 [lowerBound] 和 [upperBound] 所设定的范围内。

即使该值未发生变化，值监听器也会收到通知。如果动画此前正在播放，状态监听器也会收到通知。

{@template flutter.animation.AnimationController.ticker_canceled}
最近一次返回的 [TickerFuture]（如果有的话）会被标记为已取消，这意味着该 Future 永远不会结束，其派生的 [TickerFuture.orCancel] Future 会以 [TickerCanceled] 错误结束。
{@endtemplate}

另请参阅：

- [reset]，等效于将 [value] 设置为 [lowerBound]。
- [stop]，中止动画而不改变其值或状态，除了使 [TickerFuture] 完成或取消之外不会分发任何其他通知。
- [forward]、[reverse]、[animateTo]、[animateWith]、[animateBackWith]、[fling] 和 [repeat]，用于启动动画控制器。

### velocity

无设置器
[value] 每秒的变化速率。

如果 [isAnimating] 为 false，则 [value] 不会变化，变化速率为零。

### view

无设置器
为此动画控制器返回一个 [Animation<double>]，这样就可以传递指向该对象的指针，而不允许该指针的使用者修改 [AnimationController] 的状态。

## 实例方法

### animateBack

```dart
TickerFuture animateBack(
  double target, {
  Duration? duration,
  Curve curve = Curves.linear,
})
```

将动画从当前值驱动到给定目标值，"反向"进行。

返回一个 [TickerFuture]，它会在动画完成时结束。

{@macro flutter.animation.AnimationController.ticker_canceled}

在动画过程中，无论 `target` 是否小于 [value]，[status] 都会报告为 [AnimationStatus.reverse]。动画结束、`target` 被到达时，[status] 会报告为 [AnimationStatus.dismissed]。

如果 `target` 参数与动画当前的 [value] 相同，则不会执行动画，返回的 [TickerFuture] 会已经处于结束状态。

### animateBackWith

```dart
TickerFuture animateBackWith(Simulation simulation)
```

根据给定的模拟驱动动画，[status] 为 [AnimationStatus.reverse]。

{@macro flutter.animation.AnimationController.animateWith}

在整个模拟持续期间，[status] 始终为 [AnimationStatus.reverse]。

另请参阅：

- [animateWith]，与此方法类似，但状态始终为 [AnimationStatus.forward]。

### animateTo

```dart
TickerFuture animateTo(
  double target, {
  Duration? duration,
  Curve curve = Curves.linear,
})
```

将动画从当前值驱动到给定目标值，"正向"进行。

返回一个 [TickerFuture]，它会在动画完成时结束。

{@macro flutter.animation.AnimationController.ticker_canceled}

在动画过程中，无论 `target` 是否大于 [value]，[status] 都会报告为 [AnimationStatus.forward]。动画结束、`target` 被到达时，[status] 会报告为 [AnimationStatus.completed]。

如果 `target` 参数与动画当前的 [value] 相同，则不会执行动画，返回的 [TickerFuture] 会已经处于结束状态。

### animateWith

```dart
TickerFuture animateWith(Simulation simulation)
```

根据给定的模拟驱动动画。

{@template flutter.animation.AnimationController.animateWith}
来自该模拟的值会被限制（clamp）在 [lowerBound] 和 [upperBound] 之间。若要避免这种情况，可以考虑使用 [AnimationController.unbounded] 构造函数来创建 [AnimationController]。

返回一个 [TickerFuture]，它会在动画完成时结束。

最近一次返回的 [TickerFuture]（如果有的话）会被标记为已取消，这意味着该 Future 永远不会结束，其派生的 [TickerFuture.orCancel] Future 会以 [TickerCanceled] 错误结束。
{@endtemplate}

在整个模拟持续期间，[status] 始终为 [AnimationStatus.forward]。

另请参阅：

- [animateBackWith]，与此方法类似，但状态始终为 [AnimationStatus.reverse]。

### dispose

```dart
void dispose()
```

重写
释放此对象所使用的资源。调用此方法后，该对象将不再可用。

{@macro flutter.animation.AnimationController.ticker_canceled}

### fling

```dart
TickerFuture fling({
  double velocity = 1.0,
  SpringDescription? springDescription,
  AnimationBehavior? animationBehavior,
})
```

通过弹簧效果（在 [lowerBound] 和 [upperBound] 范围内）以及初始速度来驱动动画。

如果速度为正，动画将完成；否则将解除（dismiss）。速度以每秒单位数指定。如果设置了 [SemanticsBinding.disableAnimations] 标志，速度会被一个较为随意的系数 200 相乘。

[springDescription] 参数可用于指定一个自定义的 [SpringType.criticallyDamped]（临界阻尼）或 [SpringType.overDamped]（过阻尼）弹簧来驱动动画。默认使用 [SpringType.criticallyDamped] 弹簧。关于如何创建合适的 [SpringDescription]，请参阅 [SpringDescription.withDampingRatio]。

生成的弹簧模拟不能是 [SpringType.underDamped]（欠阻尼）类型；这种弹簧会产生振荡而不是快速滑动效果。

返回一个 [TickerFuture]，它会在动画完成时结束。

{@macro flutter.animation.AnimationController.ticker_canceled}

### forward

```dart
TickerFuture forward({double? from})
```

开始正向（朝末尾方向）运行此动画。

返回一个 [TickerFuture]，它会在动画完成时结束。

如果 [from] 非空，会在运行动画之前将其设置为当前的 [value]。

{@macro flutter.animation.AnimationController.ticker_canceled}

在动画过程中，[status] 会报告为 [AnimationStatus.forward]；当动画结束、到达 [upperBound] 时，会切换为 [AnimationStatus.completed]。

### repeat

```dart
TickerFuture repeat({
  double? min,
  double? max,
  bool reverse = false,
  Duration? period,
  int? count,
})
```

开始沿正向运行此动画，并在动画完成后重新开始。

如果未为 [min] 和 [max] 显式设置值，默认在 [AnimationController] 的 [lowerBound] 和 [upperBound] 之间重复播放。

将 [reverse] 设置为 true 后，起始值不会每次都从 [min] 重新开始，而是在每次重复时在 [min] 和 [max] 值之间交替。当动画从 [max] 运行到 [min] 时，[status] 会报告为 [AnimationStatus.reverse]。

动画的每次运行时长为 `period`。如果未提供 `period`，则改用 [duration]，该值必须在调用 [repeat] 之前设置好，可以在构造函数中设置，也可以之后通过 [duration] 的设置器设置。

如果给 [count] 传入了一个值，动画会在执行完相应次数的迭代后停止；否则动画会无限重复。

返回一个 [TickerFuture]，除非指定了 [count]，否则该 Future 永远不会结束。当动画被停止时（例如通过 [stop]），[TickerFuture.orCancel] 这个 Future 会以错误结束。

{@macro flutter.animation.AnimationController.ticker_canceled}

### reset

```dart
void reset()
```

将控制器的值设置为 [lowerBound]，停止动画（如果正在进行），并重置到起始点，即已解除（dismissed）状态。

{@macro flutter.animation.AnimationController.ticker_canceled}

另请参阅：

- [value]，可根据需要显式设置为某个特定值。
- [forward]，用于正向启动动画。
- [stop]，中止动画而不改变其值或状态，除了使 [TickerFuture] 完成或取消之外不会分发任何其他通知。

### resync

```dart
void resync(TickerProvider vsync)
```

使用新的 [TickerProvider] 重新创建 [Ticker]。

### reverse

```dart
TickerFuture reverse({double? from})
```

开始反向（朝开头方向）运行此动画。

返回一个 [TickerFuture]，它会在动画解除（dismissed）时结束。

如果 [from] 非空，会在运行动画之前将其设置为当前的 [value]。

{@macro flutter.animation.AnimationController.ticker_canceled}

在动画过程中，[status] 会报告为 [AnimationStatus.reverse]；当动画结束、到达 [lowerBound] 时，会切换为 [AnimationStatus.dismissed]。

### stop

```dart
void stop({bool canceled = true})
```

停止运行此动画。

这不会触发任何通知。动画会停在其当前状态。

默认情况下，最近一次返回的 [TickerFuture] 会被标记为已取消，这意味着该 Future 永远不会结束，其派生的 [TickerFuture.orCancel] Future 会以 [TickerCanceled] 错误结束。通过将 `canceled` 参数传入 false，可以反转这一行为，使这些 Future 正常成功结束。

另请参阅：

- [reset]，停止动画并将其重置到 [lowerBound]，并且会发送通知。
- [forward]、[reverse]、[animateTo]、[animateWith]、[fling] 和 [repeat]，用于重新启动动画控制器。

### toggle

```dart
TickerFuture toggle({double? from})
```

根据此动画是否处于 [isForwardOrCompleted] 状态，切换其播放方向。

具体来说：如果 [status] 为 [AnimationStatus.forward] 或 [AnimationStatus.completed]，此函数的行为与 [reverse] 相同；如果为 [AnimationStatus.reverse] 或 [AnimationStatus.dismissed]，则行为与 [forward] 相同。

如果 [from] 非空，会在运行动画之前将其设置为当前的 [value]。

{@macro flutter.animation.AnimationController.ticker_canceled}
