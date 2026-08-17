---
title: TextInputFormatter
slug: TextInputFormatter-class
---

[TextInputFormatter] 可以选择性地注入到 [EditableText] 中，为正在编辑的文本提供即输即验证、即输即格式化的能力。

只应在文本由输入法（IME）提交时才修改文本，而不应在文本处于组字状态时修改（也就是说，只应在 [TextEditingValue.composing] 折叠时修改）。

另请参阅 [FilteringTextInputFormatter]，这是一个子类，用于按给定模式移除用户尝试输入的字符（视该模式是允许列表还是拒绝列表而定）。

要创建自定义格式化器，请继承 [TextInputFormatter] 类并实现 [formatEditUpdate] 方法。

## 处理表情符号及其他复杂字符

{@macro flutter.widgets.EditableText.onChanged}

另请参阅：

- [EditableText]，格式化操作施加于其上。
- [FilteringTextInputFormatter]，一个用于过滤字符的内置格式化器。

## 构造函数

### new

```dart
const TextInputFormatter()
```

此构造函数使子类得以提供常量构造函数，从而可用于常量表达式中。

### withFunction

```dart
const TextInputFormatter.withFunction(TextInputFormatFunction formatFunction)
```

一种简写方式，用给定的函数创建一个自定义 [TextInputFormatter]，用来格式化传入的文本输入变更。

## 实例方法

### formatEditUpdate

```dart
TextEditingValue formatEditUpdate(
  TextEditingValue oldValue,
  TextEditingValue newValue,
)
```

当用户在 [EditableText] 中输入文字或进行剪切/复制/粘贴操作时调用。

你可以基于之前的文本值和新传入的文本值来覆盖最终的文本结果。

当多个格式化器串联使用时，`oldValue` 反映的是链条起始处 [TextEditingValue] 的初始值。
