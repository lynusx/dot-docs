---
title: RawFloatingCursorPoint
slug: RawFloatingCursorPoint-class
---

浮动光标（floating cursor）的当前状态和位置。

另请参阅：

- [FloatingCursorDragState]，其中详细解释了浮动光标功能。

## 构造函数

### new

```dart
RawFloatingCursorPoint({
  Offset? offset,
  (Offset, TextPosition)? startLocation,
  required FloatingCursorDragState state,
})
```

创建用于设置浮动光标位置和状态的信息。

[state] 不能为空；如果状态为 [FloatingCursorDragState.Update]，则 [offset] 也不能为空。

## 实例属性

### offset

浮动光标的原始位置，由 iOS SDK 确定。

### startLocation

表示通过长按启动浮动光标时的起始位置。这是一个元组（tuple），第一项是本地偏移量，第二项是新的插入符位置。仅当浮动光标已启动时该值才不为空。

### state

浮动光标的状态。
