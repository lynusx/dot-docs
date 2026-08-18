---
title: RegExp
slug: RegExp-class
---

一个正则表达式模式。

正则表达式（简称 regex 或 regexp）由一串字符组成，指定了针对文本 _输入_ 的匹配检查算法。将 regexp 应用于输入文本，结果要么是 regexp 匹配（接受）该文本，要么是该文本被拒绝。当 regexp 匹配文本时，它还会进一步提供 _匹配方式_ 的相关信息。

Dart 正则表达式与 JavaScript 正则表达式具有相同的语法和语义。要进一步了解 JavaScript 正则表达式，请参见 <https://ecma-international.org/ecma-262/9.0/#sec-regexp-regular-expression-objects>。

Dart 通过 [matchAsPrefix] 提供基础的 regexp 匹配算法，用于检查 regexp 是否从指定位置开始匹配输入的一部分。如果 regexp 匹配成功，Dart 会以 [RegExpMatch] 的形式返回匹配的详细信息。

[RegExp] 的所有其他方法都可以基于这个基础的匹配检查构建出来。

regexp 最常见的用途是在输入中 _搜索_ 匹配项。[firstMatch] 方法提供了这一功能，它会在字符串中搜索 regexp 首次匹配的位置。同样，如果找到匹配项，Dart 会以 [RegExpMatch] 的形式返回其详细信息。

以下示例在字符串中查找正则表达式的第一个匹配项。

```dart
RegExp exp = RegExp(r'(\w+)');
String str = 'Parse my string';
RegExpMatch? match = exp.firstMatch(str);
print(match![0]); // "Parse"
```

使用 [allMatches] 查找字符串中正则表达式的所有匹配项。

以下示例查找字符串中正则表达式的所有匹配项。

```dart
RegExp exp = RegExp(r'(\w+)');
String str = 'Parse my string';
Iterable<RegExpMatch> matches = exp.allMatches(str);
for (final m in matches) {
  print(m[0]);
}
```

该示例的输出为：

```
Parse
my
string
```

