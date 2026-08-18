---
title: bool
slug: bool-class
---

保留字 `true` 和 `false` 表示的对象是此类仅有的两个实例。

类如果试图继承或实现 bool，将产生编译期错误。

## 构造函数

### fromEnvironment

```dart
const bool.fromEnvironment(String name, {bool defaultValue = false})
```

编译配置环境中 [name] 对应的布尔值。

编译配置环境由编译或运行 Dart 程序的外部工具提供，本质上是一组字符串键到其关联字符串值的映射。同一个程序中，与某个 [name] 关联的字符串值（或没有值这一事实）在所有对 [String.fromEnvironment]、[int.fromEnvironment]、`bool.fromEnvironment` 和 [bool.hasEnvironment] 的调用中必须保持一致。可以使用 [String.fromEnvironment] 直接访问字符串值。

该构造函数会将 [name] 关联的字符串值解析为布尔值，其解析方式等同于 [`bool.tryParse(value)`][bool.tryParse]，也就是说只接受字符串 `"true"` 和 `"false"`。

如果编译配置环境中没有与 [name] 关联的值，或者关联的字符串值既不是 `"true"` 也不是 `"false"`，构造函数调用的结果将是 [defaultValue] 布尔值，其默认值为 `false`。

结果等价于：

```dart template:expression
(const String.fromEnvironment(name) == "true")
    || ((const String.fromEnvironment(name) != "false") && defaultValue)
```

示例：

```dart
const bool loggingEnabled = bool.fromEnvironment("logging");
```

要检查某个值是否存在，请使用 [bool.hasEnvironment]。示例：

```dart
const bool? yesNoMaybe = bool.hasEnvironment("optionalFlag")
    ? bool.fromEnvironment("optionalFlag")
    : null;
```

要接受 `"true"` 或 `"false"` 之外的其他字符串，请直接使用 [String.fromEnvironment] 构造函数。示例：

```dart
const isLoggingOn = (const String.fromEnvironment("logging") == "on");
```

此构造函数只有以 `const` 方式调用时才保证有效。在某些运行时能访问编译器选项的平台上，非常量调用也可能有效，但大多数提前编译（AOT）的平台不具备这类信息。

### hasEnvironment

```dart
const bool.hasEnvironment(String name)
```

[name] 是否在编译配置环境中被声明。

编译配置环境由编译或运行 Dart 程序的外部工具提供，本质上是一组字符串键到其关联字符串值的映射。同一个程序中，与某个 [name] 关联的字符串值（或没有值这一事实）在所有对 [String.fromEnvironment]、[int.fromEnvironment]、`bool.fromEnvironment` 和 [bool.hasEnvironment] 的调用中必须保持一致。

如果 [name] 在编译配置环境中有关联的值，该构造函数求值为 `true`，否则为 `false`。如果存在关联的值，可以使用 `const String.fromEnvironment(name)` 访问该值；否则，已知 `String.fromEnvironment(name, defaultValue: someString)` 会求值为给定的 `defaultValue`。

[String.fromEnvironment]、[int.fromEnvironment] 和 [bool.fromEnvironment] 构造函数总是分别产生 [String]、[int] 或 [bool]，这是构造函数所要求的。多数情况下，某个 [name] 在配置环境中没有对应关联值，仅仅意味着代码应该回退到默认行为，而同类型的默认值通常就能完美表达这一点。

但在某些情况下，用另一种类型的值（通常是 `null`）来表示"未做选择"会更合适。此时可以先用该构造函数检查是否存在某个值，再决定是否使用其他 `fromEnvironment` 构造函数。示例：

```dart
const int? indentOverride = bool.hasEnvironment("indent-override")
    ? int.fromEnvironment("indent-override")
    : null;
void indentLines(List<String> lines, int indentation) {
  int actualIndentation = indentOverride ?? indentation;
  // ... 对 lines 做一些处理。
}
```

这种模式允许编译配置为程序提供一个覆盖值，也允许不提供，程序则可以区分"显式提供了某个值"和"完全没有提供值"这两种情况。

另一个使用场景是：只有在某个所需值可用时才执行额外操作。示例：

```dart
const Logger? logger = bool.hasEnvironment("logging-id")
    ? Logger(id: String.fromEnvironment("logging-id"))
    : null;
```

此构造函数只有以 `const` 方式调用时才保证有效。在某些运行时能访问编译器选项的平台上，非常量调用也可能有效，但大多数提前编译（AOT）的平台不具备这类信息。

## 静态方法

### parse

```dart
bool parse(String source, {bool caseSensitive = true})
```

将 [source] 解析为布尔字面量，可选择是否区分大小写。

如果 [caseSensitive] 为 `true`（默认值），唯一接受的输入是字符串 `"true"` 和 `"false"`，分别返回结果 `true` 和 `false`。

如果 [caseSensitive] 为 `false`，则 `"true"` 和 `"false"` 这两个词的任意大小写字母组合都会被接受，效果等同于先将输入转为小写。

如果 [source] 字符串不包含有效的布尔字面量，将抛出 [FormatException]。

与其抛出 [FormatException] 后立即捕获，不如改用 [tryParse] 来处理可能的解析错误。

示例：

```dart
print(bool.parse('true')); // true
print(bool.parse('false')); // false
print(bool.parse('TRUE')); // 抛出 FormatException
print(bool.parse('TRUE', caseSensitive: false)); // true
print(bool.parse('FALSE', caseSensitive: false)); // false
print(bool.parse('NO')); // 抛出 FormatException
print(bool.parse('YES')); // 抛出 FormatException
print(bool.parse('0')); // 抛出 FormatException
print(bool.parse('1')); // 抛出 FormatException
```

### tryParse

```dart
bool? tryParse(String source, {bool caseSensitive = true})
```

将 [source] 解析为布尔字面量，可选择是否区分大小写。

如果 [caseSensitive] 为 `true`（默认值），唯一接受的输入是字符串 `"true"` 和 `"false"`，分别返回结果 `true` 和 `false`。

如果 [caseSensitive] 为 `false`，则 `"true"` 和 `"false"` 这两个词的任意大小写字母组合都会被接受，效果等同于先将输入转为小写。

如果 [source] 字符串不包含有效的布尔字面量，返回 `null`。

如果可以确定输入有效，请使用 [bool.parse]，以避免处理可能出现的 `null` 结果。

示例：

```dart
print(bool.tryParse('true')); // true
print(bool.tryParse('false')); // false
print(bool.tryParse('TRUE')); // null
print(bool.tryParse('TRUE', caseSensitive: false)); // true
print(bool.tryParse('FALSE', caseSensitive: false)); // false
print(bool.tryParse('NO')); // null
print(bool.tryParse('YES')); // null
print(bool.tryParse('0')); // null
print(bool.tryParse('1')); // null
```

## 实例方法

### toString

```dart
String toString()
```

`true` 返回 `"true"`，`false` 返回 `"false"`。

## 操作符

### &

```dart
bool operator &(bool other)
```

此值与 [other] 的逻辑合取（"与"运算）。

如果 this 和 [other] 都为 `true`，返回 `true`；否则返回 `false`。

### ^

```dart
bool operator ^(bool other)
```

此值与 [other] 的逻辑异或（"异或"运算）。

返回 this 和 [other] 是否恰好一个为 `true`、一个为 `false`（即二者不完全相同）。

### |

```dart
bool operator |(bool other)
```

此值与 [other] 的逻辑析取（"或"运算）。

如果 this 或 [other] 任意一个为 `true`，返回 `true`；否则返回 `false`。
