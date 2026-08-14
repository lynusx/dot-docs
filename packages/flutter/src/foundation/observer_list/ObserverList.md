---
title: ObserverList
slug: ObserverList-class
---

一个针对观察者模式优化的列表，适用于观察者数量较少的场景。

当 [contains] 调用次数远多于 [add] 和 [remove] 调用次数时，可以考虑使用 [ObserverList] 而不是 [List]。

此类的 [iterator] 会按每个项目被添加的顺序，将其包含在内——即使同一项目被多次添加，也会相应地多次出现。

如果观察者数量较多，请考虑改用 [HashedObserverList]。它的迭代语义略有不同，但用途类似，在观察者数量较多时效率更高。

另请参阅：

- [HashedObserverList]，适用于观察者数量较多场景的优化列表。

## 实例方法

### add

```dart
void add(T item)
```

将一个项目添加到此列表末尾。

该操作具有常数时间复杂度。

### clear

```dart
void clear()
```

移除 [ObserverList] 中的所有项目。

### remove

```dart
bool remove(T item)
```

从列表中移除一个项目。

该操作相对于列表项目数量的时间复杂度为 O(N)。

返回该项目此前是否存在于列表中。

### toList

```dart
List<T> toList({bool growable = true})
```

override
创建一个包含 [ObserverList] 中所有元素的 List。

重写了 [Iterable] 的默认实现，以减少分配次数。
