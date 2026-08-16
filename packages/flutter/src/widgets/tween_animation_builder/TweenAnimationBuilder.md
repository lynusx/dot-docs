---
title: TweenAnimationBuilder
slug: TweenAnimationBuilder-class
---

一个 [Widget] 构建器，每当目标值发生变化时，就会将 [Widget] 的某个属性动画过渡到该目标值。

{@youtube 560 315 https://www.youtube.com/watch?v=l9uHB8VXZOg}

动画属性的类型（[Color]、[Rect]、[double] 等）由所提供的 [tween] 的类型决定（例如 [ColorTween]、[RectTween]、[Tween<double>] 等）。

[tween] 同时也定义了动画的目标值：组件首次构建时，会从 [Tween.begin] 动画过渡到 [Tween.end]。通过提供带有新 [Tween.end] 值的新 [tween]，可以随时触发一个新的动画。新动画会从当前动画值（如果旧的 [tween] 动画已经完成，该值可能就是它的 [Tween.end]）过渡到新 [tween] 的 [Tween.end]。

还可以通过提供 [curve] 和 [duration] 来进一步定制动画。

动画的当前值连同 [child] 会一起传给 [builder] 回调，该回调需要根据当前动画值构建一个 [Widget]。在动画过程中，每个动画值都会调用一次 [builder]，直到到达 [Tween.end] 为止。

提供的 [onEnd] 回调会在每次动画完成时被调用。注册 [onEnd] 回调对于在当前动画结束时触发某个动作（例如另一个动画）很有用。

## 性能优化

如果你的 [builder] 函数中包含一个不依赖动画的子树，那么只构建这个子树一次，而不是在每个动画帧都重建它，效率会更高。

如果你将预先构建好的子树作为 [child] 参数传入，AnimatedBuilder 会把它传回给你的 builder 函数，这样你就可以将其纳入构建结果中。

使用这种预构建的 child 完全是可选的，但在某些情况下可以显著提升性能，因此是一种良好实践。

## [Tween] 的所有权

[TweenAnimationBuilder] 会完全接管所提供的 [tween] 实例的所有权，并会修改它。一旦 [Tween] 被传给 [TweenAnimationBuilder]，就不应再访问或修改它的属性，以避免与 [TweenAnimationBuilder] 发生冲突。

一个好的实践是：永远不要把传给 [TweenAnimationBuilder] 的 [Tween] 存储在实例变量中，以避免对该 [Tween] 的意外修改。

## 示例代码

{@tool dartpad}
本示例展示了一个 [IconButton]：组件首次构建时会"放大"进入（其尺寸从 0 平滑增大到 24），此后每次按下该按钮，其尺寸都会平滑变化到新的目标值 48 或 24。

** See code in examples/api/lib/widgets/tween_animation_builder/tween_animation_builder.0.dart **
{@end-tool}

## 与 [ImplicitlyAnimatedWidget] 和 [AnimatedWidget] 的关系

[ImplicitlyAnimatedWidget] 有许多子类，为常规组件提供了带动画效果的版本。这些子类（如 [AnimatedOpacity]、[AnimatedContainer]、[AnimatedSize] 等）能平滑地为其属性变化添加动画，并且比这个通用构建器更易于使用。不过，[TweenAnimationBuilder]（它本身也是 [ImplicitlyAnimatedWidget] 的一个子类）在框架（或第三方组件库）未提供某个组件的动画版本时，可以很方便地将该组件的任意属性动画过渡到给定的目标值。

这些 [ImplicitlyAnimatedWidget]（包括本 [TweenAnimationBuilder]）都在内部管理一个 [AnimationController] 来驱动动画。如果你想获得比仅设置目标值、[duration] 和 [curve] 更多的动画控制权，可以看看 [AnimatedWidget]（及其子类）。对于这些组件，你需要手动管理一个 [AnimationController]，从而获得对动画的完全控制。[AnimatedBuilder] 就是 [AnimatedWidget] 的一个例子，它的用法与本 [TweenAnimationBuilder] 类似，但与后者不同的是，它是由开发者自行管理的 [AnimationController] 驱动的。

另请参阅：

- [ValueListenableBuilder]：一个内容与 [ValueListenable] 保持同步（而非与 [Tween] 同步）的组件。

## 构造函数

### new

```dart
const TweenAnimationBuilder({
  Key? key,
  required Tween<T> tween,
  required Duration duration,
  Curve curve,
  required ValueWidgetBuilder<T> builder,
  VoidCallback? onEnd,
  Widget? child,
})
```

创建一个 [TweenAnimationBuilder]。

[TweenAnimationBuilder] 会完全接管所提供的 [tween] 实例的所有权，并会修改它。一旦 [Tween] 被传给 [TweenAnimationBuilder]，就不应再访问或修改它的属性，以避免与 [TweenAnimationBuilder] 发生冲突。

## 实例属性

### builder

每次动画值发生变化时都会被调用。

当前动画值连同 [child] 会一起传给该 builder。builder 应根据当前动画值构建一个 [Widget]，并在 [child] 非空时将其纳入构建结果中。

### child

传给 builder 的子组件。

如果 builder 回调的返回值中包含一个不依赖动画的子树，那么只构建这个子树一次，而不是在每个动画帧都重建它，效率会更高。

如果将预先构建好的子树作为 child 参数传入，[TweenAnimationBuilder] 会把它传回给 [builder] 函数，这样就可以将其纳入构建结果中。

使用这种预构建的 child 完全是可选的，但在某些情况下可以显著提升性能，因此是一种良好实践。

### tween

定义该动画的目标值。

组件首次构建时，如果 [Tween.begin] 非空，动画会从 [Tween.begin] 运行到 [Tween.end]。通过提供带有新 [Tween.end] 值的新 [Tween]，可以随时触发一个新的动画。新动画会从当前动画值（如果旧的 [tween] 动画已经完成，该值可能就是它的 [Tween.end]）过渡到新 [tween] 的 [Tween.end]。除了组件首次构建时触发的初始动画外，[Tween.begin] 的值都会被忽略。

任何（[Tween] 的子类）都可以作为参数传入。例如，要为 [Widget] 的高度或宽度添加动画，可以使用 [Tween<double>]；要为 [Widget] 的颜色属性添加动画，可以使用 [ColorTween]。

所提供的任何 [Tween] 都必须具有非空的 [Tween.end] 值。

## 所有权

[TweenAnimationBuilder] 会完全接管所提供 [Tween] 的所有权，并会修改该 [Tween]。一旦某个 [Tween] 实例被传给 [TweenAnimationBuilder]，就不应再访问或修改它的属性，以避免与 [TweenAnimationBuilder] 发生任何冲突。如果需要更改 [Tween]，请用新的值创建一个**新实例**。

一个好的实践是：永远不要把传给 [TweenAnimationBuilder] 的 [Tween] 存储在实例变量中，以避免对该 [Tween] 的意外修改。
