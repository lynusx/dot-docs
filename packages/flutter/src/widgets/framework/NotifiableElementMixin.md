---
title: NotifiableElementMixin
slug: NotifiableElementMixin-mixin
---

混入这个类可以让元素接收由子元素派发的 [Notification] 对象。

另请参阅：

- [NotificationListener]：一个可用于消费通知的组件。

## 实例方法

### onNotification

```dart
bool onNotification(Notification notification)
```

当类型匹配的通知到达树中的此位置时调用。

返回 true 可以阻止通知继续冒泡。返回 false 则允许通知继续派发给更上层的祖先。
