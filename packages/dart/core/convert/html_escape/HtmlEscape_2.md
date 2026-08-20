---
title: HtmlEscape
slug: HtmlEscape-class
---

用于转义 HTML 中具有特殊含义字符的转换器。

此转换器会查找 HTML 源码中具有特殊意义的字符，并将其替换为对应的 HTML 实体。

HTML 中需要转义的字符如下：

- `&`（and 符号）始终需要转义。
- `<`（小于号）和 `>`（大于号）在元素内部时需要转义。
- `"`（引号）在双引号属性值内部时需要转义。
- `'`（撇号）在单引号属性值内部时需要转义。撇号会被转义为 `&#39;` 而非 `&apos;`，因为并非所有浏览器都能识别 `&apos;`。
- 建议对 `/`（斜杠）进行转义，因为在某些 HTML 方言中它可能被用于结束一个元素。

转义 `>`（大于号）并非必需，但如果在转义小于号的同时也转义大于号，结果通常会更易读。

示例：

```dart
const HtmlEscape htmlEscape = HtmlEscape();
String unescaped = 'Text & subject';
String escaped = htmlEscape.convert(unescaped);
print(escaped); // Text &amp; subject

unescaped = '10 > 1 and 1 < 10';
escaped = htmlEscape.convert(unescaped);
print(escaped); // 10 &gt; 1 and 1 &lt; 10

unescaped = "Single-quoted: 'text'";
escaped = htmlEscape.convert(unescaped);
print(escaped); // Single-quoted: &#39;text&#39;

unescaped = 'Double-quoted: "text"';
escaped = htmlEscape.convert(unescaped);
print(escaped); // Double-quoted: &quot;text&quot;

unescaped = 'Path: /system/';
escaped = htmlEscape.convert(unescaped);
print(escaped); // Path: &#47;system&#47;
```

## 构造函数

### new

```dart
const HtmlEscape([HtmlEscapeMode mode = HtmlEscapeMode.unknown])
```

创建一个用于转义 HTML 字符的转换器。

如果 [mode] 被指定为 [HtmlEscapeMode.attribute] 或 [HtmlEscapeMode.element]，则只会转义对应子集的 HTML 字符。默认情况下会转义所有 HTML 字符。

## 实例属性

### mode

此转换器所使用的 [HtmlEscapeMode]。
