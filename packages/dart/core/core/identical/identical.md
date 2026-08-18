---
title: identical
slug: identical-function
---

```dart
bool identical(Object? a, Object? b)
```

检测两个对象引用是否指向同一个对象。

Dart 中的 _值_（即存储在变量中的内容）是 _对象引用_。同一个对象可以有多个引用。

Dart 对象具有一种标识，它把该对象与其他对象区分开来，即使这些对象在状态上完全相同也是如此。`identical` 函数用于揭示两个对象引用是否指向 _同一个_ 对象。

如果 `identical` 调用返回 `true`，则可以保证这两个参数没有任何办法可以区分。如果返回 `false`，则只能确定这两个参数不是同一个对象。

非常量方式调用生成型（非工厂）构造函数，或对非常量的列表、集合、映射字面量求值，总会创建一个 _新_ 对象，该对象与任何已有对象都不是同一个。

_常量规范化（constant canonicalization）_ 确保两个创建出状态相同的对象的编译期常量表达式，其求值结果也会引用同一个规范实例。示例：

```dart
print(identical(const <int>[1], const <int>[1])); // true
```

整数和浮点数比较特殊，它们完全不允许创建新的实例。如果两个整数相等，它们也总是同一个对象。如果两个浮点数具有相同的二进制表示，它们就是同一个对象（在 web 平台上对 [double.nan] 和 `-0.0` 有一些特殊情况）。

[Record]（记录）值没有 _持久性_ 的标识。这使编译器可以把一个记录拆分成各个部分，之后再重新组装，而不必担心要创建一个具有相同标识的对象。一个记录 _可能_ 与另一个形状相同的记录是同一个对象——前提是所有对应字段都是同一个对象——也可能不是，但它绝不会与其他任何东西是同一个对象。

示例：

```dart
var o = new Object();
var isIdentical = identical(o, new Object()); // false，不同的对象。
isIdentical = identical(o, o); // true，同一个对象。
isIdentical = identical(const Object(), const Object()); // true，常量会被规范化。
isIdentical = identical([1], [1]); // false，不同的新对象。
isIdentical = identical(const [1], const [1]); // true。
isIdentical = identical(const [1], const [2]); // false。
isIdentical = identical(2, 1 + 1); // true，整数会被规范化。

var pair = (1, "a"); // 创建一个记录。
isIdentical = identical(pair, pair); // true 或 false，两者皆有可能。

var pair2 = (1, "a"); // 创建另一个（？）记录。
isIdentical = identical(pair, pair2); // true 或 false，两者皆有可能。

isIdentical = identical(pair, (2, "a")); // false，值不是同一个。
isIdentical = identical(pair, (1, "a", more: true)); // false，形状不同。
```
