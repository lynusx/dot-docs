---
title: ViewFocusEvent
slug: ViewFocusEvent-class
---

An event for the engine to communicate view focus changes to the app.

This value will be typically passed to the [PlatformDispatcher.onViewFocusChange] callback.

## 构造函数

### new

```dart
const ViewFocusEvent({
  required int viewId,
  required ViewFocusState state,
  required ViewFocusDirection direction,
})
```

Creates a [ViewFocusChange].

## 实例属性

### direction
The direction focus changed to.

### state
The state focus changed to.

### viewId
The ID of the [FlutterView] that experienced a focus change.

