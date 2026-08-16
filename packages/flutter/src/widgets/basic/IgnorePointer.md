---
title: IgnorePointer
slug: IgnorePointer-class
---

一个在命中测试期间不可见的组件。

当 [ignoring] 为 true 时，该组件（及其子树）在命中测试中不可见。它在布局期间仍会占用空间，并像往常一样绘制其子组件。它只是不能成为定位事件的目标，因为它会让 [RenderBox.hitTest] 返回 false。

{@youtube 560 315 https://www.youtube.com/watch?v=qV9pqHWxYgI}

{@tool dartpad}
以下示例中的 [IgnorePointer] 组件包裹了一个包含按钮的 `Column`。当 [ignoring] 设为 `true` 时，`Column` 内的任何内容都无法被点击。当 [ignoring] 设为 `false` 时，`Column` 内的任何内容都可以被点击。

** See code in examples/api/lib/widgets/basic/ignore_pointer.0.dart **
{@end-tool}

## Semantics

使用这个类也可能影响下方语义子树的收集方式。

{@template flutter.widgets.IgnorePointer.semantics}
如果 [ignoring] 为 true，语义子树中与指针相关的 [SemanticsAction] 会被移除。否则，该子树保持不变。
{@endtemplate}

{@template flutter.widgets.IgnorePointer.ignoringSemantics}
[ignoringSemantics] 的用法已被弃用，不建议使用。引入该属性是为了在 v3.8.0-12.0.pre 之前绕过 [IgnorePointer] 及其相关组件的语义行为问题。

在那个版本之前，如果 [ignoring] 为 true，整个语义子树都会被丢弃。开发者只能使用 [ignoringSemantics] 来保留语义子树。

在那个版本之后，将 [ignoring] 设为 true 时，只会阻止语义子树中的用户操作，而其他 [SemanticsProperties] 保持不变。因此，不再需要 [ignoringSemantics]。

如果 [ignoringSemantics] 为 true，语义子树会被丢弃。因此，该子树对辅助技术将不可见。

如果 [ignoringSemantics] 为 false，语义子树会照常收集。
{@endtemplate}

另请参阅：

- [AbsorbPointer]，它同样会阻止其子组件接收指针事件，但自身在命中测试中可见。
- [SliverIgnorePointer]，该组件的 sliver 版本。

## 构造函数

### new

```dart
const IgnorePointer({
  Key? key,
  bool ignoring = true,
  bool? ignoringSemantics,
  Widget? child,
})
```

创建一个在命中测试中不可见的组件。

## 实例属性

### ignoring

该组件在命中测试期间是否被忽略。

无论这个组件在命中测试期间是否被忽略，它在布局期间都会照常占用空间，在绘制期间也照常可见。

{@macro flutter.widgets.IgnorePointer.semantics}

默认为 true。

### ignoringSemantics

在编译语义子树时是否忽略该组件的语义。

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

关于语义树的更多信息，请参阅 [SemanticsNode]。
