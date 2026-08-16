---
title: FocusOnKeyEventCallback
slug: FocusOnKeyEventCallback-typedef
---

```dart
typedef FocusOnKeyEventCallback =
    KeyEventResult Function(FocusNode node, KeyEvent event)
```

[Focus.onKeyEvent] 和 [FocusScope.onKeyEvent] 用来接收按键事件的回调签名。

[node] 是接收该事件的节点。

返回一个 [KeyEventResult]，描述该按键事件是如何被处理的，以及是否被处理。
