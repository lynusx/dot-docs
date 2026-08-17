---
title: RenderSliverIgnorePointer
slug: RenderSliverIgnorePointer-class
---

一个在命中测试（hit test）期间不可见的渲染对象。

当 [ignoring] 为 true 时，此渲染对象（及其子树）在命中测试中不可见。它仍会在布局期间占用空间，并像往常一样绘制其 Sliver 子组件，只是无法成为定位事件的目标，因为其渲染对象的 [hitTest] 会返回 false。

## 语义

使用此类也可能影响下方语义子树的收集方式。

{@macro flutter.widgets.IgnorePointer.semantics}

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

## 构造函数

### new

```dart
RenderSliverIgnorePointer({
  RenderSliver? sliver,
  bool ignoring = true,
  @Deprecated(
    'Create a custom sliver ignore pointer widget instead. '
    'This feature was deprecated after v3.8.0-12.0.pre.',
  )
  bool? ignoringSemantics,
})
```

创建一个在命中测试中不可见的渲染对象。

## 实例属性

### ignoring

无设置器（setter）
此渲染对象在命中测试期间是否被忽略。

无论此渲染对象在命中测试期间是否被忽略，它都仍会在布局期间占用空间，并在绘制期间保持可见。

{@macro flutter.widgets.IgnorePointer.semantics}

### ignoringSemantics

无设置器（setter）
在编译语义树时，是否忽略此渲染对象的语义。

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}