前面的示例使用了 _原始字符串（raw string）_，这是一种在字符串字面量前加上 `r` 前缀的特殊字符串类型。使用原始字符串可以将字符串中的每个字符（包括 `\` 和 `$`）都视为字面字符处理。每个字符随后都会被传递给 [RegExp] 解析器。应将原始字符串作为 [RegExp] 构造函数的参数。

**性能提示**：正则表达式不会神奇地解决所有问题。任何人都可能写出一个在应用于某些字符串输入时效率低下的 regexp。这种 regexp 在小型或常见输入上往往表现良好，但在大型或不常见的输入上却可能出现病态性能问题。这种不一致的行为使得性能问题在测试中更难被发现。

regexp 在查找文本时，速度不一定比使用 `String` 操作检查字符串更快。regexp 的优势在于能够用极少的字符指定 _相对_ 复杂的模式，这些 regexp 在大多数常见场景中提供了合理的效率。但这种简洁性是以可读性为代价的：由于语法复杂，regexp 无法做到自解释。

Dart 的 regexp 实现了 ECMAScript RegExp 规范。该规范提供了一种既通用又广为人知的 regexp 行为。当将 Dart 编译为 Web 平台时，编译后的代码可以使用浏览器自身的 regexp 实现。

该规范使用 _回溯（backtracking）_ 来定义 ECMAScript 的 regexp 行为。当 regexp 在不同的匹配方式之间可以选择时，它会按照模式中给出的顺序依次尝试每一种方式。例如：`RegExp(r"(foo|bar)baz")` 想要检查 `foo` 或 `bar`，因此它会先检查 `foo`。如果沿这条路径继续匹配却无法匹配输入，regexp 实现就会 _回溯_：它会重置为检查 `foo` 之前的原始状态，忘记之后做过的所有工作，然后尝试下一个选择——在此例中即为 `bar`。

该规范定义了这些选择以及必须尝试它们的顺序。如果一个 regexp 可能以多种方式匹配某个输入，选择的顺序决定了 regexp 返回哪一个匹配结果。常用的 regexp 会安排其匹配选择的顺序，以确保得到特定的结果。ECMAScript regexp 规范限制了 Dart 实现正则表达式的方式：它必须是一种以特定顺序检查各选择的回溯实现。Dart 不能选择其他的 regexp 实现方式，否则 regexp 匹配的行为就会不同。

回溯方法确实有效，但要付出代价。对于某些 regexp 和某些输入，找到一个 _正确_ 的匹配可能需要 _大量_ 尝试。而拒绝一个 regexp _几乎_ 能匹配的输入，可能需要更多的尝试次数。

一种广为人知的危险 regexp 模式，来自像 `*` 这样的量词嵌套：

```dart
var re = RegExp(r"^(a*|b)*c");
print(re.hasMatch("aaaaaaaaaaaaaaaaaaaaaaaaaaaaa"));
```

由于输入不包含所需的 `c`，该 regexp 模式无法匹配全部由 `a` 组成的输入字符串。`(a*|b)*` 匹配所有 `a` 的方式存在 _指数级_ 数量。回溯式的 regexp 实现会在断定这些方式都无法达成完整匹配之前，尝试 _所有_ 这些方式。输入中每增加一个 `a`，regexp 返回 `false` 所需的时间就会翻倍。（当回溯具有这种指数级潜力时，被称为 [“灾难性回溯”](https://www.google.com/search?q=regexp+catastrophic+backtracking)。）

顺序排列的量词提供了另一种危险模式，但它们"只"带来多项式级别的复杂度。

```dart
// Like `\w*-\d`, but check for `b` and `c` in that order.
var re = RegExp(r"^\w*(b)?\w*(c)?\w*-\d");
print(re.hasMatch("a" * 512));
```

同样，该输入不匹配，但 `RegExp` 在得出这一结论之前，必须尝试 _n_<sup>3</sup> 种方式来匹配这 _n_ 个 `a`。将输入长度加倍，会使返回 `false` 所需的时间增加到 _八倍_。随着顺序量词数量的增加，这个指数还会继续增大。

当简化为这样简单的 regexp 时，这两种模式看起来都微不足道。但这些"平凡"的模式常常作为更复杂正则表达式的一部分出现，此时想要发现问题就困难得多。

一般而言，如果某个 regexp 存在 _超线性复杂度_ 的可能性，就可以构造出需要耗费大量时间来搜索的输入。如果将存在此类风险的 regexp 模式应用于用户提供的输入，这些模式就可能被用于 [拒绝服务攻击](https://en.wikipedia.org/wiki/ReDoS)。

对于这个问题，目前没有能保证解决的方案。在程序可能将某个 regexp 与不保证匹配的输入进行比对的场景中，应注意避免使用具有超线性行为的 regexp。

避免使用具有超线性执行时间的 regexp 的一些经验法则包括：

- 每当 regexp 存在选择时，尽量确保可以根据下一个字符（或非常有限的前瞻）来做出选择，这样可以限制沿两种选择都进行大量计算的必要性。
- 在使用量词时，确保同一个字符串不能同时匹配该量词所对应正则表达式的一次迭代和多次迭代。（对于 `(a*|b)*`，字符串 `"aa"` 既能匹配 `(a*|b){1}`，也能匹配 `(a*|b){2}`。）
- Dart 正则表达式的大多数用法都是 _搜索_ 匹配项，例如使用 [firstMatch]。如果没有使用 `^` 将模式 _锚定_ 到某一行或输入的开头，此次搜索的行为就如同 regexp 以隐式的 `[^]*` 开头一样。此时如果让实际的正则表达式以 `.*` 开头，就可能导致搜索出现潜在的二次方行为。应在适当情况下使用锚点或 [matchAsPrefix]，或者避免以带量词的模式开头。
- _仅供专家参考：_ Dart 和 ECMAScript 都没有通用的 [“原子分组”](https://github.com/tc39/proposal-regexp-atomic-operators)。其他正则表达式方言使用原子分组来限制回溯：一旦某个原子捕获分组匹配成功一次，regexp 之后就不能再回溯进入同一个匹配。由于前后查找（lookaround）也可以充当原子分组，因此可以借助 _前瞻（lookahead）_ 实现类似效果：`var re = RegExp(r"^(?=((a*|b)*))\1d");`。上面的示例对 `(a*|b)*` 进行了同样低效的匹配。一旦 regexp 尽可能地完成了匹配，它就会完成这个正向前瞻，然后使用反向引用跳过前瞻所匹配的内容。此后，它就无法再回溯并尝试 `a` 的其他组合方式。

尽量减少 regexp 匹配同一字符串的方式数量，这样可以减少 regexp 在找不到匹配项时执行的可能回溯次数。互联网上有若干篇[提升正则表达式性能](https://www.google.com/search?q=performance+of+regular+expressions)的指南，也可以作为参考。

## 构造函数

### new

```dart
RegExp(
  String source, {
  bool multiLine = false,
  bool caseSensitive = true,
  bool unicode = false,
  bool dotAll = false,
})
```

构造一个正则表达式。

如果 [source] 不符合有效的正则表达式语法，则抛出 [FormatException]。

如果代码启用了 `multiLine`，那么 `^` 和 `$` 除了分别匹配输入的开头和结尾外，还会匹配 _每一行_ 的开头和结尾。

如果代码禁用了 `caseSensitive`，那么 Dart 在匹配时会忽略字母的大小写。例如，禁用 `caseSensitive` 后，regexp 模式 `a` 既能匹配 `a`，也能匹配 `A`。

如果代码启用了 `unicode`，那么 Dart 会按照 ECMAScript 标准将该模式视为 Unicode 模式处理。

如果代码启用了 `dotAll`，那么 `.` 模式将匹配 _所有_ 字符，包括行终止符。

示例：

```dart
final wordPattern = RegExp(r'(\w+)');
final digitPattern = RegExp(r'(\d+)');
```

这些示例使用 _原始字符串_ 作为参数。应优先使用原始字符串作为 [RegExp] 构造函数的参数，因为这样可以更方便地将 `\` 和 `$` 写作 regexp 保留字符。

使用非原始字符串编写相同示例，效果如下：

```dart
final wordPattern = RegExp('(\\w+)'); // Should be raw string.
final digitPattern = RegExp('(\\d+)'); // Should be raw string.
```

只有在需要使用字符串插值时，才使用非原始字符串。例如：

```dart
Pattern keyValuePattern(String keyIdentifier) =>
    RegExp('$keyIdentifier=(\\w+)');
