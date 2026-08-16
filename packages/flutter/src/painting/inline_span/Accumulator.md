---
title: Accumulator
slug: Accumulator-class
---

对整数的一个可变包装，可通过引用传递，用于在递归调用栈中追踪一个值。

## 构造函数

### new

```dart
Accumulator([int _value = 0])
```

[Accumulator] 可用指定的值初始化，否则将初始化为零。

## 实例属性

### value

无设置器
存储在此 [Accumulator] 中的整数。

## 实例方法

### increment

```dart
void increment(int addend)
```

将 [value] 增加 `addend`。
