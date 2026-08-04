---
title: MapView
slug: MapView-class
---

Wrapper around a class that implements [Map] that only exposes `Map` members.

A simple wrapper that delegates all `Map` members to the map provided in the constructor.

Base for delegating map implementations like [UnmodifiableMapView].

## 构造函数

### new

```dart
const MapView(Map<K, V> map)
```

Creates a view which forwards operations to [map].

