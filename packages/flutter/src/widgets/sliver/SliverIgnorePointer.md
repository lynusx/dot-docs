---
title: SliverIgnorePointer
slug: SliverIgnorePointer-class
---

一个在命中测试期间不可见的 sliver 组件。

当 [ignoring] 为 true 时，该组件（及其子树）在命中测试中不可见。它在布局期间仍会占用空间，并像往常一样绘制其 sliver 子组件。只是它不能成为定位事件的目标，因为它的 [RenderSliver.hitTest] 会返回 false。

## 语义（Semantics）

使用该类还可能影响其下方语义子树的收集方式。

{@macro flutter.widgets.IgnorePointer.semantics}

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

另请参阅：

- [IgnorePointer]：适用于盒模型的等效组件。

## 构造函数

### new

```dart
const SliverIgnorePointer({
  Key? key,
  bool ignoring = true,
  bool? ignoringSemantics,
  Widget? sliver,
})
```

创建一个在命中测试中不可见的 sliver 组件。

## 实例属性

### ignoring

该 sliver 在命中测试期间是否被忽略。

无论该 sliver 在命中测试期间是否被忽略，它在布局期间仍会占用空间，并在绘制期间可见。

{@macro flutter.widgets.IgnorePointer.semantics}

### ignoringSemantics

在编译语义树时，该 sliver 的语义是否被忽略。

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}
