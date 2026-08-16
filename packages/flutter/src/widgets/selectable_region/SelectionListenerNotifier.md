---
title: SelectionListenerNotifier
slug: SelectionListenerNotifier-class
---

当 [SelectionListener] 下的选区发生变化时通知监听器。

此对象通常被提供给一个 [SelectionListener]。

## 实例属性

### registered

无 setter
此 [SelectionListenerNotifier] 是否已注册到某个 [SelectionListener]。

### selection

无 setter
拥有此通知器的 [SelectionListener] 下选区的详细信息。

如果此通知器尚未注册到任何 [SelectionListener]，则抛出异常。可以使用 [registered] 检查通知器是否已注册到 [SelectionListener]。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

override
每当 [SelectionListener] 下选区的 [SelectionGeometry] 发生变化时调用监听器。

可以使用 [removeListener] 移除监听器。
