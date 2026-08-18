---
title: RuneIterator
slug: RuneIterator-class
---

用于读取 Dart 字符串中 rune（表示 Unicode 码点的整数）的 [Iterator]。

## 构造函数

### new

```dart
RuneIterator(String string)
```

创建一个位于字符串起始位置的迭代器。

### at

```dart
RuneIterator.at(String string, int index)
```

创建一个位于字符串第 [index] 个代码单元之前的迭代器。

创建时没有 [current] 值。调用 [moveNext] 会将从 [index] 处开始的 rune 作为当前值，调用 [movePrevious] 则会将紧邻 [index] 之前结束的 rune 作为当前值。

[index] 所在位置不能位于代理对（surrogate pair）中间。

## 实例属性

### current

no setter
字符串中从当前位置开始的 rune（表示 Unicode 码点的整数）。

如果没有当前码点，该值为 -1。

### currentAsString

no setter
包含当前 rune 的字符串。

对于基本多文种平面之外的 rune，该字符串长度为 2，包含两个代码单元。

如果没有 [current] 值，返回空字符串。

### currentSize

no setter
构成当前 rune 的代码单元数量。

如果没有当前 rune（即 [current] 为 -1），返回零。

### rawIndex

no setter
当前 rune 在字符串中的起始位置。

如果没有当前 rune（即 [current] 为 -1），返回 -1。

### rawIndex

将迭代器重置到字符串中指定索引处的 rune。

将 [rawIndex] 设置为负数，或设置为大于等于 `string.length` 的值，均属于错误；将其设置在代理对中间同样属于错误。

将位置设置到字符串末尾意味着没有当前 rune。

### string

正在被迭代的字符串。

## 实例方法

### moveNext

```dart
bool moveNext()
```

移动到下一个码点。

如果存在下一个码点，返回 `true` 并更新 [current]；否则返回 `false`，此时没有当前码点。

### movePrevious

```dart
bool movePrevious()
```

移回上一个码点。

如果存在上一个码点，返回 `true` 并更新 [current]；否则返回 `false`，此时没有当前码点。

### reset

```dart
void reset([int rawIndex = 0])
```

将迭代器重置到字符串中给定的索引处。

重置后 [current] 值处于未设置状态。必须调用 [moveNext] 才能使该位置处的 rune 成为当前值，或调用 [movePrevious] 使该位置之前的最后一个 rune 成为当前值。

[rawIndex] 必须为非负数，且不大于 `string.length`；同时不能是代理对中后一个代理单元的索引。
