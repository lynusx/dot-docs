---
title: KeySet
slug: KeySet-class
---

一组可用作 [Map] 中键的 [KeyboardKey]。

一个键集合包含同时按下以表示某个快捷键的按键。

这是对 [Set] 的一层简单封装，但将相等性比较从"同一性比较"改为"内容比较"，因此包含相同按键的两个不同实例集合会被判定为相等。

另请参阅：

- [ShortcutManager]，它使用 [LogicalKeySet]（[KeySet] 的子类）来定义其按键映射。

## 构造函数

### new

```dart
KeySet(T key1, [T? key2, T? key3, T? key4])
```

用于创建最多包含四个按键的 [KeySet] 的构造函数。

若需要包含超过四个按键的集合，请使用 [KeySet.fromSet]。

同一个 [KeyboardKey] 不能在集合中出现多次。

### fromSet

```dart
KeySet.fromSet(Set<T> keys)
```

通过一组 [KeyboardKey] 创建一个 [KeySet]。

将 `keys` 集合传给该对象后不要再修改它。

`keys` 集合不能为空。

## 实例属性

### keys

无 setter
返回该 [KeySet] 中 [KeyboardKey] 的一份副本。
