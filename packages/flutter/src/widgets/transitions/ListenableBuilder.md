---
title: ListenableBuilder
slug: ListenableBuilder-class
---

用于在 [Listenable] 发生变化时构建组件子树的通用组件。

对于希望在更大的 build 函数中监听其他对象变化的复杂组件，[ListenableBuilder] 十分有用。要使用 [ListenableBuilder]，构造该组件并向它传入一个 [builder] 函数即可。

任何 [Listenable] 的子类型（例如 [ChangeNotifier]、[ValueNotifier] 或 [Animation]）都可以配合 [ListenableBuilder] 使用，以便在 [Listenable] 通知其监听者时，只重建组件的特定部分。虽然实现完全相同，但如果监听的是 [Animation]，建议改用 [AnimatedBuilder] 以获得更好的可读性。

{@tool dartpad}
以下示例使用 [ChangeNotifier] 的子类来保存应用模型的状态（此处是一个计数器）。每当模型发生变化时，就用 [ListenableBuilder] 来更新渲染内容（一个 [Text] 组件）。

** See code in examples/api/lib/widgets/transitions/listenable_builder.2.dart **
{@end-tool}

{@tool dartpad}
这个版本与上面完全一致，但使用 [ValueNotifier] 代替了专门的 [ChangeNotifier] 子类。当只需要追踪单个不可变值时，这种方式效果很好。

** See code in examples/api/lib/widgets/transitions/listenable_builder.1.dart **
{@end-tool}

## 性能优化

{@template flutter.widgets.transitions.ListenableBuilder.optimizations}
如果 [builder] 函数中包含一个不依赖 [listenable] 的子树，那么只构建一次该子树、而不是在 [listenable] 每次变化时都重建它，会更高效。

因此，通过预先构建的 [child] 属性来指定那些不需要变化的组件，可以提升性能。[ListenableBuilder] 会把这个 [child] 传回给 [builder] 回调，以便将其纳入构建结果中。

使用这种预先构建的 [child] 完全是可选的，但在某些场景下能显著提升性能，因此是个值得采用的良好实践。
{@endtemplate}

{@tool dartpad}
本示例展示了如何使用 [ListenableBuilder] 监听 [FocusNode]（它同样也是一个 [ChangeNotifier]），以判断子树何时获得焦点，并在焦点状态变化时修改装饰效果。当 [FocusNode] 变化时，只有 [Container] 会被重建；组件树的其余部分（尤其是 [Focus] 组件）在每一帧之间保持不变。

** See code in examples/api/lib/widgets/transitions/listenable_builder.0.dart **
{@end-tool}

另请参阅：

- [AnimatedBuilder]：功能相同，但其命名更适合用于由 [Animation] 触发的 builder。
- [ValueListenableBuilder]：专门为 [ValueNotifier] 设计，在其 builder 回调中报告新值。

## 构造函数

### new

```dart
const ListenableBuilder({
  Key? key,
  required Listenable listenable,
  required TransitionBuilder builder,
  Widget? child,
})
```

创建一个响应 [listenable] 变化的 builder。

## 实例属性

### builder

每当 [listenable] 通知发生变化时都会被调用。

传给 builder 的子组件通常应作为返回的组件树的一部分。

### child

传给 [builder] 的子组件。

{@macro flutter.widgets.transitions.ListenableBuilder.optimizations}

### listenable

override
无 setter
传给构造函数的 [Listenable]。

{@tool dartpad}
在本示例中，[listenable] 是一个封装了列表的 [ChangeNotifier] 子类。每当有新条目添加到列表中时，[ListenableBuilder] 都会重建。

** See code in examples/api/lib/widgets/transitions/listenable_builder.3.dart **
{@end-tool}

另请参阅：

- [AnimatedBuilder]：功能完全相同的组件，常用于 [Animation] 类型的 [Listenable]，以提升可读性。
