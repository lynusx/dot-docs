---
title: String
slug: String-class
---

一段 UTF-16 代码单元序列。

字符串主要用于表示文本。一个字符可以由多个码点表示，每个码点又由一个或两个代码单元组成。例如，巴布亚新几内亚国旗字符需要四个代码单元来表示两个码点，但应被当作单个字符处理："🇵🇬"。不支持该国旗字符的平台可能会改为显示字母 "PG"。如果交换这两个码点的顺序，就会变成瓜德罗普国旗 "🇬🇵"（"GP"）。

字符串可以是单行或多行的。单行字符串使用匹配的单引号或双引号书写，多行字符串使用三重引号书写。以下都是合法的 Dart 字符串：

```dart
'Single quotes';
"Double quotes";
'Double quotes in "single" quotes';
"Single quotes in 'double' quotes";

'''A
multiline
string''';

"""
Another
multiline
string""";
```

字符串是不可变的。虽然无法修改字符串本身，但可以对字符串执行操作以创建一个新字符串：

```dart
const string = 'Dart is fun';
print(string.substring(0, 4)); // 'Dart'
```

可以使用加号（`+`）运算符拼接字符串：

```dart
const string = 'Dart ' + 'is ' + 'fun!';
print(string); // 'Dart is fun!'
```

相邻的字符串字面量会被自动拼接：

```dart
const string = 'Dart ' 'is ' 'fun!';
print(string); // 'Dart is fun!'
```

可以使用 `${}` 在字符串内插入 Dart 表达式的值。求值对象为标识符时，可以省略花括号：

```dart
const string = 'dartlang';
print('$string has ${string.length} letters'); // dartlang has 8 letters
```

字符串由一串 Unicode UTF-16 代码单元表示，可通过 [codeUnitAt] 或 [codeUnits] 成员访问：

```dart
const string = 'Dart';
final firstCodeUnit = string.codeUnitAt(0);
print(firstCodeUnit); // 68，即 U+0044，对应字符 'D' 的码点。
final allCodeUnits = string.codeUnits;
print(allCodeUnits); // [68, 97, 114, 116]
```

可以通过索引运算符访问各个代码单元的字符串表示：

```dart
const string = 'Dart';
final charAtIndex = string[0];
print(charAtIndex); // 'D'
```

字符串的字符以 UTF-16 编码。对 UTF-16 解码会合并代理对，从而得到 Unicode 码点。Dart 沿用了与 Go 类似的术语，用 “rune” 表示一个代表 Unicode 码点的整数。使用 [runes] 属性即可获取字符串的 rune 序列：

```dart
const string = 'Dart';
final runes = string.runes.toList();
print(runes); // [68, 97, 114, 116]
```

对于基本多文种平面（第 0 平面）之外、由代理对组成的字符，[runes] 会合并该代理对并返回一个整数。例如，音乐高音谱号字符（'𝄞'，rune 值为 0x1D11E）由一对 UTF-16 代理项组成：`0xD834` 和 `0xDD1E`。使用 [codeUnits] 会返回这对代理项，而使用 `runes` 则返回它们的合并值：

```dart
const clef = '\u{1D11E}';
for (final item in clef.codeUnits) {
  print(item.toRadixString(16));
  // d834
  // dd1e
}
for (final item in clef.runes) {
  print(item.toRadixString(16)); // 1d11e
}
```

`String` 类不能被继承或实现，尝试这样做会产生编译期错误。

## 其他资源

