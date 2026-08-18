---
title: core
slug: core-library
---

为每个 Dart 程序提供内置类型、集合及其他核心功能。

此库会被自动导入。

此库中的部分类（如 [String] 和 [num]）支撑 Dart 的内置数据类型；另一些类（如 [List] 和 [Map]）提供用于管理对象集合的数据结构；还有一些类表示常用的数据类型，例如 URI、日期和时间，以及错误信息。

## 数字与布尔值

[int] 和 [double] 分别支撑 Dart 内置的数值类型：整数与双精度浮点数。[bool] 类型的对象取值为 true 或 false。这些类型的变量可以通过字面量来构造：

```dart
int meaningOfLife = 42;
double valueOfPi  = 3.141592;
bool visible      = true;
```

## 字符串与正则表达式

[String] 是不可变的，表示一串字符序列。

```dart
String shakespeareQuote = "All the world's a stage, ...";
```

[StringBuffer] 提供了一种高效构造字符串的方式。

```dart
var moreShakespeare = StringBuffer();
moreShakespeare.write('And all the men and women ');
moreShakespeare.write('merely players; ...');
```

[String] 和 [StringBuffer] 类实现了字符串拆分、拼接等字符串处理功能。

```dart
bool isPalindrome(String text) => text == text.split('').reversed.join();
```

[RegExp] 实现了 Dart 正则表达式，它提供了一套在文本中匹配模式的语法。例如，下面这个正则表达式匹配包含一个或多个数字的子字符串：

```dart
var numbers = RegExp(r'\d+');
```

Dart 正则表达式与 JavaScript 正则表达式拥有相同的语法和语义。JavaScript 正则表达式的规范可参见 <http://ecma-international.org/ecma-262/5.1/#sec-15.10>。

## 集合

`dart:core` 库提供了基本的集合类型，例如 [List]、[Map] 和 [Set]。

[List] 是一个有序的对象集合，具有长度属性。List 有时也被称为数组。当需要通过索引访问对象时，可以使用 [List]。

```dart
var superheroes = ['Batman', 'Superman', 'Harry Potter'];
```

[Set] 是一个无序的、元素唯一的集合。无法通过索引（位置）高效地获取其中的某一项。向集合中添加一个已存在的元素不会产生任何效果。

```dart
var villains = {'Joker'};
print(villains.length); // 1
villains.addAll(['Joker', 'Lex Luthor', 'Voldemort']);
print(villains.length); // 3
```

[Map] 是一个无序的键值对集合，其中每个键只能出现一次。Map 有时也被称为关联数组，因为它把键关联到某个值，以便快速检索。当需要通过唯一标识符访问对象时，可以使用 [Map]。

```dart
var sidekicks = {'Batman': 'Robin',
                 'Superman': 'Lois Lane',
                 'Harry Potter': 'Ron and Hermione'};
```

除了这些类之外，`dart:core` 还包含 [Iterable]，这是一个定义了对象集合常见功能的接口，例如对集合中每个元素执行某个函数、对每个元素应用某种测试、获取某个对象，以及确定元素数量等。

[List] 和 [Set] 都实现了 [Iterable]，[Map] 的键和值也使用了 [Iterable]。

如需了解其他类型的集合，请参阅 `dart:collection` 库。

## 日期与时间

使用 [DateTime] 表示一个时间点，使用 [Duration] 表示一段时间跨度。

可以通过构造函数创建 [DateTime] 对象，也可以解析格式正确的字符串来创建。

```dart
var now = DateTime.now();
var berlinWallFell = DateTime(1989, 11, 9);
var moonLanding = DateTime.parse("1969-07-20");
```

通过指定各个时间单位来创建 [Duration] 对象。

```dart
var timeRemaining = const Duration(hours: 56, minutes: 14);
```

除了 [DateTime] 和 [Duration] 之外，`dart:core` 还包含用于测量经过时间的 [Stopwatch] 类。

## Uri

[Uri] 对象表示一个统一资源标识符（URI），用于标识某个资源，例如网络上的资源。

```dart
var dartlang = Uri.parse('http://dartlang.org/');
```

## 错误

[Error] 类表示运行时发生的错误。该类的子类表示各种具体的错误类型。

## 其他文档

有关如何使用内置类型的更多信息，请参阅 [Built-in Types](https://dart.dev/language/built-in-types)（内置类型）。

此外，也可以查看 [`dart:core` 简介](https://dart.dev/libraries/dart-core)，了解此库中类型的更多内容。

[Dart 语言规范](https://dart.dev/resources/language/spec)提供了技术细节。

{@category Core}
