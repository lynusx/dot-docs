---
title: FocusOrder
slug: FocusOrder-class
---

[OrderedTraversalPolicy] 遍历所使用的所有排序方式的基类。

{@template flutter.widgets.FocusOrder.comparable}
只有相同类型的排序方式之间才可以比较。如果同一个 [FocusTraversalGroup] 中的一组组件所含的排序方式彼此之间不可比较，将会触发断言，因为这类键之间的排序未定义。要避免这种冲突，可以使用 [FocusTraversalGroup] 将排序方式相似的组件分到同一组。

重写时必须重写 [FocusOrder.doCompare]，而不是 [FocusOrder.compareTo]——后者会调用 [FocusOrder.doCompare] 来完成实际的比较。
{@endtemplate}

另请参阅：

- [FocusTraversalGroup]：将组件树层级中位于其下方的 [Focus] 节点分组，并为其施加遍历策略的组件。
- [FocusTraversalOrder]：为组件子树指定排序方式，供 [OrderedTraversalPolicy] 使用的组件。
- [NumericFocusOrder]：使用 `double` 来描述顺序的焦点排序方式。
- [LexicalFocusOrder]：为 [FocusTraversalOrder] 组件指定基于字符串词法顺序的焦点排序方式。

## 构造函数

### new

```dart
const FocusOrder()
```

抽象的 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例方法

### compareTo

```dart
int compareTo(FocusOrder other)
```

override
将本对象与另一个 [Comparable] 进行比较。

重写 [FocusOrder] 时，应实现 [doCompare] 而不是这个函数来完成实际的比较。

返回值类似 [Comparator]，用于比较 `this` 与 [other]：如果 `this` 排在 [other] 之前则返回负整数，排在其后则返回正整数，二者顺序相同则返回零。

[other] 参数必须是可与本对象比较的值。

### doCompare

```dart
int doCompare(covariant FocusOrder other)
```

由 [compareTo] 调用、用于比较顺序的子类实现。

该参数保证与本对象的 [runtimeType] 相同。

如果本对象在排序中位于 `other` 参数之前，该方法应返回负数；如果位于其后，则应返回正数。返回零会使系统回退到 [OrderedTraversalPolicy.secondary] 定义的次要排序方式。
