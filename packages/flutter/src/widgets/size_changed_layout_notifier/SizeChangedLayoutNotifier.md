---
title: SizeChangedLayoutNotifier
slug: SizeChangedLayoutNotifier-class
---

一个当子组件的布局尺寸发生变化时，会自动派发 [SizeChangedLayoutNotification] 的组件。

初次布局时不会发送该通知（因为在这种情况下大小并没有发生变化，只是刚刚确定下来）。

要监听该组件派发的通知，可使用 [NotificationListener<SizeChangedLayoutNotification>]。

[Material] 类会监听包括 [SizeChangedLayoutNotification] 在内的 [LayoutChangedNotification]，以便重绘 [InkResponse] 和 [InkWell] 的墨水效果。当某个组件的大小可能发生变化时，将其包裹在 [SizeChangedLayoutNotifier] 中，可以使墨水效果在子组件大小变化时正确重绘。

另请参阅：

- [Notification]，在组件树中冒泡传递的通知基类。

## 构造函数

### new

```dart
const SizeChangedLayoutNotifier({Key? key, Widget? child})
```

创建一个 [SizeChangedLayoutNotifier]，当 [child] 的布局大小发生变化时派发布局变化通知。
