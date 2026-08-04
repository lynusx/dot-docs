---
title: SliverIgnorePointer
slug: SliverIgnorePointer-class
---

A sliver widget that is invisible during hit testing.

When [ignoring] is true, this widget (and its subtree) is invisible to hit testing. It still consumes space during layout and paints its sliver child as usual. It just cannot be the target of located events, because it returns false from [RenderSliver.hitTest].

## Semantics

Using this class may also affect how the semantics subtree underneath is collected.

{@macro flutter.widgets.IgnorePointer.semantics}

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

See also:

- [IgnorePointer], the equivalent widget for boxes.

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

Creates a sliver widget that is invisible to hit testing.

## 实例属性

### ignoring
Whether this sliver is ignored during hit testing.

Regardless of whether this sliver is ignored during hit testing, it will still consume space during layout and be visible during painting.

{@macro flutter.widgets.IgnorePointer.semantics}

### ignoringSemantics
Whether the semantics of this sliver is ignored when compiling the semantics tree.

{@macro flutter.widgets.IgnorePointer.ignoringSemantics}

