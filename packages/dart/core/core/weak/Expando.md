---
title: Expando
slug: Expando-class
---

[Expando] 允许为对象添加新属性。

不适用于数字、字符串、布尔值、记录（record）、`null`、`dart:ffi` 指针、`dart:ffi` 结构体或 `dart:ffi` 联合体。

对象变得不可访问后，`Expando` 不会继续持有已添加的属性值。

由于总是可以创建一个与现有数字相同的新数字，这意味着数字上的 expando 属性永远不可能被释放。为避免这个问题，数字不允许添加 expando 属性。同样的道理也适用于字符串、布尔值和 `null`，它们的字面量在多次出现时也会得到相同的值。此外，记录同样不能添加 expando 属性，因为记录没有明确定义的持久性标识。

其他类没有此限制，即使是编译时常量对象也不例外。但为编译时常量添加 expando 属性时要小心，因为它们将永远存活。

## 构造函数

### new

```dart
Expando([String? name])
```

创建一个新的 [Expando]。可选的 name 参数仅用于调试目的；使用相同名称创建两个不同的 [Expando] 时，会得到两个分别作用于所用对象不同属性上的 [Expando]。

## 实例属性

### name

传给构造函数的、此 [Expando] 的名称。

如果构造函数未传入名称，则该值为 `null`。

## 实例方法

### toString

```dart
String toString()
```

Expando 重写后的 toString 方法。

## 操作符

### []

```dart
T? operator [](Object object)
```

获取此 [Expando] 在给定对象上的属性值。

如果该对象尚未被扩展，结果为 `null`。

该对象不能是数字、字符串、布尔值、记录、`null`、`dart:ffi` 指针、`dart:ffi` 结构体或 `dart:ffi` 联合体。

### []=

```dart
void operator []=(Object object, T? value)
```

将此 [Expando] 在给定对象上的属性值设置为 [value]。

将属性值设为 `null` 即可有效移除该属性。

该对象不能是数字、字符串、布尔值、记录、`null`、`dart:ffi` 指针、`dart:ffi` 结构体或 `dart:ffi` 联合体。
