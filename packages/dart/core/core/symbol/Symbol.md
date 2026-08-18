---
title: Symbol
slug: Symbol-class
---

供镜像（mirror）、调用（invocation）和 [Function.apply] 使用的不透明名称。

## 构造函数

### new

```dart
const Symbol(String name)
```

构造一个表示指定名称的新 [Symbol]。

由相等的 [name] 字符串创建的符号本身也相等。如果符号使用 `const` 创建，则具有相同 [name] 字符串的符号会被规范化，成为同一个对象。

有些 [name] 字符串创建的符号，也可以通过符号字面量创建，或者在 Dart 程序运行期间隐式创建，例如通过 [Object.noSuchMethod] 创建。

如果 [name] 是不以下划线开头的单个 Dart 标识符，或者是一个限定标识符（多个标识符用 `.` 分隔），或者是一个不同于 `unary-` 的用户可定义运算符名称（即 "`+`"、"`-`"、"`*`"、"`/`"、"`%`"、"`~/`"、"`&`"、"`|`"、"`^`"、"`~`"、"`<<`"、"`>>`"、"`>>>`"、"`<`"、"`<=`"、"`>`"、"`>=`"、"`==`"、"`[]`" 或 "`[]=`" 之一），那么 `Symbol(name)` 的结果将等于在 [name] 内容前加上 `#` 所创建的符号字面量，并且 `const Symbol(name)` 与该符号字面量是同一个对象。也就是说，`#foo == Symbol("foo")`，且 `identical(#foo, const Symbol("foo"))`。

如果 [name] 是一个不以下划线开头、后跟 `=` 的单个标识符，那么该符号是一个设置器名称，可以等于 [Object.noSuchMethod] 调用中的 [Invocation.memberName]。

私有符号字面量（如 `#_foo`）无法通过符号构造函数创建。类似 `const Symbol("_foo")` 这样的符号不等于任何符号字面量，也不等于任何由 `noSuchMethod` 引入的源码名称符号。

```dart
assert(Symbol("foo") == Symbol("foo"));
assert(Symbol("foo") == #foo);
assert(identical(const Symbol("foo"), const Symbol("foo")));
assert(identical(const Symbol("foo"), #foo));
assert(Symbol("[]=") == #[]=);
assert(identical(const Symbol("[]="), #[]=));
assert(Symbol("foo.bar") == #foo.bar);
assert(identical(const Symbol("foo.bar"), #foo.bar));
```

创建的实例重写了 [Object.==]。

## 静态属性

### empty

空符号。

空符号是没有库声明的库的名称，也是无名构造函数的基础名称。

### unaryMinus

对应一元负号运算符名称的符号。

## 实例属性

### hashCode

no setter
返回与 [operator==] 兼容的哈希码。

相等的符号具有相同的哈希码。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

名称字符串相等（`==`）的符号彼此相等。

表示库私有名称的符号，还需要表示来自同一个库的名称，才视为相等。
