---
title: RenderIgnorePointer
slug: RenderIgnorePointer-class
---

一个在命中测试中不可见的渲染对象。

当 [ignoring] 为 true 时，此渲染对象（及其子树）对命中测试不可见。它在布局期间仍会占用空间，并像往常一样绘制其子组件，只是无法成为定位事件的目标，因为该渲染对象的 [hitTest] 会返回 false。

## 语义

使用此类也可能影响其下方语义子树的收集方式。

{@macro flutter.widgets.IgnorePointer.semantics}

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

另请参阅：

- [RenderAbsorbPointer]，它会接收指针事件，但阻止子树中的任何节点看到这些事件。

## 构造函数

### new

```dart
RenderIgnorePointer({
  RenderBox? child,
  bool ignoring = true,
  @Deprecated(
    'Use ExcludeSemantics or create a custom ignore pointer widget instead. '
    'This feature was deprecated after v3.8.0-12.0.pre.',
  )
  bool? ignoringSemantics,
})
```

创建一个对命中测试不可见的渲染对象。

## 实例属性

### ignoring

无设置器
此渲染对象在命中测试中是否被忽略。

无论此渲染对象在命中测试中是否被忽略，它在布局期间仍会占用空间，并在绘制时可见。

{@macro flutter.widgets.IgnorePointer.semantics}

### ignoringSemantics

无设置器
在编译语义树时，是否忽略此渲染对象的语义信息。

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

有关语义树的更多信息，请参阅 [SemanticsNode]。
