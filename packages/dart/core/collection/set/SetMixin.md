---
title: SetMixin
slug: SetMixin-typedef
---

```dart
typedef SetMixin<E> = SetBase<E>
```

[Set] 的混入实现。

此类提供了 `Set` 的基础实现，只依赖以下抽象成员：[add]、[contains]、[lookup]、[remove]、[iterator]、[length] 和 [toSet]。

其中一些方法假定 `toSet` 会创建一个可修改的集合。如果将此混入用于一个不可修改的集合（此时 `toSet` 应返回一个不可修改的集合），则需要重新实现 [retainAll]、[union]、[intersection] 和 [difference]。

使用此混入的 `Set` 实现应考虑同时以常数时间实现 `clear`。默认实现的方式是逐个移除所有元素。
