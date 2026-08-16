---
title: AbsorbPointer
slug: AbsorbPointer-class
---

一个在命中测试期间吸收指针事件的组件。

当 [absorbing] 为 true 时，该组件会通过在自身处终止命中测试，阻止其子树接收指针事件。它在布局期间仍会占用空间，并像往常一样绘制其子组件。它只是阻止子组件成为定位事件的目标，因为它会让 [RenderBox.hitTest] 返回 true。

当 [ignoringSemantics] 为 true 时，该子树对语义层（因此也包括无障碍工具等）将不可见。

{@youtube 560 315 https://www.youtube.com/watch?v=65HoWqBboI8}

{@tool dartpad}
以下示例中的 [AbsorbPointer] 组件包裹了堆叠顶部的按钮，它会吸收指针事件，从而阻止其子按钮__以及__堆叠中位于其下方的按钮接收指针事件。

** See code in examples/api/lib/widgets/basic/absorb_pointer.0.dart **
{@end-tool}

## Semantics

使用这个类也可能影响下方语义子树的收集方式。

{@template flutter.widgets.AbsorbPointer.semantics}
如果 [absorbing] 为 true，语义子树中与指针相关的 [SemanticsAction] 会被移除。否则，该子树保持不变。
{@endtemplate}

{@template flutter.widgets.AbsorbPointer.ignoringSemantics}
[ignoringSemantics] 的用法已被弃用，不建议使用。引入该属性是为了在 v3.8.0-12.0.pre 之前绕过 [IgnorePointer] 及其相关组件的语义行为问题。

在那个版本之前，如果 [absorbing] 为 true，整个语义子树都会被丢弃。开发者只能使用 [ignoringSemantics] 来保留语义子树。

在那个版本之后，将 [absorbing] 设为 true 时，只会阻止语义子树中的用户操作，而其他 [SemanticsProperties] 保持不变。因此，不再需要 [ignoringSemantics]。

如果 [ignoringSemantics] 为 true，语义子树会被丢弃。因此，该子树对辅助技术将不可见。

如果 [ignoringSemantics] 为 false，语义子树会照常收集。
{@endtemplate}

另请参阅：

- [IgnorePointer]，它同样会阻止其子组件接收指针事件，但自身在命中测试中不可见。

## 构造函数

### new

```dart
const AbsorbPointer({
  Key? key,
  bool absorbing = true,
  bool? ignoringSemantics,
  Widget? child,
})
```

创建一个在命中测试期间吸收指针事件的组件。

## 实例属性

### absorbing

该组件是否在命中测试期间吸收指针事件。

无论这个渲染对象是否在命中测试期间吸收指针事件，它在布局期间都会照常占用空间，在绘制期间也照常可见。

{@macro flutter.widgets.AbsorbPointer.semantics}

默认为 true。

### ignoringSemantics

在编译语义树时是否忽略该渲染对象的语义。

{@macro flutter.widgets.AbsorbPointer.ignoringSemantics}

关于语义树的更多信息，请参阅 [SemanticsNode]。