```

像这样将字符串原样包含到 regexp 模式中时，要注意该字符串不能包含正则表达式的保留字符。如果存在这种风险，可使用 [escape] 函数将这些字符转换为对应保留字符的安全版本，从而只匹配该字符串本身：

```dart
Pattern keyValuePattern(String anyStringKey) =>
    RegExp('${RegExp.escape(anyStringKey)}=(\\w+)');
```

## 静态方法

### escape

```dart
String escape(String text)
```

创建一个能匹配输入 [text] 的正则表达式语法。

如果 [text] 包含正则表达式的保留字符，生成的正则表达式会按字面意义匹配这些字符。如果 [text] 不包含任何正则表达式保留字符，Dart 会原样返回该表达式。

正则表达式中的保留字符包括：`(`、`)`、`[`、`]`、`{`、`}`、`*`、`+`、`?`、`.`、`^`、`$`、`|` 和 `\`。

使用此方法可以创建一个用于包含在更大正则表达式中的模式。由于 [String] 本身就是一个能匹配自身的 [Pattern]，因此在搜索这个精确字符串时，并不需要将其转换为正则表达式。

```dart
print(RegExp.escape('dash@example.com')); // dash@example\.com
print(RegExp.escape('a+b')); // a\+b
print(RegExp.escape('a*b')); // a\*b
print(RegExp.escape('{a-b}')); // \{a-b\}
print(RegExp.escape('a?')); // a\?
```

## 实例属性

### isCaseSensitive

no setter
此正则表达式是否区分大小写。

如果该正则表达式不区分大小写，即使输入字母与模式字母是同一字母的不同大小写形式，它也会将两者匹配。

```dart
final text = 'Parse my string';
var regExp = RegExp(r'STRING', caseSensitive: false);
print(regExp.isCaseSensitive); // false
print(regExp.hasMatch(text)); // true, matches.

