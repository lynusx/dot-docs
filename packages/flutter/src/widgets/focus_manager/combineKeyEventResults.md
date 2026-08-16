---
title: combineKeyEventResults
slug: combineKeyEventResults-function
---

```dart
KeyEventResult combineKeyEventResults(
  Iterable<KeyEventResult> results,
)
```

合并多个 [FocusOnKeyCallback] 或 [FocusOnKeyEventCallback] 所返回的结果。

如果任意一个回调返回 [KeyEventResult.handled]，该节点就认为该消息已被处理；否则，如果任意一个回调返回 [KeyEventResult.skipRemainingHandlers]，该节点会跳过其余的处理器，但不会阻止平台进行处理；否则该节点被忽略。
