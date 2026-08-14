---
title: BitField
slug: BitField-class
---

基于枚举（或其他值实现了 "index" 的类）构建的 BitField。

枚举中只有前 62 个值可以用作索引。

编译为 JavaScript 时，不支持此类。

## 构造函数

### new

```dart
BitField(int length)
```

创建一个所有位均为零的位域。

给定的 length 值最多为 62。

### filled

```dart
BitField.filled(int length, bool value)
```

创建一个用特定值填充的位域。

如果 value 参数为 true，则所有位都填充为 1；否则，所有位都填充为 0。

给定的 length 值最多为 62。

## 实例方法

### reset

```dart
void reset([bool value = false])
```

将所有位设置为给定的值。

如果 value 为 true，则所有位都设置为 1；否则，所有位都设置为 0。默认将所有位设置为 0。

## 操作符

### []

```dart
bool operator [](T index)
```

返回给定索引处的位是否被设置为 1。

### []=

```dart
void operator []=(T index, bool value)
```

将给定索引处的位设置为给定的值。

如果 value 为 true，则给定索引处的位被设置为 1；否则设置为 0。
