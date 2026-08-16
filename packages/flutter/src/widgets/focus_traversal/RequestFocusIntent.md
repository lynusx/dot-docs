---
title: RequestFocusIntent
slug: RequestFocusIntent-class
---

一个与 [RequestFocusAction] 配合使用的 intent，用于提供应获得焦点的 [FocusNode]。

## 构造函数

### new

```dart
const RequestFocusIntent(
  FocusNode focusNode, {
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

创建一个与 [RequestFocusAction] 配合使用的 intent。

{@macro flutter.widgets.FocusTraversalPolicy.requestFocusCallback}

## 实例属性

### focusNode

应获得焦点的 [FocusNode]。

### requestFocusCallback

用于将焦点移动到 [focusNode] 节点的回调。默认情况下，它会向该节点请求焦点，并在该节点位于可滚动区域内时确保其可见。
