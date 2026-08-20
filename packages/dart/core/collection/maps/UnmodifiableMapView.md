---
title: UnmodifiableMapView
slug: UnmodifiableMapView-class
---

不允许修改的 [Map] 视图。

一个对 `Map` 的包装，将所有成员转发给构造函数中提供的 map，但会修改该 map 的操作除外——这些操作会改为抛出异常。

```dart
final baseMap = <int, String>{1: 'Mars', 2: 'Mercury', 3: 'Venus'};
final unmodifiableMapView = UnmodifiableMapView(baseMap);

// Remove an entry from the original map.
baseMap.remove(3);
print(unmodifiableMapView); // {1: Mars, 2: Mercury}

unmodifiableMapView.remove(1); // Throws.
```
