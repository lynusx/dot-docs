---
title: postEvent
slug: postEvent-function
---

```dart
void postEvent(
  String eventKind,
  Map eventData, {
  @Since('3.0 ') String stream = 'Extension',
})
```

向 "Extension" 事件流发布一个类型为 [eventKind]、载荷为 [eventData] 的事件。

如果 [extensionStreamHasListener] 为 `false`，此方法为空操作。可通过覆盖 [stream] 来设置事件应发布到的目标流。[stream] 不能以下划线开头，也不能是核心 VM Service 流。
