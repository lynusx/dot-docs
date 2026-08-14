---
title: HashedObserverList
slug: HashedObserverList-class
---

一个针对观察者模式优化的列表，适用于观察者数量较多的场景。

对于观察者数量较少的场景（例如少于 10 个），请改用 [ObserverList]。

此类的迭代语义与 [ObserverList] 略有不同。此类在 [iterator] 中只会返回某个项目一次，无论该项目被添加过多少次；不过，该项目必须被移除相同的次数才会停止出现在 [iterator] 中。返回顺序按项目首次被添加的顺序排列。

另请参阅：

- [ObserverList]，适用于观察者数量较少场景的快速列表。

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

移除 [HashedObserverList] 中的所有项目。

### remove

```dart
bool remove(T item)
```

从列表中移除一个项目。

该操作具有常数时间复杂度。

返回该项目此前是否存在于列表中。

### toList

```dart
List<T> toList({bool growable = true})
```

override
创建一个包含 [HashedObserverList] 中所有元素的 List。

重写了 [Iterable] 的默认实现，以减少分配次数。
