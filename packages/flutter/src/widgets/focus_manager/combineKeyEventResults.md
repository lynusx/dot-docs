---
title: combineKeyEventResults
slug: combineKeyEventResults-function
---

```dart
KeyEventResult combineKeyEventResults(
  Iterable<KeyEventResult> results,
)
```

Combine the results returned by multiple [FocusOnKeyCallback]s or [FocusOnKeyEventCallback]s.

If any callback returns [KeyEventResult.handled], the node considers the message handled; otherwise, if any callback returns [KeyEventResult.skipRemainingHandlers], the node skips the remaining handlers without preventing the platform to handle; otherwise the node is ignored.

