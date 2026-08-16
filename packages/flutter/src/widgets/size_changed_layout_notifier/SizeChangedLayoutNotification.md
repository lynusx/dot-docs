---
title: SizeChangedLayoutNotification
slug: SizeChangedLayoutNotification-class
---

表示接收该通知的对象的某个后代组件的大小发生了变化，因此关于该布局的任何假设都已不再有效。

例如，当 [SizeChangedLayoutNotifier] 组件的大小发生变化时，就会由该组件发送此通知。

该通知可用于触发重绘，但如果使用该通知来触发重建或重新布局，就会在帧管线中造成一种反向依赖，因为 [SizeChangedLayoutNotification] 是在布局阶段生成的，而布局阶段是在构建阶段之后、并处于布局阶段之中。这种反向依赖可能导致视觉错乱或卡顿。

关于此类布局通知的更多讨论，参见 [LayoutChangedNotification]。

另请参阅：

- [SizeChangedLayoutNotifier]，发送该通知的组件。
- [LayoutChangedNotification]，该通知的父类。

## 构造函数

### new

```dart
const SizeChangedLayoutNotification()
```

创建一个新的 [SizeChangedLayoutNotification]。
