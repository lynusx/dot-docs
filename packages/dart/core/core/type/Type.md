---
title: Type
slug: Type-class
---

类型的运行时表示。

Type 对象用于表示类型，可以通过以下几种方式创建：

- 通过*类型字面量*创建：作为表达式出现的类型名，如 `Type type = int;`；或作为表达式出现的类型变量，如 `Type type = T;`。
- 通过读取对象的运行时类型创建，如 `Type type = o.runtimeType;`。
- 通过 `dart:mirrors` 创建。

Type 对象旨在作为使用 `dart:mirrors` 的入口点。它仅支持两种操作：与其他 Type 对象比较是否相等，以及转换为字符串用于调试。

## 实例属性

### hashCode

no setter
该类型的哈希码，与 [operator==] 保持一致。

## 实例方法

### toString

```dart
String toString()
```

返回表示底层类型的字符串。

该字符串仅用于在调试时向读者提供信息，没有固定的格式保证，[Type] 实例返回的字符串值完全取决于具体实现。

该字符串应保持一致，即同一类型的 `Type` 对象在整个程序运行期间返回相同的字符串。该字符串可能包含也可能不包含与类型声明的源码名称对应的部分，这取决于该类型是否具有源码名称（通过 `dart:mirrors` 可访问的某些类型可能没有）。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断 [other] 是否为表示等价类型的 [Type] 实例。

语言规范决定了哪些类型被视为等价类型。如果两个类型等价，则可以保证它们互为彼此的子类型；但也存在互为子类型却并不等价的情况（例如 `dynamic` 和 `void`，或 `FutureOr<Object>` 和 `Object`）。
