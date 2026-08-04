---
title: NotifiableElementMixin
slug: NotifiableElementMixin-mixin
---

Mixin this class to allow receiving [Notification] objects dispatched by child elements.

See also:
- [NotificationListener], for a widget that allows consuming notifications.

## 实例方法

### onNotification

```dart
bool onNotification(Notification notification)
```

Called when a notification of the appropriate type arrives at this location in the tree.

Return true to cancel the notification bubbling. Return false to allow the notification to continue to be dispatched to further ancestors.

