---
title: RenderAbsorbPointer
slug: RenderAbsorbPointer-class
---

A render object that absorbs pointers during hit testing.

When [absorbing] is true, this render object prevents its subtree from receiving pointer events by terminating hit testing at itself. It still consumes space during layout and paints its child as usual. It just prevents its children from being the target of located events, because its render object returns true from [hitTest].

## Semantics

Using this class may also affect how the semantics subtree underneath is collected.

{@macro flutter.widgets.AbsorbPointer.semantics}

{@macro flutter.widgets.AbsorbPointer.ignoringSemantics}

See also:

- [RenderIgnorePointer], which has the opposite effect: removing the subtree from considering entirely for the purposes of hit testing.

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

Creates a render object that absorbs pointers during hit testing.

## 实例属性

### absorbing
no setter
Whether this render object absorbs pointers during hit testing.

Regardless of whether this render object absorbs pointers during hit testing, it will still consume space during layout and be visible during painting.

{@macro flutter.widgets.AbsorbPointer.semantics}

### ignoringSemantics
no setter
Whether the semantics of this render object is ignored when compiling the semantics tree.

{@macro flutter.widgets.AbsorbPointer.ignoringSemantics}

See [SemanticsNode] for additional information about the semantics tree.

