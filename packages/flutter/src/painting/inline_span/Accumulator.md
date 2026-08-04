---
title: Accumulator
slug: Accumulator-class
---

Mutable wrapper of an integer that can be passed by reference to track a value across a recursive stack.

## 构造函数

### new

```dart
Accumulator([int _value = 0])
```

[Accumulator] may be initialized with a specified value, otherwise, it will initialize to zero.

## 实例属性

### value
no setter
The integer stored in this [Accumulator].

## 实例方法

### increment

```dart
void increment(int addend)
```

Increases the [value] by the `addend`.

