---
title: FocusOnKeyCallback
slug: FocusOnKeyCallback-typedef
---

```dart
@Deprecated(
  'Use FocusOnKeyEventCallback instead. '
  'This feature was deprecated after v3.18.0-2.0.pre.',
)
typedef FocusOnKeyCallback =
    KeyEventResult Function(FocusNode node, RawKeyEvent event)
```

[Focus.onKey] 和 [FocusScope.onKey] 用来接收按键事件的回调签名。

这类回调已被弃用，未来将被移除。请改用 [FocusOnKeyEventCallback] 及相关 API。

[node] 是接收该事件的节点。

返回一个 [KeyEventResult]，描述该按键事件是如何被处理的，以及是否被处理。
