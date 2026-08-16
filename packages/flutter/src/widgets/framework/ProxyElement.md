---
title: ProxyElement
slug: ProxyElement-class
---

以 [ProxyWidget] 作为其配置的 [Element]。

## 构造函数

### new

```dart
ProxyElement(Widget widget)
```

为子类初始化字段。

## 实例方法

### notifyClients

```dart
void notifyClients(covariant ProxyWidget oldWidget)
```

通知其他对象，与此元素关联的组件已发生变化。

在 [update] 期间（通过 [updated]）调用，此时与该元素关联的组件已经变更，但该元素尚未重建。

### updated

```dart
void updated(covariant ProxyWidget oldWidget)
```

在 [widget] 发生变化时，于构建期间调用。

默认情况下会调用 [notifyClients]。子类可以重写此方法，以避免不必要地调用 [notifyClients]（例如，当新旧组件等价时）。
