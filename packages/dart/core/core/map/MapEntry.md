---
title: MapEntry
slug: MapEntry-class
---

一个键/值对，表示 [Map] 中的一个条目。

[Map] 接口包含多种可以根据条目对象来检查或修改映射的方法。

```dart
final map = {'1': 'A', '2': 'B'};
map.addEntries([
 MapEntry('3', 'C'),
 MapEntry('4', 'D'),
]);
print(map); // {1: A, 2: B, 3: C, 4: D}
```

不要扩展或实现 `MapEntry` 类。如果 Dart 语言引入值类型，`MapEntry` 类将被改为这样的类型，届时很可能无法再被类扩展或实现。

## 构造函数

### new

```dart
const MapEntry(K key, V value)
```

创建一个包含 [key] 和 [value] 的条目。

## 实例属性

### key

条目的键。

```dart
final map = {'theKey': 'theValue'}; // Map<String, String>
var entry = map.entries.first; // MapEntry<String, String>
print(entry.key); // 'theKey'
```

### value

映射中与 [key] 关联的值。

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

仅用于调试的字符串表示形式。

不保证长期保持稳定。
