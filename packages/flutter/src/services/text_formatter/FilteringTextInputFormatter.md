---
title: FilteringTextInputFormatter
slug: FilteringTextInputFormatter-class
---

一个 [TextInputFormatter]，通过将匹配（或不匹配）特定模式的字符替换为给定的 [replacementString]，来阻止这些字符被插入。

在新的 [TextEditingValue] 中，被过滤掉的字符会被替换为 [replacementString]（默认为空字符串），当前的 [TextEditingValue.selection] 和 [TextEditingValue.composing] 区域也会随之调整，以适配这一替换。

此格式化器通常用于匹配新 [TextEditingValue] 中可能反复出现的 [Pattern]。它不会完全拒绝新的 [TextEditingValue]；当给定的 [filterPattern] 匹配失败时，它会回退到当前的 [TextEditingValue]。可以考虑改用其他 [TextInputFormatter]，比如：

```dart
// _pattern is a RegExp or other Pattern object
TextInputFormatter.withFunction(
  (TextEditingValue oldValue, TextEditingValue newValue) {
    return _pattern.hasMatch(newValue.text) ? newValue : oldValue;
  },
),
```

用于根据针对整个字符串的谓词来接受/拒绝新的输入。举例来说，[FilteringTextInputFormatter] 通常不应搭配含有位置匹配符（`^` 或 `$`）的 [RegExp] 使用，因为这类模式通常是用来匹配整个字符串的。

### iOS 上的引号字符

在过滤单引号（`'`）或双引号（`"`）字符时请注意，iOS 默认键盘实际上会插入这些字符的特殊方向变体（单引号对应 `‘` 和 `’`，双引号对应 `“` 和 `”`）。为了支持 iOS，建议在正则表达式中包含这三种变体。

## 构造函数

### new

```dart
FilteringTextInputFormatter(
  Pattern filterPattern, {
  required bool allow,
  String replacementString = '',
})
```

创建一个格式化器，用给定的 [replacementString] 替换被禁止的模式。

如果 [allow] 为 true，则过滤模式是一份允许列表（allow list），字符必须匹配该模式才会被接受。另请参阅 [FilteringTextInputFormatter.allow()] 构造函数。

如果 [allow] 为 false，则过滤模式是一份拒绝列表（deny list），匹配该模式的字符会被拒绝。另请参阅 [FilteringTextInputFormatter.deny] 构造函数。

### allow

```dart
FilteringTextInputFormatter.allow(
  Pattern filterPattern, {
  String replacementString = '',
})
```

创建一个格式化器，只允许匹配某个模式的字符。

### deny

```dart
FilteringTextInputFormatter.deny(
  Pattern filterPattern, {
  String replacementString = '',
})
```

创建一个格式化器，阻止匹配某个模式的字符。

## 静态属性

### digitsOnly

一个只接受数字 `[0-9]` 的 [TextInputFormatter]。

### singleLineFormatter

一个强制输入为单行的 [TextInputFormatter]。

## 实例属性

### allow

该模式是否为允许列表。

为 true 时，[filterPattern] 表示一份允许列表：字符必须匹配该过滤条件才会被允许。

为 false 时，[filterPattern] 表示一份拒绝列表：匹配该过滤条件的字符会被禁止。

### filterPattern

用于在传入的 [TextEditingValue] 中匹配或替换内容的 [Pattern]。

该模式的行为取决于 [allow] 属性。如果为 true，则这是一份允许列表，指定字符必须匹配才会被接受的模式；否则，这是一份拒绝列表，指定字符必须不匹配才会被接受的模式。

{@tool snippet}
通常该模式是一个正则表达式，例如：

```dart
FilteringTextInputFormatter onlyDigits = FilteringTextInputFormatter.allow(RegExp(r'[0-9]'));
```

{@end-tool}

{@tool snippet}
如果模式只是单个字符，也可以使用由 [String] 构成的模式：

```dart
FilteringTextInputFormatter noTabs = FilteringTextInputFormatter.deny('\t');
```

{@end-tool}

### replacementString

用于替换被禁止模式的字符串。

对于拒绝列表（[allow] 为 false），[filterPattern] 的每处匹配都会被替换为这个字符串。如果 [filterPattern] 一次能匹配多个字符，那么可能会出现多个字符被替换成单个 [replacementString] 实例的情况。

对于允许列表（[allow] 为 true），[filterPattern] 各处匹配之间的字符序列会被作为一个整体一并替换，与该序列中字符的数量无关。

举例来说，假设 [filterPattern] 就是字母 "o"，应用于初始值为 "Into The Woods" 的文本字段，[replacementString] 设为 `*`。

如果 [allow] 为 true，结果将会是 "*o*oo*"。每一段不匹配该模式的字符序列，都会被替换为自己单独的一份替换字符串，与该序列中有多少字符无关。

如果 [allow] 为 false，结果将会是 "Int* the W**ds"。每处匹配的序列都会被替换，每个 "o" 都会分别匹配该模式。

如果模式是 [RegExp] `o+`，那么在 [allow] 为 true 的情况下结果相同；但在 [allow] 为 false 的情况下，结果会是 "Int* the W*ds"（两个 "o" 被替换为单次出现的替换字符串），因为两个 "o" 会被该模式同时匹配。

在应用文本替换之后，过滤器可能会调整文本的选区和组字区域，使其依然覆盖同一段文本。举例来说，如果模式是 `o+`，且最后一个字符 "s" 处于选中状态："Into The Wood|s|"，那么结果会是 "Into The W*d|s|"，选区仍然围绕同一个字符 "s"，尽管它现在已经是第 12 个字符。

如果选区（或组字区域）的某个端点严格位于被禁止的模式内部（例如 "Into The |Wo|ods"），该端点会被移动到替换字符串的末尾（如果模式是 `o+`，且原始文本和选区为 "Into The |Wo|ods"，结果会变为 "Into The |W*|ds"）。
