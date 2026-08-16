---
title: AnimatedBuilder
slug: AnimatedBuilder-class
---

用于构建动画的通用组件。

对于希望在更大的 build 函数中包含动画的复杂组件，[AnimatedBuilder] 十分有用。要使用 [AnimatedBuilder]，构造该组件并向它传入一个 builder 函数即可。

对于没有额外状态的简单场景，可以考虑使用 [AnimatedWidget]。

{@youtube 560 315 https://www.youtube.com/watch?v=N-RiyZlv8v8}

尽管名字里带有 "Animated"，[AnimatedBuilder] 并不限于用在 [Animation] 上，任何 [Listenable] 的子类型（例如 [ChangeNotifier] 或 [ValueNotifier]）都可以用来触发重建。虽然实现完全相同，但如果监听的对象不是 [Animation]，建议改用 [ListenableBuilder] 以获得更好的可读性。

## 性能优化

{@template flutter.widgets.transitions.AnimatedBuilder.optimizations}
如果 [builder] 函数中包含一个不依赖构造函数所传入动画的子树，那么只构建一次该子树、而不是在每次动画帧都重建它，会更高效。

如果通过 [child] 参数传入了预先构建好的子树，[AnimatedBuilder] 会把它传回给 [builder] 函数，以便将其纳入构建结果中。

使用这种预先构建的子组件完全是可选的，但在某些场景下能显著提升性能，因此是个值得采用的良好实践。
{@endtemplate}

{@tool dartpad}
以下代码定义了一个持续旋转绿色方块的组件。它由 [AnimatedBuilder] 构建，并利用 [child] 特性来避免每次都重建 [Container]。

** See code in examples/api/lib/widgets/transitions/animated_builder.0.dart **
{@end-tool}

另请参阅：

- [ListenableBuilder]：功能类似的组件，但其命名更适合用于由非 [Animation] 的 [Listenable] 变化触发的 builder。
- [TweenAnimationBuilder]：可以对属性做动画过渡到目标值，而无需手动管理 [AnimationController]。

## 构造函数

### new

```dart
const AnimatedBuilder({
  Key? key,
  required Listenable animation,
  required TransitionBuilder builder,
  Widget? child,
})
```

创建一个动画构建器。

[animation] 和 [builder] 参数均为必填。

## 实例属性

### animation

无 setter
传给构造函数的 [Listenable]（通常是一个 [Animation]）。

也可以通过 [listenable] 这个 getter 访问。

另请参阅：

- [ListenableBuilder]：功能类似的组件，当 [animation] 不是 [Animation] 而是常见的 [Listenable]（例如 [ChangeNotifier]）时，使用它可读性更好。

### builder

override
无 setter
每当 [animation] 通知发生变化时都会被调用。

传给 builder 的子组件通常应作为返回的组件树的一部分。

### listenable

override
无 setter
传给构造函数的 [Listenable]（通常是一个 [Animation]）。

也可以通过 [animation] 这个 getter 访问。

另请参阅：

- [ListenableBuilder]：功能完全相同的组件，常用于非动画的 [Listenable]，以提升可读性。
