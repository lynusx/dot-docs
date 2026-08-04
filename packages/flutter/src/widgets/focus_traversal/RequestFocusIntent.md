---
title: RequestFocusIntent
slug: RequestFocusIntent-class
---

An intent for use with the [RequestFocusAction], which supplies the [FocusNode] that should be focused.

## 构造函数

### new

```dart
const RequestFocusIntent(
  FocusNode focusNode, {
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

Creates an intent used with [RequestFocusAction].

{@macro flutter.widgets.FocusTraversalPolicy.requestFocusCallback}

## 实例属性

### focusNode
The [FocusNode] that is to be focused.

### requestFocusCallback
The callback used to move the focus to the node [focusNode]. By default it requests focus on the node and ensures the node is visible if it's in a scrollable.