- [StringBuffer]：用于高效地增量构建字符串。
- [RegExp]：用于处理正则表达式。
- [字符串与正则表达式](https://dart.dev/libraries/dart-core#strings-and-regular-expressions)

## 构造函数

### fromCharCode

```dart
String.fromCharCode(int charCode)
```

分配一个包含指定 [charCode] 的新字符串。

如果 [charCode] 可以用单个 UTF-16 代码单元表示，新字符串就只包含单个代码单元；否则 [length] 为 2，且这些代码单元构成一个代理对。参见 [fromCharCodes] 的文档。

允许创建仅包含代理对一半的 [String]。

### fromCharCodes

```dart
String.fromCharCodes(Iterable<int> charCodes, [int start = 0, int? end])
```

分配一个包含指定 [charCodes] 的新字符串。

[charCodes] 既可以是 UTF-16 代码单元，也可以是 rune。如果某个字符码值是 16 位，会被当作代码单元使用：

```dart
final string = String.fromCharCodes([68]);
print(string); // D
```

如果某个字符码值超过 16 位，会被拆分为一个代理对：

```dart
final clef = String.fromCharCodes([0x1D11E]);
clef.codeUnitAt(0); // 0xD834
clef.codeUnitAt(1); // 0xDD1E
```

如果提供了 [start] 和 [end]，则只使用 [charCodes] 中从 `start` 到 `end`（不含 `end`）位置的值。`start` 和 `end` 的值必须满足 `0 <= start <= end`。如果省略 [start]，默认为零，即 [charCodes] 的起始位置；如果省略 [end]，则包含 [start] 之后的所有字符码。如果 [charCodes] 没有到达 [end]、甚至没有到达 [start] 对应的元素，指定的字符码序列可能会短于 `end - start`，甚至为空。

### fromEnvironment

```dart
const String.fromEnvironment(String name, {String defaultValue = ""})
```

编译配置环境声明中 [name] 对应的值。

编译配置环境由编译或运行 Dart 程序的外部工具提供，它是一组从字符串键映射到关联字符串值的集合。在单个程序中，与某个 [name] 关联的字符串值（或没有关联值这一事实）在所有对 `String.fromEnvironment`、[int.fromEnvironment]、[bool.fromEnvironment] 和 [bool.hasEnvironment] 的调用中必须保持一致。

调用此构造函数的结果是与键 [name] 关联的字符串。如果没有与 [name] 关联的值，结果则改为 [defaultValue] 字符串，其默认值为空字符串。

查找值的示例：

```dart
const String.fromEnvironment("defaultFloo", defaultValue: "no floo")
```

要检查某个值是否存在，请使用 [bool.hasEnvironment]。示例：

```dart
const maybeDeclared = bool.hasEnvironment("maybeDeclared")
    ? String.fromEnvironment("maybeDeclared")
    : null;
```

在单个程序中，与某个 [name] 关联的字符串值（或没有关联值这一事实）在所有对 `String.fromEnvironment`、[int.fromEnvironment]、[bool.fromEnvironment] 和 [bool.hasEnvironment] 的调用中必须保持一致。

此构造函数只保证在以 `const` 方式调用时可正常工作。在某些平台上，如果能在运行时访问编译器选项，也可能以非常量方式调用；但大多数提前编译（ahead-of-time）的平台不具备这类信息。

编译配置环境与 POSIX 进程的环境变量并不相同。在原生平台上，可以通过 `dart:io` 库中的 `Platform.environment` 访问后者。

## 实例属性

### codeUnits

no setter
此字符串 UTF-16 代码单元组成的一个不可修改列表。

### hashCode

no setter
根据字符串的代码单元派生出的哈希码。

它与 [operator ==] 兼容：具有相同代码单元序列的字符串拥有相同的哈希码。

### isEmpty

no setter
此字符串是否为空。

### isNotEmpty

no setter
此字符串是否非空。

### length

no setter
字符串的长度。

返回此字符串中 UTF-16 代码单元的数量。如果字符串包含基本多文种平面（第 0 平面）之外的字符，[runes] 的数量可能会更少：

```dart
'Dart'.length;          // 4
'Dart'.runes.length;    // 4

var clef = '\u{1D11E}';
clef.length;            // 2
clef.runes.length;      // 1
```

### runes

no setter
此字符串 Unicode 码点组成的一个 [Iterable]。

如果字符串包含代理对，此迭代器会将其合并后作为单个整数返回。未配对的代理项会被当作有效的 16 位代码单元处理。

## 实例方法

### codeUnitAt

```dart
int codeUnitAt(int index)
```

返回给定 [index] 处的 16 位 UTF-16 代码单元。

### compareTo

```dart
int compareTo(String other)
```

将此字符串与 [other] 比较。

如果 `this` 排在 `other` 之前，返回负值；如果 `this` 排在 `other` 之后，返回正值；如果 `this` 与 `other` 等价，返回零。

排序方式与两个字符串首个不同位置的代码单元的顺序一致。如果一个字符串是另一个字符串的前缀，较短的字符串排在较长的字符串之前。如果两个字符串内容完全相同，则在排序上视为等价。此排序不检查 Unicode 等价性，比较区分大小写。

```dart
var relation = 'Dart'.compareTo('Go');
print(relation); // < 0
relation = 'Go'.compareTo('Forward');
print(relation); // > 0
relation = 'Forward'.compareTo('Forward');
print(relation); // 0
```

### contains

```dart
bool contains(Pattern other, [int startIndex = 0])
```

此字符串是否包含与 [other] 匹配的内容。

示例：

```dart
const string = 'Dart strings';
final containsD = string.contains('D'); // true
final containsUpperCase = string.contains(RegExp(r'[A-Z]')); // true
```

如果提供了 [startIndex]，此方法只在该索引处或其后进行匹配：

```dart
const string = 'Dart strings';
final containsD = string.contains(RegExp('D'), 0); // true
final caseSensitive = string.contains(RegExp(r'[A-Z]'), 1); // false
```

[startIndex] 不能为负数，也不能大于 [length]。

### endsWith

```dart
bool endsWith(String other)
```

此字符串是否以 [other] 结尾。

例如：

```dart
const string = 'Dart is open source';
print(string.endsWith('urce')); // true
```

### indexOf

```dart
int indexOf(Pattern pattern, [int start = 0])
```

返回此字符串中从 [start]（含）开始，[pattern] 首次匹配出现的位置：

```dart
const string = 'Dartisans';
print(string.indexOf('art')); // 1
print(string.indexOf(RegExp(r'[A-Z][a-z]'))); // 0
```

如果找不到匹配，返回 -1：

```dart
const string = 'Dartisans';
string.indexOf(RegExp(r'dart')); // -1
```

[start] 必须为非负数，且不大于 [length]。

### lastIndexOf

```dart
int lastIndexOf(Pattern pattern, [int? start])
```

此字符串中 [pattern] 最后一次匹配出现的起始位置。

从 [start] 开始向后搜索，查找匹配该模式的内容：

```dart
const string = 'Dartisans';
print(string.lastIndexOf('a')); // 6
print(string.lastIndexOf(RegExp(r'a(r|n)'))); // 6
```

如果在此字符串中找不到 [pattern]，返回 -1。

```dart
const string = 'Dartisans';
print(string.lastIndexOf(RegExp(r'DART'))); // -1
```

如果省略 [start]，从字符串末尾开始搜索。如果提供了 [start]，其值必须为非负数，且不大于 [length]。

### padLeft

```dart
String padLeft(int width, [String padding = ' '])
```

如果此字符串短于 [width]，在其左侧进行填充。

返回一个新字符串：对于长度不足 [width] 的每个差值位置，在此字符串前面添加一次 [padding]。

```dart
const string = 'D';
print(string.padLeft(4)); // '   D'
print(string.padLeft(2, 'x')); // 'xD'
print(string.padLeft(4, 'y')); // 'yyyD'
print(string.padLeft(4, '>>')); // '>>>>>>D'
```

如果 [width] 已经小于或等于 `this.length`，则不添加任何填充。负数 `width` 会被当作零处理。

如果 [padding] 的长度不为 1，结果的长度将不等于 `width`。这在填充内容是表示单个字符的较长字符串时会很有用，例如 `"&nbsp;"` 或 `"\u{10002}`"。这种情况下，使用者应自行确保 `this.length` 是该字符串长度的正确度量。

### padRight

```dart
String padRight(int width, [String padding = ' '])
```

如果此字符串短于 [width]，在其右侧进行填充。

返回一个新字符串：对于长度不足 [width] 的每个差值位置，在此字符串后面追加一次 [padding]。

```dart
const string = 'D';
print(string.padRight(4)); // 'D    '
print(string.padRight(2, 'x')); // 'Dx'
print(string.padRight(4, 'y')); // 'Dyyy'
print(string.padRight(4, '>>')); // 'D>>>>>>'
```

如果 [width] 已经小于或等于 `this.length`，则不添加任何填充。负数 `width` 会被当作零处理。

如果 [padding] 的长度不为 1，结果的长度将不等于 `width`。这在填充内容是表示单个字符的较长字符串时会很有用，例如 `"&nbsp;"` 或 `"\u{10002}`"。这种情况下，使用者应自行确保 `this.length` 是该字符串长度的正确度量。

### replaceAll

```dart
String replaceAll(Pattern from, String replace)
```

将所有匹配 [from] 的子串替换为 [replace]。

创建一个新字符串，其中所有匹配 [from] 的非重叠子串（即 `from.allMatches(thisString)` 迭代到的子串）都被替换为字面字符串 [replace]。

```dart
'resume'.replaceAll(RegExp(r'e'), 'é'); // 'résumé'
```

请注意，[replace] 字符串不会被解释求值。如果替换内容依赖于匹配结果（例如依赖 [RegExp] 的捕获组），请改用 [replaceAllMapped] 方法。

### replaceAllMapped

```dart
String replaceAllMapped(
  Pattern from,
  String Function(Match match) replace,
)
```

将所有匹配 [from] 的子串替换为计算得到的字符串。

创建一个新字符串，其中所有匹配 [from] 的非重叠子串（即 `from.allMatches(thisString)` 迭代到的子串）都被替换为对相应 [Match] 对象调用 [replace] 得到的结果。

与替换字符串始终相同的 [replaceAll] 不同，此方法可用于将匹配内容替换为依赖该匹配的新内容。

调用 [replace] 函数时会传入模式生成的 [Match]，其返回结果将作为替换内容。

以下定义的函数使用 [replaceAllMapped] 将字符串中的每个单词转换为简化版的 “猪拉丁文”（pig latin）：

```dart
String pigLatin(String words) => words.replaceAllMapped(
    RegExp(r'\b(\w*?)([aeiou]\w*)', caseSensitive: false),
    (Match m) => "${m[2]}${m[1]}${m[1]!.isEmpty ? 'way' : 'ay'}");

final result = pigLatin('I have a secret now!');
print(result); // 'Iway avehay away ecretsay ownay!'
```

### replaceFirst

```dart
String replaceFirst(Pattern from, String to, [int startIndex = 0])
```

创建一个新字符串，将首次出现的 [from] 替换为 [to]。

从 [startIndex] 开始，在此字符串中查找 [from] 的首次匹配，并创建一个将该匹配替换为字符串 [to] 的新字符串。

示例：

```dart
'0.0001'.replaceFirst(RegExp(r'0'), ''); // '.0001'
'0.0001'.replaceFirst(RegExp(r'0'), '7', 1); // '0.7001'
```

### replaceFirstMapped

```dart
String replaceFirstMapped(
  Pattern from,
  String replace(Match match), [
  int startIndex = 0,
])
```

替换此字符串中首次出现的 [from]。

```dart
const string = 'Dart is fun';
print(string.replaceFirstMapped(
    'fun', (m) => 'open source')); // Dart is open source

print(string.replaceFirstMapped(
    RegExp(r'\w(\w*)'), (m) => '<${m[0]}-${m[1]}>')); // <Dart-art> is fun
```

返回一个新字符串：内容与此字符串相同，只是从 [startIndex] 开始的首次 [from] 匹配，被替换为对该匹配对象调用 [replace] 的结果。

[startIndex] 必须为非负数，且不大于 [length]。

### replaceRange

```dart
String replaceRange(int start, int? end, String replacement)
```

将从 [start] 到 [end] 的子字符串替换为 [replacement]。

创建一个等价于以下写法的新字符串：

```dart
this.substring(0, start) + replacement + this.substring(end)
```

示例：

```dart
const string = 'Dart is fun';
final result = string.replaceRange(8, null, 'open source');
print(result); // Dart is open source
```

[start] 和 [end] 索引必须指定此字符串的一个有效范围，即 `0 <= start <= end <= this.length`。如果 [end] 为 `null`，默认为 [length]。

### split

```dart
List<String> split(Pattern pattern)
```

在与 [pattern] 匹配的位置拆分字符串，并返回子字符串列表。

按 [Pattern.allMatches] 的方式，查找此字符串中 `pattern` 的所有匹配，并返回各匹配之间、第一个匹配之前，以及最后一个匹配之后的子字符串组成的列表。

```dart
const string = 'Hello world!';
final splitted = string.split(' ');
print(splitted); // [Hello, world!];
```

如果模式与此字符串完全不匹配，结果始终是只包含原字符串的列表。

如果 [pattern] 是一个 [String]，则始终满足以下等式：

```dart
string.split(pattern).join(pattern) == string
```

如果字符串开头存在一个空匹配，其之前的空子字符串不会包含在结果中；如果字符串末尾存在一个空匹配，其之后的空子字符串不会包含在结果中。如果某个匹配为空，且紧跟在前一个匹配之后（即起始位置正是前一个匹配的结束位置），则这两个匹配之间的空子字符串不会包含在结果中。

```dart
const string = 'abba';
final re = RegExp(r'b*');
// re.allMatches(string) 会找到四个匹配：
// * 第一个 "a" 之前的空匹配。
// * "bb" 的匹配。
// * "bb" 之后、第二个 "a" 之前的空匹配。
// * 第二个 "a" 之后的空匹配。
print(string.split(re)); // [a, a]
```

出现在字符串开头、结尾，或紧跟在另一个匹配之后的非空匹配不会被特殊处理，会在结果中产生空子字符串：

```dart
const string = 'abbaa';
final splitted = string.split('a'); // ['', 'bb', '', '']
```

如果此字符串是空字符串，且 `pattern` 能匹配空字符串，结果会是空列表，因为首尾空匹配前后的空字符串不会被包含（如果模式不匹配，结果仍是只包含原始空字符串的列表 `[""]`）。

```dart
const string = '';
print(string.split('')); // []
print(string.split('a')); // []
```

使用空模式进行拆分，会将字符串拆分为单代码单元字符串。

```dart
const string = 'Pub';
print(string.split('')); // [P, u, b]

// 等价于：
var codeUnitStrings = [
  for (final unit in string.codeUnits) String.fromCharCode(unit)
];
print(codeUnitStrings); // [P, u, b]
```

拆分发生在 UTF-16 代码单元边界处，而非 rune（Unicode 码点）边界处：

```dart
// 由两个代码单元、但只由一个 rune 组成的字符串。
const string = '\u{1D11E}';
final splitted = string.split('');
print(splitted); // ['\ud834', '\udd1e'] —— 2 个未配对的代理值
```

要获取字符串中各个 rune 组成的字符串列表，不应使用 split。可以改为按如下方式获取每个 rune 对应的字符串：

```dart
const string = '\u{1F642}';
for (final rune in string.runes) {
  print(String.fromCharCode(rune));
}
```

### splitMapJoin

```dart
String splitMapJoin(
  Pattern pattern, {
  String Function(Match)? onMatch,
  String Function(String)? onNonMatch,
})
```

拆分字符串，转换各部分内容，再将它们组合成一个新字符串。

[pattern] 用于拆分字符串并分隔各个匹配。此字符串上 [pattern] 的 [Pattern.allMatches] 所得到的每个匹配都会被视为一个匹配项，而一个匹配的结束处（或字符串起始处）到下一个匹配的起始处（或字符串结束处）之间的子字符串，会被视为未匹配部分。（与 [split] 不同，此方法不会省略开头或结尾的空匹配，所有匹配及其间的部分都会被包含在内。）

每个匹配都会通过调用 [onMatch] 转换为字符串。如果省略 [onMatch]，则直接使用匹配到的子字符串。

每个未匹配部分都会通过调用 [onNonMatch] 转换为字符串。如果省略 [onNonMatch]，则直接使用未匹配的子字符串本身。

随后，所有转换得到的部分会被拼接成结果字符串。

```dart
final result = 'Eats shoots leaves'.splitMapJoin(RegExp(r'shoots'),
    onMatch: (m) => '${m[0]}', // （或者完全不传 onMatch）
    onNonMatch: (n) => '*');
print(result); // *shoots*
```

### startsWith

```dart
bool startsWith(Pattern pattern, [int index = 0])
```

此字符串是否以匹配 [pattern] 的内容开头。

```dart
const string = 'Dart is open source';
print(string.startsWith('Dar')); // true
print(string.startsWith(RegExp(r'[A-Z][a-z]'))); // true
```

如果提供了 [index]，此方法会检查从该索引开始的子字符串是否以匹配 [pattern] 的内容开头：

```dart
const string = 'Dart';
print(string.startsWith('art', 0)); // false
print(string.startsWith('art', 1)); // true
print(string.startsWith(RegExp(r'\w{3}'), 2)); // false
```

[index] 不能为负数，也不能大于 [length]。

如果 [index] 大于零且该正则表达式不是多行模式，包含 '^' 的 [RegExp] 将不会匹配。该模式作用于整个字符串，而不会先从 [index] 处提取子字符串再进行匹配：

```dart
const string = 'Dart';
print(string.startsWith(RegExp(r'^art'), 1)); // false
print(string.startsWith(RegExp(r'art'), 1)); // true
```

### substring

```dart
String substring(int start, [int? end])
```

此字符串中从 [start]（含）到 [end]（不含）的子字符串。

示例：

```dart
const string = 'dartlang';
var result = string.substring(1); // 'artlang'
result = string.substring(1, 4); // 'art'
```

[start] 和 [end] 都必须为非负数，且不大于 [length]；如果提供了 [end]，其值必须大于或等于 [start]。

### toLowerCase

```dart
String toLowerCase()
```

将此字符串中的所有字符转换为小写。

如果字符串已经全部为小写，此方法返回 `this`。

```dart
'ALPHABET'.toLowerCase(); // 'alphabet'
'abc'.toLowerCase(); // 'abc'
```

此函数使用与语言无关的 Unicode 映射，因此只在部分语言中有效。

### toUpperCase

```dart
String toUpperCase()
```

将此字符串中的所有字符转换为大写。

如果字符串已经全部为大写，此方法返回 `this`。

```dart
'alphabet'.toUpperCase(); // 'ALPHABET'
'ABC'.toUpperCase(); // 'ABC'
```

此函数使用与语言无关的 Unicode 映射，因此只在部分语言中有效。

### trim

```dart
String trim()
```

去除所有前导和尾随空白字符后的字符串。

如果字符串包含前导或尾随空白字符，会返回一个不含前导和尾随空白字符的新字符串：

```dart
final trimmed = '\tDart is fun\n'.trim();
print(trimmed); // 'Dart is fun'
```

否则，返回原字符串本身：

```dart
const string1 = 'Dart';
final string2 = string1.trim(); // 'Dart'
print(identical(string1, string2)); // true
```

空白字符由 Unicode 的 White_Space 属性（6.2 版或更高版本中定义）以及 BOM 字符 0xFEFF 定义。

以下是根据 Unicode 6.3 版本得到的可被去除的字符列表：

```plaintext
    0009..000D    ; White_Space # Cc   <control-0009>..<control-000D>
    0020          ; White_Space # Zs   SPACE
    0085          ; White_Space # Cc   <control-0085>
    00A0          ; White_Space # Zs   NO-BREAK SPACE
    1680          ; White_Space # Zs   OGHAM SPACE MARK
    2000..200A    ; White_Space # Zs   EN QUAD..HAIR SPACE
    2028          ; White_Space # Zl   LINE SEPARATOR
    2029          ; White_Space # Zp   PARAGRAPH SEPARATOR
    202F          ; White_Space # Zs   NARROW NO-BREAK SPACE
    205F          ; White_Space # Zs   MEDIUM MATHEMATICAL SPACE
    3000          ; White_Space # Zs   IDEOGRAPHIC SPACE

    FEFF          ; BOM                ZERO WIDTH NO_BREAK SPACE
```

Unicode 的部分较新版本不再将 U+0085 视为空白字符。它是否会被去除，取决于系统所使用的 Unicode 版本。

### trimLeft

```dart
String trimLeft()
```

去除所有前导空白字符后的字符串。

与 [trim] 类似，但只去除前导空白字符。

```dart
final string = ' Dart '.trimLeft();
print(string); // 'Dart '
```

### trimRight

```dart
String trimRight()
```

去除所有尾随空白字符后的字符串。

与 [trim] 类似，但只去除尾随空白字符。

```dart
final string = ' Dart '.trimRight();
print(string); // ' Dart'
```

## 操作符

### *

```dart
String operator *(int times)
```

通过将此字符串与自身重复拼接多次来创建一个新字符串。

`str * n` 的结果等价于 `str + str + ...`（n 次）`... + str`。

```dart
const string = 'Dart';
final multiplied = string * 3;
print(multiplied); // 'DartDartDart'
```

如果 [times] 为零或负数，返回空字符串。

### +

```dart
String operator +(String other)
```

通过将此字符串与 [other] 拼接来创建一个新字符串。

示例：

```dart
const string = 'dart' + 'lang'; // 'dartlang'
```

### ==

```dart
bool operator ==(Object other)
```

[other] 是否为具有相同代码单元序列的 `String`。

此方法逐个比较两个字符串的代码单元，不检查 Unicode 等价性。例如，以下两个字符串都表示字符串 'Amélie'，但由于编码方式不同，它们并不相等：

```dart
'Am\xe9lie' == 'Ame\u{301}lie'; // false
```

第一个字符串将 'é' 编码为单个 Unicode 代码单元（同时也是单个 rune），而第二个字符串则将其编码为 'e' 加上组合重音字符 '◌́'。

### []

```dart
String operator [](int index)
```

给定 [index] 处的字符（作为单代码单元的 [String]）。

返回的字符串恰好表示一个 UTF-16 代码单元，它可能是代理对中的一半。代理对的单个成员是无效的 UTF-16 字符串：

```dart
var clef = '\u{1D11E}';
// 以下均表示无效的 UTF-16 字符串。
clef[0].codeUnits;      // [0xD834]
clef[1].codeUnits;      // [0xDD1E]
```

此方法等价于 `String.fromCharCode(this.codeUnitAt(index))`。
</content>
