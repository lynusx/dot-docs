---
title: RegExpMatch
slug: RegExpMatch-class
---

一个正则表达式匹配结果。

正则表达式匹配是 [Match] 的一种。它们还提供了获取命名捕获分组名称的能力，以及按名称（而非索引）获取命名捕获分组匹配结果的能力。

示例：

```dart
const pattern =
    r'^\[(?<Time>\s*((?<hour>\d+)):((?<minute>\d+))\.((?<second>\d+)))\]'
    r'\s(?<Message>\s*(.*)$)';

final regExp = RegExp(
  pattern,
  multiLine: true,
);

const multilineText = '[00:13.37] This is a first message.\n'
    '[01:15.57] This is a second message.\n';

RegExpMatch regExpMatch = regExp.firstMatch(multilineText)!;
print(regExpMatch.groupNames.join('-')); // hour-minute-second-Time-Message.
final time = regExpMatch.namedGroup('Time'); // 00:13.37
final hour = regExpMatch.namedGroup('hour'); // 00
final minute = regExpMatch.namedGroup('minute'); // 13
final second = regExpMatch.namedGroup('second'); // 37
final message =
    regExpMatch.namedGroup('Message'); // This is the first message.
final date = regExpMatch.namedGroup('Date'); // Undefined `Date`, throws.

Iterable<RegExpMatch> matches = regExp.allMatches(multilineText);
for (final m in matches) {
  print(m.namedGroup('Time'));
  print(m.namedGroup('Message'));
  // 00:13.37
  // This is the first message.
  // 01:15.57
  // This is the second message.
}
```

## 实例属性

### groupNames

no setter
[pattern] 中命名捕获分组的名称。

## 实例方法

### namedGroup

```dart
String? namedGroup(String name)
```

由名为 [name] 的命名捕获分组捕获到的字符串。

返回标注为 [name] 的捕获分组所匹配到的输入子字符串；如果该捕获分组不属于此次匹配的一部分，则返回 `null`。

[name] 必须是创建此匹配结果所用正则表达式 [pattern] 中某个命名捕获分组的名称，也就是说，该名称必须出现在 [groupNames] 中。
