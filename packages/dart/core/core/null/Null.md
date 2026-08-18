---
title: Null
slug: Null-class
---

保留字 `null` 表示一个对象，它是此类的唯一实例。

`Null` 类是唯一不实现 `Object` 的类。类试图扩展或实现 [Null] 是一个编译时错误。

Dart 语言包含多个用于处理 `null` 值的专用运算符。例如：

```dart
e1!       // Throws if e1 is null.
e2 ?? e3  // Same as e2, unless e2 is null, then use value of e3
x ??= e4  // Same as x unless x is null, then same as `x = e4`.
e5?.foo() // call `foo` on e5, unless e5 is null.
[...? e6] // spreads e6 into the list literal, unless e6 is null.
```

## 实例方法

### toString

```dart
String toString()
```

返回字符串 `"null"`。
