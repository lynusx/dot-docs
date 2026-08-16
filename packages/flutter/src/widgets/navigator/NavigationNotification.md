---
title: NavigationNotification
slug: NavigationNotification-class
---

表示导航发生了变化的通知（Notification）。

具体来说，该通知表明至少发生了以下情况之一：

- [Navigator] 的路由栈以任何方式发生了变化。
- 是否可以出栈（pop）的能力发生了变化，比如受 [PopScope] 控制而改变。

## 构造函数

### new

```dart
const NavigationNotification({required bool canHandlePop})
```

创建一个表示导航发生了某种变化的通知。

## 实例属性

### canHandlePop

表明发出此 [Notification] 的对象具备处理导航出栈（pop）操作的能力。
