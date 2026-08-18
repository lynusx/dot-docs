---
title: Match
slug: Match-class
---

在字符串中搜索得到的结果。

[Pattern] 的匹配方法（[Pattern.allMatches] 和 [Pattern.matchAsPrefix]）会返回一个 `Match` 或 `Match` 对象的 [Iterable]。

以下示例在 [String] 中查找 [RegExp] 的所有匹配项，并迭代返回的 `Match` 对象可迭代集合。

```dart
final regExp = RegExp(r'(\w+)');
const string = 'Parse my string';
final matches = regExp.allMatches(string);
for (final m in matches) {
  String match = m[0]!;
  print(match);
}
```

该示例的输出为：

```
Parse
my
string
```

某些模式（尤其是正则表达式）可能会记录参与匹配的子字符串，这些子字符串在 `Match` 对象中被称为 _分组（groups）_。有些模式可能永远没有任何分组，此时它们的匹配结果的 [groupCount] 始终为零。

## 实例属性

### end

no setter
匹配项最后一个字符之后在字符串中的索引位置。

### groupCount

no setter
返回匹配中捕获分组的数量。

某些模式可能会捕获用于计算完整匹配的输入部分，这就是捕获分组的数量，也是 [group] 方法允许传入的最大参数值。

### input

no setter
计算此匹配所依据的字符串。

### pattern

no setter
用于在 [input] 中搜索的模式。

### start

no setter
匹配项在字符串中开始的索引位置。

## 实例方法

### group

```dart
String? group(int group)
```

给定 [group] 匹配到的字符串。

如果 [group] 为 0，返回该模式的完整匹配结果。

如果模式在此次匹配中没有为该分组赋值，结果可能为 `null`。

```dart import:convert

final string = '[00:13.37] This is a chat message.';
final regExp = RegExp(r'^\[\s*(\d+):(\d+)\.(\d+)\]\s*(.*)$');
final match = regExp.firstMatch(string)!;
final message = jsonEncode(match.group(0)!); // '[00:13.37] This is a chat message.'
final hours = jsonEncode(match.group(1)!); // '00'
final minutes = jsonEncode(match.group(2)!); // '13'
final seconds = jsonEncode(match.group(3)!); // '37'
final text = jsonEncode(match.group(4)!); // 'This is a chat message.'
```

### groups

```dart
List<String?> groups(List<int> groupIndices)
```

给定索引列表所对应的分组列表。

该列表包含对 [groupIndices] 中每个索引调用 [group] 所返回的字符串。

```dart import:convert

final string = '[00:13.37] This is a chat message.';
final regExp = RegExp(r'^\[\s*(\d+):(\d+)\.(\d+)\]\s*(.*)$');
final match = regExp.firstMatch(string)!;
final message = jsonEncode(match.groups([1, 2, 3, 4]));
// ['00','13','37','This is a chat message.']
```

## 操作符

### []

```dart
String? operator [](int group)
```

给定 [group] 匹配到的字符串。

如果 [group] 为 0，返回该模式的匹配结果。

[Match.group] 的简写别名。
