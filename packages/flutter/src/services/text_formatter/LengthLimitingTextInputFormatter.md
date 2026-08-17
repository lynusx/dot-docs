---
title: LengthLimitingTextInputFormatter
slug: LengthLimitingTextInputFormatter-class
---

一个 [TextInputFormatter]，阻止插入超过允许数量的字符。

由于此格式化器只会阻止向文本中添加新字符，因此它会保留现有的 [TextEditingValue.selection]。

字符数量使用 [characters](https://pub.dev/packages/characters) 包按用户感知字符（user-perceived character）计数，因此即使是扩展字形集群（extended grapheme cluster）和代理对（surrogate pair）这类复杂字符，也会被计为单个字符。

另请参阅：

- [maxLength]，其中详细讨论了"字符数量"的确切含义。

## 构造函数

### new

```dart
LengthLimitingTextInputFormatter(
  int? maxLength, {
  MaxLengthEnforcement? maxLengthEnforcement,
})
```

创建一个格式化器，阻止插入超过限制数量的字符。

[maxLength] 必须为 null、-1，或大于零。若为 null 或 -1，则不施加任何限制。

## 静态方法

### getDefaultMaxLengthEnforcement

```dart
MaxLengthEnforcement getDefaultMaxLengthEnforcement([
  TargetPlatform? platform,
])
```

返回一个遵循指定 [platform] 惯例的 [MaxLengthEnforcement]。

{@template flutter.services.textFormatter.effectiveMaxLengthEnforcement}

### 平台特定行为

不同平台会根据其原生行为，默认遵循不同的行为方式。

- Android、Windows：[MaxLengthEnforcement.enforced]。遵循这些平台的原生行为。用户输入 CJK 字符时，组字过程由输入法（IME）负责处理。
- iOS：[MaxLengthEnforcement.truncateAfterCompositionEnds]。iOS 没有默认行为，需要用户自行实现。允许组字内容超出限制，以避免破坏 CJK 输入。
- Web、macOS、Linux、Fuchsia：[MaxLengthEnforcement.truncateAfterCompositionEnds]。这些平台默认允许组字内容超出限制。
  {@endtemplate}

### truncate

```dart
TextEditingValue truncate(TextEditingValue value, int maxLength)
```

将给定的 TextEditingValue 截断为 maxLength 个用户感知字符。

另请参阅：

- [Dart 的 characters 包](https://pub.dev/packages/characters)。
- [Dart 关于代码点（rune）和字形集群的文档](https://dart.dev/guides/language/language-tour#runes-and-grapheme-clusters)。

## 实例属性

### maxLength

此格式化器允许的用户感知字符数量上限。

该值必须为 null 或大于零。若为 null 或 -1，则不施加任何限制。

{@template flutter.services.lengthLimitingTextInputFormatter.maxLength}

## 字符

关于"字符"的具体定义，请参阅 Pub 上的 [characters](https://pub.dev/packages/characters) 包，Flutter 正是用它来界定字符边界的。一般来说，即使是代理对和扩展字形集群这类复杂字符，Flutter 也能正确地将它们各自识别为一个用户感知字符。

例如，字符 "ö" 既可以表示为 '\u{006F}\u{0308}'（即字母 "o" 后面跟一个组合波浪符 "¨"），也可以表示为 '\u{00F6}'（即 Unicode 标量值 "带分音符的拉丁小写字母 O"）。这两种情况都会被计为单个字符。

类似地，有些表情符号是由多个标量值表示的。Unicode 中的"竖起大拇指 + 中等肤色修饰符"表情 "👍🏽" 虽然由 '\u{1F44D}\u{1F3FD}' 两个 Unicode 标量值组合而成，但仍会被计为单个字符。
{@endtemplate}

### 组字文本行为

在组字结束之前，无法保证最终值。因此在组字过程中，[maxLength] 的限制会被暂时解除，直到组字结束为止。

此外，如果当前值已经达到 [maxLength]，则不允许继续组字。

### maxLengthEnforcement

决定 [maxLength] 限制应如何被强制执行。

默认值为 [MaxLengthEnforcement.enforced]。

{@macro flutter.services.textFormatter.maxLengthEnforcement}
