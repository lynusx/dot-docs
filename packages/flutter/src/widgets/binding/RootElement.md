---
title: RootElement
slug: RootElement-class
---

元素树（element tree）的根节点。

这个元素类是 [RootWidget] 的实例化结果。它只能用作 [Element] 树的根节点（不能被挂载到另一个 [Element] 上，其父节点必须为 null）。

在典型用法中，它会通过调用 [RootWidget.attach] 为某个 [RootWidget] 实例化。这种用法下，它通常是由 [runApp] 创建的 [WidgetsFlutterBinding] 单例中的启动逻辑来实例化的。

## 构造函数

### new

```dart
RootElement(Widget widget)
```

为给定的 [RootWidget] 创建一个 [RootElement]。
