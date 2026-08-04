---
title: MapEntry
slug: MapEntry-class
---

A key/value pair representing an entry in a [Map].

The [Map] interface contains various methods that can inspect or modify the map based on entry objects.
```dart
final map = {'1': 'A', '2': 'B'};
map.addEntries([
 MapEntry('3', 'C'),
 MapEntry('4', 'D'),
]);
print(map); // {1: A, 2: B, 3: C, 4: D}
```

Do not extend or implement the `MapEntry` class. If the Dart language introduces value types, the `MapEntry` class will be changed to such a type, and will likely no longer be able to be implemented or extended by classes.

## 构造函数

### new

```dart
const MapEntry(K key, V value)
```

Creates an entry with [key] and [value].

## 实例属性

### key
The key of the entry.

```dart
final map = {'theKey': 'theValue'}; // Map<String, String>
var entry = map.entries.first; // MapEntry<String, String>
print(entry.key); // 'theKey'
```

### value
The value associated to [key] in a map.

```dart
final map = {'theKey': 'theValue'}; // Map<String, String>
var entry = map.entries.first; // MapEntry<String, String>
print(entry.value); // 'theValue'
```

## 实例方法

### toString

```dart
String toString()
```

String representation intended for debugging only.

Not guaranteed to be stable over time.

