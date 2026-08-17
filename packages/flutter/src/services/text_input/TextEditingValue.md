---
title: TextEditingValue
slug: TextEditingValue-class
---

编辑一段文本时的当前文本、选区和编辑中（composing）状态。

## 构造函数

### new

```dart
const TextEditingValue({
  String text = '',
  TextSelection selection = const TextSelection.collapsed(offset: -1),
  TextRange composing = TextRange.empty,
})
```

创建用于编辑一段文本的信息。

选区和编辑中范围必须在文本范围之内。构造时不会检查这一点，调用方必须自行保证。

[selection] 的默认值是 `TextSelection.collapsed(offset: -1)`，表示完全没有选区。

### fromJSON

```dart
TextEditingValue.fromJSON(Map<String, dynamic> encoded)
```

根据一个 JSON 对象创建此类的实例。

## 静态属性

### empty

对应空字符串、无选区且无编辑中范围的值。

## 实例属性

### composing

仍处于编辑中（composing）状态的文本范围。

编辑中区域由输入法（IME）创建，用于表示某一范围内的文本尚处于临时状态。例如，Android Gboard 应用的英文键盘会将插入符下的当前单词放入一个编辑中区域，以表示该单词可能会被自动更正或预测修改。

编辑中区域还可用于执行多阶段输入，这通常用于面向拼音键盘、输入表意文字符号的输入法。举例来说，许多中日韩（CJK）键盘要求用户先输入一串拉丁字母，再将其转换为中日韩字符。在 iOS 上，默认的软键盘没有专门的视图来显示尚未完成的拉丁字母序列，因此该序列会直接显示在文本框内的编辑中区域中。

在 iOS 17 及以上版本，编辑中区域还可用于显示行内文本预测。用户可通过点按空格键来接受预测文本。

编辑中区域通常只应由输入法更改，或由用户通过与输入法交互来更改。

如果此属性表示的范围是 [TextRange.empty]，则表示文本当前未处于编辑中状态。

### isComposingRangeValid

无设置器（setter）
[composing] 范围在 [text] 内是否为有效范围。

当且仅当 [composing] 范围已规范化、其起点大于或等于 0、且其终点小于或等于 [text] 的长度时，返回 true。

如果此属性为 false，而 [composing] 范围的 `isValid` 为 true，通常表示由于编程错误，当前的 [composing] 范围无效。

### selection

当前选中的文本范围。

当 [selection] 是一个 `baseOffset` 和 `extentOffset` 相同且均为非负数的 [TextSelection] 时，[selection] 属性表示插入符的位置。

如果当前 [selection] 的 `baseOffset` 或 `extentOffset` 为负数，则表示文本当前没有选区或插入符位置，大多数依赖当前选区的文本编辑操作（例如在插入符位置插入一个字符）将不执行任何操作。

### text

当前正在编辑的文本。

## 实例方法

### copyWith

```dart
TextEditingValue copyWith({
  String? text,
  TextSelection? selection,
  TextRange? composing,
})
```

创建此值的副本，并用给定的值替换指定字段。

### replaced

```dart
TextEditingValue replaced(
  TextRange replacementRange,
  String replacementString,
)
```

返回一个新的 [TextEditingValue]，它是此 [TextEditingValue] 将 [text] 的部分内容替换为 `replacementString` 后的结果。

`replacementRange` 参数指定 [TextEditingValue.text] 中需要被替换的范围。

`replacementString` 参数指定用于替换给定文本范围的字符串。

此方法还会调整结果 [TextEditingValue] 的选区范围和编辑中范围，使其指向与原始 [TextEditingValue] 中对应范围相同的子字符串。例如，如果原始 [TextEditingValue] 是 "Hello world"，其中 "world" 被选中，使用此方法将 "Hello" 替换为其他字符串不会改变被选中的单词。

如果给定的 `replacementRange` 不是 [TextRange.isValid]，此方法不执行任何操作。

### toJSON

```dart
Map<String, dynamic> toJSON()
```

返回此对象表示为 JSON 对象的形式。
