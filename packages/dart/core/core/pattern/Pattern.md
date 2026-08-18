---
title: Pattern
slug: Pattern-class
---

用于在字符串内进行基本搜索的接口。

## 实例方法

### allMatches

```dart
Iterable<Match> allMatches(String string, [int start = 0])
```

反复对字符串匹配此模式。

如果提供了 [start]，匹配将从该索引处开始。

返回的可迭代对象会惰性地在 [string] 中查找此模式的所有不重叠匹配。如果用户只请求第一个匹配项，此函数不应计算所有可能的匹配。

匹配的查找方式是：反复查找模式在字符串中的第一个匹配位置，最初从 [start] 开始，之后从上一次匹配的结束位置开始（但总是至少比上一次匹配的 _起始_ 位置晚一个位置，以防模式匹配到空子字符串）。

```dart
RegExp exp = RegExp(r'(\w+)');
var str = 'Dash is a bird';
Iterable<Match> matches = exp.allMatches(str, 8);
for (final Match m in matches) {
  String match = m[0]!;
  print(match);
}
```

该示例的输出为：

```
a
bird
```

### matchAsPrefix

```dart
Match? matchAsPrefix(String string, [int start = 0])
```

将此模式与 `string` 的开头进行匹配。

如果模式匹配 [string] 中从 [start] 开始的子字符串，返回一个匹配结果；如果模式在该位置不匹配，返回 `null`。

[start] 必须是非负数，且不大于 `string.length`。

```dart
final string = 'Dash is a bird';

var regExp = RegExp(r'bird');
var match = regExp.matchAsPrefix(string, 10); // Match found.

regExp = RegExp(r'bird');
match = regExp.matchAsPrefix(string); // null
```
