---
title: AttributedString
slug: AttributedString-class
---

携带一组 [StringAttribute] 列表的字符串。

## 构造函数

### new

```dart
AttributedString(
  String string, {
  List<StringAttribute> attributes = const <StringAttribute>[],
})
```

创建一个带属性的字符串。

[attributes] 中的 [TextRange] 必须在 [string] 的长度范围之内。

创建该带属性字符串后，不得再修改 [attributes]。

## 实例属性

### attributes

此字符串携带的属性。

创建此字符串后，不得再修改该列表。

### string

存储在该带属性字符串中的纯文本字符串。

## 操作符

### +

```dart
AttributedString operator +(AttributedString other)
```

通过拼接操作数返回一个新的 [AttributedString]。

返回的 [AttributedString] 的字符串属性列表将包含两个操作数中的字符串属性，且文本范围会相应更新。

### ==

```dart
bool operator ==(Object other)
```

override
当两个 [AttributedString] 的字符串和属性均相等时，二者相等。
