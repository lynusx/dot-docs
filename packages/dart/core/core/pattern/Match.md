---
title: Match
slug: Match-class
---

A result from searching within a string.

A `Match` or an [Iterable] of `Match` objects is returned from the [Pattern] matching methods ([Pattern.allMatches] and [Pattern.matchAsPrefix]).

The following example finds all matches of a [RegExp] in a [String] and iterates through the returned iterable of `Match` objects.
```dart
final regExp = RegExp(r'(\w+)');
const string = 'Parse my string';
final matches = regExp.allMatches(string);
for (final m in matches) {
  String match = m[0]!;
  print(match);
}
```
The output of the example is:
```
Parse
my
string
```
Some patterns, regular expressions in particular, may record substrings that were part of the matching. These are called _groups_ in the `Match` object. Some patterns may never have any groups, and their matches always have zero [groupCount].

## 实例属性

### end
no setter
The index in the string after the last character of the match.

### groupCount
no setter
Returns the number of captured groups in the match.

Some patterns may capture parts of the input that was used to compute the full match. This is the number of captured groups, which is also the maximal allowed argument to the [group] method.

### input
no setter
The string on which this match was computed.

### pattern
no setter
The pattern used to search in [input].

### start
no setter
The index in the string where the match starts.

## 实例方法

### group

```dart
String? group(int group)
```

The string matched by the given [group].

If [group] is 0, returns the entire match of the pattern.

The result may be `null` if the pattern didn't assign a value to it as part of this match.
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

A list of the groups with the given indices.

The list contains the strings returned by [group] for each index in [groupIndices].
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

The string matched by the given [group].

If [group] is 0, returns the match of the pattern.

Short alias for [Match.group].

