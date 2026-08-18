---
title: Iterator
slug: Iterator-class
---

用于从一个对象中逐个获取条目的接口。

for-in 结构在底层透明地使用 `Iterator` 来判断迭代是否结束，并获取每个条目（或称 _元素_）。

如果在迭代过程中被迭代的对象发生变化，其行为是未指定的。

`Iterator` 最初位于第一个元素之前。因此，在访问第一个元素之前，必须先用 [moveNext] 将迭代器前进，使其指向第一个元素。如果没有剩余元素，[moveNext] 返回 false，之后再调用 [moveNext] 也都会返回 false。

不能在调用 [moveNext] 之前访问 [current] 值，也不能在某次调用 [moveNext] 返回 false 之后访问它。

`Iterator` 的典型用法如下：

```dart
var it = obj.iterator;
while (it.moveNext()) {
  use(it.current);
}
```

**另请参阅：** [`dart:core` 简介](https://dart.dev/libraries/dart-core) 中的 [迭代](https://dart.dev/libraries/dart-core#iteration)。

## 实例属性

### current

no setter
当前元素。

如果迭代器尚未移动到第一个元素（[moveNext] 尚未被调用），或者迭代器已经移动到 [Iterable] 最后一个元素之后（[moveNext] 已返回 false），那么 [current] 是未指定的。在这种情况下，[Iterator] 可能抛出异常，也可能返回该迭代器特定的默认值。

即使底层集合发生变化，`current` 获取器也应保持其值不变，直至下一次调用 [moveNext]。在成功调用 `moveNext` 之后，用户无需缓存当前值，可以持续从迭代器中读取它。

```dart
final colors = ['blue', 'yellow', 'red'];
var colorsIterator = colors.iterator;
while (colorsIterator.moveNext()) {
  print(colorsIterator.current);
}
```

该示例的输出为：

```
blue
yellow
red
```

## 实例方法

### moveNext

```dart
bool moveNext()
```

将迭代器前进到本次迭代的下一个元素。

应在读取 [current] 之前调用。如果 `moveNext` 调用返回 `true`，[current] 将保存本次迭代的下一个元素，直到 `moveNext` 再次被调用。如果调用返回 `false`，说明没有更多元素了，不应再使用 [current]。

在 [moveNext] 已经返回 `false` 之后再次调用它是安全的，但它必须持续返回 `false`，且不能产生任何其他效果。

调用 `moveNext` 可能因多种原因抛出异常，包括底层集合发生并发改动。如果发生这种情况，该迭代器可能处于不一致的状态，其后续行为（包括读取 [current] 的效果）是未指定的。

```dart
final colors = ['blue', 'yellow', 'red'];
final colorsIterator = colors.iterator;
print(colorsIterator.moveNext()); // true
print(colorsIterator.moveNext()); // true
print(colorsIterator.moveNext()); // true
print(colorsIterator.moveNext()); // false
```
