---
title: Runes
slug: Runes-class
---

[String] 的 rune（表示 Unicode 码点的整数）序列。

字符串的字符以 UTF-16 编码。对 UTF-16 解码会合并代理对（surrogate pair），从而得到 Unicode 码点。Dart 沿用了与 Go 类似的术语，用 “rune” 表示一个代表 Unicode 码点的整数。使用 `runes` 属性即可获取字符串的 rune 序列。

示例：

```dart
const string = 'Dart';
final runes = string.runes.toList();
print(runes); // [68, 97, 114, 116]
```

对于基本多文种平面（第 0 平面）之外、由代理对组成的字符，runes 会合并该代理对并返回一个整数。

例如，“男人” 表情符号（'👨'，`U+1F468`）的 Unicode 字符由代理单元 `U+d83d` 和 `U+dc68` 组合而成。

示例：

```dart
const emojiMan = '👨';
print(emojiMan.runes); // (128104)

// 代理对：
for (final item in emojiMan.codeUnits) {
  print(item.toRadixString(16));
  // d83d
  // dc68
}
```

**另请参阅：**

- [Runes 与字形簇（grapheme cluster）](https://dart.dev/language/built-in-types#runes-and-grapheme-clusters)

## 构造函数

### new

```dart
Runes(String string)
```

为 [string] 创建一个 [Runes] 迭代器。

## 实例属性

### string

该 [Runes] 所对应的字符串。
