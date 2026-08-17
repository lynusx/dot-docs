---
title: RenderAbsorbPointer
slug: RenderAbsorbPointer-class
---

一个在命中测试中吸收指针的渲染对象。

当 [absorbing] 为 true 时，此渲染对象会通过在自身处终止命中测试，阻止其子树接收指针事件。它在布局期间仍会占用空间，并像往常一样绘制其子组件，只是会阻止其子组件成为定位事件的目标，因为该渲染对象的 [hitTest] 会返回 true。

## 语义

使用此类也可能影响其下方语义子树的收集方式。

{@macro flutter.widgets.AbsorbPointer.semantics}

{@macro flutter.widgets.AbsorbPointer.ignoringSemantics}

另请参阅：

- [RenderIgnorePointer]，效果与此相反：在命中测试中完全不考虑该子树。

## 构造函数

### new

```dart
RenderAbsorbPointer({
  RenderBox? child,
  bool absorbing = true,
  @Deprecated(
    'Use ExcludeSemantics or create a custom absorb pointer widget instead. '
    'This feature was deprecated after v3.8.0-12.0.pre.',
  )
  bool? ignoringSemantics,
})
```

创建一个在命中测试中吸收指针的渲染对象。

## 实例属性

### absorbing

无设置器
此渲染对象是否在命中测试中吸收指针。

无论此渲染对象是否在命中测试中吸收指针，它在布局期间仍会占用空间，并在绘制时可见。

{@macro flutter.widgets.AbsorbPointer.semantics}

### ignoringSemantics

无设置器
在编译语义树时，是否忽略此渲染对象的语义信息。

{@macro flutter.widgets.AbsorbPointer.ignoringSemantics}

有关语义树的更多信息，请参阅 [SemanticsNode]。
