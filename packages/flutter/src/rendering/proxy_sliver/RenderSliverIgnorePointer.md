---
title: RenderSliverIgnorePointer
slug: RenderSliverIgnorePointer-class
---

A render object that is invisible during hit testing.

When [ignoring] is true, this render object (and its subtree) is invisible to hit testing. It still consumes space during layout and paints its sliver child as usual. It just cannot be the target of located events, because its render object returns false from [hitTest].

## Semantics

Using this class may also affect how the semantics subtree underneath is collected.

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

Creates a render object that is invisible to hit testing.

## 实例属性

### ignoring
no setter
Whether this render object is ignored during hit testing.

Regardless of whether this render object is ignored during hit testing, it will still consume space during layout and be visible during painting.

{@macro flutter.widgets.IgnorePointer.semantics}

### ignoringSemantics
no setter
Whether the semantics of this render object is ignored when compiling the semantics tree.

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

