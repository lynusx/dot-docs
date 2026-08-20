---
title: MapView
slug: MapView-class
---

对某个实现了 [Map] 的类的包装，只暴露 `Map` 的成员。

一个简单的包装类，将所有 `Map` 成员委托给构造函数中提供的 map。

是 [UnmodifiableMapView] 等委托式 map 实现的基类。

## 构造函数

### new

```dart
const MapView(Map<K, V> map)
```

创建一个将操作转发给 [map] 的视图。
