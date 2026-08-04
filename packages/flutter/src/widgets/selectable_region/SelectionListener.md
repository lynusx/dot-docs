---
title: SelectionListener
slug: SelectionListener-class
---

A [SelectionContainer] that allows the user to access the [SelectionDetails] and listen to selection changes for the child subtree it wraps under a [SelectionArea] or [SelectableRegion].

The selection updates are provided through the [selectionNotifier], to listen to these updates attach a listener through [SelectionListenerNotifier.addListener].

This widget does not listen to selection changes of nested [SelectionArea]s or [SelectableRegion]s in its subtree because those widgets are self-contained and do not bubble up their selection. To listen to selection changes of a [SelectionArea] or [SelectableRegion] under this [SelectionListener], add an additional [SelectionListener] under each one.

{@tool dartpad}
This example shows how to use [SelectionListener] to access the [SelectionDetails] under a [SelectionArea] or [SelectableRegion].

** See code in examples/api/lib/material/selection_area/selection_area.1.dart **
{@end-tool}

{@tool dartpad}
This example shows how to color the active selection red under a [SelectionArea] or [SelectableRegion].

** See code in examples/api/lib/material/selection_area/selection_area.2.dart **
{@end-tool}

See also:

- [SelectableRegion], which provides an overview of the selection system.

## 构造函数

### new

```dart
const SelectionListener({
  Key? key,
  required SelectionListenerNotifier selectionNotifier,
  required Widget child,
})
```

Create a new [SelectionListener] widget.

## 实例属性

### child
The child widget this selection listener applies to.

{@macro flutter.widgets.ProxyWidget.child}

### selectionNotifier
Notifies listeners when the selection has changed.

