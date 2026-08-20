---
title: HtmlEscapeMode
slug: HtmlEscapeMode-class
---

HTML 转义模式。

允许根据转义结果的使用上下文来指定 HTML 转义模式。相关的上下文包括：

- 作为 HTML 元素的文本内容。
- 作为（单引号或双引号）属性值。

所有模式都要求转义 `&`（and 符号）字符，并可以启用对更多字符的转义。

可以使用 [HtmlEscapeMode.new] 构造函数创建自定义转义模式。

示例：

```dart
const htmlEscapeMode = HtmlEscapeMode(
  name: 'custom',
  escapeLtGt: true,
  escapeQuot: false,
  escapeApos: false,
  escapeSlash: false,
 );

const HtmlEscape htmlEscape = HtmlEscape(htmlEscapeMode);
String unescaped = 'Text & subject';
String escaped = htmlEscape.convert(unescaped);
print(escaped); // Text &amp; subject

unescaped = '10 > 1 and 1 < 10';
escaped = htmlEscape.convert(unescaped);
print(escaped); // 10 &gt; 1 and 1 &lt; 10

unescaped = "Single-quoted: 'text'";
escaped = htmlEscape.convert(unescaped);
print(escaped); // Single-quoted: 'text'

unescaped = 'Double-quoted: "text"';
escaped = htmlEscape.convert(unescaped);
print(escaped); // Double-quoted: "text"

unescaped = 'Path: /system/';
escaped = htmlEscape.convert(unescaped);
print(escaped); // Path: /system/
```

## 构造函数

### new

```dart
const HtmlEscapeMode({
  String _name = "custom",
  bool escapeLtGt = false,
  bool escapeQuot = false,
  bool escapeApos = false,
  bool escapeSlash = false,
})
```

创建一个自定义转义模式。

[_name] 仅用作 [toString] 的结果，如果未提供，默认为 `'custom'`。

所有模式都会转义 `&`。该模式还可以进一步设置为转义 `<` 和 `>`（[escapeLtGt]）、`"`（[escapeQuot]）、`'`（[escapeApos]），以及/或 `/`（[escapeSlash]）。

## 静态属性

### attribute

用于双引号 HTML 属性值文本的转义模式。

该结果不应用作无引号或单引号属性值的内容。

会转义双引号（`"`），但不转义单引号（`'`），同时会转义 `<` 和 `>` 字符，因为严格 XHTML 属性中不允许出现这些字符

### element

用于 HTML 元素内容文本的转义模式。

此转义仅适用于具有普通 HTML 内容的元素，不适用于例如 script 或 style 元素的内容——它们需要与其特定内容语法相匹配的转义方式。

转义 `<` 和 `>` 字符。

### sqAttribute

用于单引号 HTML 属性值文本的转义模式。

该结果不应用作无引号或双引号属性值的内容。

会转义单引号（`'`），但不转义双引号（`"`），同时会转义 `<` 和 `>` 字符，因为严格 XHTML 属性中不允许出现这些字符。

### unknown

默认转义模式，会转义所有字符。

此转义结果既可用于元素内容，也可用于任何属性值。

此转义仅适用于具有普通 HTML 内容的元素，不适用于例如 script 或 style 元素的内容——它们需要与其特定内容语法相匹配的转义方式。

## 实例属性

### escapeApos

是否转义 "'"（撇号）。

### escapeLtGt

是否转义 '<' 和 '>'。

### escapeQuot

是否转义 '"'（引号）。

### escapeSlash

是否转义 "/"（正斜杠）。

根据 [开放式网络应用程序安全项目（OWASP）](<https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet#RULE_.231_-_HTML_Escape_Before_Inserting_Untrusted_Data_into_HTML_Element_Content>) 的建议，转义斜杠有助于避免跨站脚本攻击。
