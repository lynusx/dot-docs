---
title: ViewFocusEvent
slug: ViewFocusEvent-class
---

供引擎向应用传达 view 焦点变化的一个事件。

此值通常会被传给 [PlatformDispatcher.onViewFocusChange] 回调。

## 构造函数

### new

```dart
const ViewFocusEvent({
  required int viewId,
  required ViewFocusState state,
  required ViewFocusDirection direction,
})
```

创建一个 [ViewFocusChange]。

## 实例属性

### direction

焦点变化到的方向。

### state

焦点变化到的状态。

### viewId

发生焦点变化的 [FlutterView] 的 ID。