regExp = RegExp(r'STRING', caseSensitive: true);
print(regExp.isCaseSensitive); // true
print(regExp.hasMatch(text)); // false, no match.
```

### isDotAll

no setter
此正则表达式中的 "." 是否匹配行终止符。

为 false 时，"." 字符匹配单个字符，但终止一行的字符除外。为 true 时，"." 字符将匹配包括行终止符在内的任意单个字符。

此特性与 [isMultiLine] 是相互独立的，两者影响不同模式字符的行为，因此可以一起使用，也可以分开单独使用。

### isMultiLine

no setter
此正则表达式是否匹配多行。

如果该 regexp 确实匹配多行，"^" 和 "$" 字符会匹配每一行的开头和结尾；否则，这些字符匹配的是整个输入的开头和结尾。

### isUnicode

no setter
此正则表达式是否使用 Unicode 模式。

在 Unicode 模式下，Dart 会将原字符串中的 UTF-16 代理对（surrogate pair）视为单个码点处理，不会将该代理对中的每个码元分别匹配。否则，Dart 会将目标字符串视为一系列独立的码元，不对代理对做特殊处理。

在 Unicode 模式下，Dart 会限制 RegExp 模式的语法，例如禁止某些未转义使用受限 regexp 字符的写法，并禁止不必要的 `\` 转义（"恒等转义"），而这两种写法在非 Unicode 模式下历来都是允许的。Dart 也仅在此模式下允许某些模式特性，例如 Unicode 属性转义。

```dart
var regExp = RegExp(r'^\p{L}$', unicode: true);
print(regExp.hasMatch('a')); // true
print(regExp.hasMatch('b')); // true
print(regExp.hasMatch('?')); // false
print(regExp.hasMatch(r'p{L}')); // false

// U+1F600 (😀), one code point, two code units.
var smiley = '\ud83d\ude00';

regExp = RegExp(r'^.$', unicode: true); // Matches one code point.
print(regExp.hasMatch(smiley)); // true
regExp = RegExp(r'^..$', unicode: true); // Matches two code points.
print(regExp.hasMatch(smiley)); // false

regExp = RegExp(r'^\p{L}$', unicode: false);
print(regExp.hasMatch('a')); // false
print(regExp.hasMatch('b')); // false
print(regExp.hasMatch('?')); // false
print(regExp.hasMatch(r'p{L}')); // true

regExp = RegExp(r'^.$', unicode: false);  // Matches one code unit.
print(regExp.hasMatch(smiley)); // false
regExp = RegExp(r'^..$', unicode: false);  // Matches two code units.
print(regExp.hasMatch(smiley)); // true
```

### pattern

no setter
此 `RegExp` 的正则表达式模式源码。

```dart
final regExp = RegExp(r'\p{L}');
print(regExp.pattern); // \p{L}
```

## 实例方法

### firstMatch

```dart
RegExpMatch? firstMatch(String input)
```

在字符串 [input] 中查找此正则表达式的第一个匹配项。

如果没有匹配项，返回 `null`。

```dart
final string = '[00:13.37] This is a chat message.';
final regExp = RegExp(r'c\w*');
final match = regExp.firstMatch(string)!;
print(match[0]); // chat
```

### hasMatch

```dart
bool hasMatch(String input)
```

检查此正则表达式在 [input] 中是否有匹配项。

```dart
var string = 'Dash is a bird';
var regExp = RegExp(r'(humming)?bird');
var match = regExp.hasMatch(string); // true

regExp = RegExp(r'dog');
match = regExp.hasMatch(string); // false
```

### stringMatch

```dart
String? stringMatch(String input)
```

在 [input] 中查找此正则表达式第一个匹配项对应的字符串。

在 [input] 中搜索此正则表达式的匹配项，方式与 [firstMatch] 相同，但如果找到匹配项，只返回匹配到的子字符串，而不是 [RegExpMatch]。

```dart
var string = 'Dash is a bird';
var regExp = RegExp(r'(humming)?bird');
var match = regExp.stringMatch(string); // Match

regExp = RegExp(r'dog');
match = regExp.stringMatch(string); // No match
```
