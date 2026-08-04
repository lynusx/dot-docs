---
title: IndexedStack
slug: IndexedStack-class
---

A [Stack] that shows a single child from a list of children.

The displayed child is the one with the given [index]. The stack is always as big as the largest child.

If value is null, then nothing is displayed.

{@youtube 560 315 https://www.youtube.com/watch?v=_O0PPD1Xfbk}

{@tool dartpad}
This example shows a [IndexedStack] widget being used to lay out one card at a time from a series of cards, each keeping their respective states.

** See code in examples/api/lib/widgets/basic/indexed_stack.0.dart **
{@end-tool}

See also:

- [Stack], for more details about stacks.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const IndexedStack({
  Key? key,
  AlignmentGeometry alignment = AlignmentDirectional.topStart,
  TextDirection? textDirection,
  Clip clipBehavior = Clip.hardEdge,
  StackFit sizing = StackFit.loose,
  int? index = 0,
  List<Widget> children = const <Widget>[],
})
```

Creates a [Stack] widget that paints a single child.

## 实例属性

### alignment
How to align the non-positioned and partially-positioned children in the stack.

Defaults to [AlignmentDirectional.topStart].

See [Stack.alignment] for more information.

### children
The child widgets of the stack.

Only the child at index [index] will be shown.

See [Stack.children] for more information.

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### index
The index of the child to show.

If this is null, none of the children will be shown.

### sizing
How to size the non-positioned children in the stack.

Defaults to [StackFit.loose].

See [Stack.fit] for more information.

### textDirection
The text direction with which to resolve [alignment].

Defaults to the ambient [Directionality].

