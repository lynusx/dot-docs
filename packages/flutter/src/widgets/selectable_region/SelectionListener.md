---
title: SelectionListener
slug: SelectionListener-class
---

一个 [SelectionContainer]，允许用户获取其在 [SelectionArea] 或 [SelectableRegion] 下所包裹子树的 [SelectionDetails]，并监听选区变化。

选区更新通过 [selectionNotifier] 提供，可通过 [SelectionListenerNotifier.addListener] 附加监听器来监听这些更新。

此组件不会监听其子树中嵌套的 [SelectionArea] 或 [SelectableRegion] 的选区变化，因为这些组件是自包含的，不会向上冒泡其选区状态。要监听此 [SelectionListener] 下某个 [SelectionArea] 或 [SelectableRegion] 的选区变化，需要在每一个下面额外添加一个 [SelectionListener]。

{@tool dartpad}
This example shows how to use [SelectionListener] to access the [SelectionDetails] under a [SelectionArea] or [SelectableRegion].

** See code in examples/api/lib/material/selection_area/selection_area.1.dart **
{@end-tool}

{@tool dartpad}
This example shows how to color the active selection red under a [SelectionArea] or [SelectableRegion].

** See code in examples/api/lib/material/selection_area/selection_area.2.dart **
{@end-tool}

另请参阅：

- [SelectableRegion]，它提供了选择系统的概述。

## 构造函数

### new

```dart
const SelectionListener({
  Key? key,
  required SelectionListenerNotifier selectionNotifier,
  required Widget child,
})
```

创建一个新的 [SelectionListener] 组件。

## 实例属性

### child

此选区监听器所应用的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### selectionNotifier

当选区发生变化时通知监听器。
