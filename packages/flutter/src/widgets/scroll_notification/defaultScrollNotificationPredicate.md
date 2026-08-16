---
title: defaultScrollNotificationPredicate
slug: defaultScrollNotificationPredicate-function
---

```dart
bool defaultScrollNotificationPredicate(
  ScrollNotification notification,
)
```

一个 [ScrollNotificationPredicate]，检查 `notification.depth == 0` 是否成立，即该通知没有经过任何中间滚动组件的冒泡传递。
