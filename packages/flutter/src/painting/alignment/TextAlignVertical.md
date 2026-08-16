---
title: TextAlignVertical
slug: TextAlignVertical-class
---

文本在输入框内的垂直对齐方式。

一个取值范围为 -1.0 到 1.0 的 [y] 值。-1.0 表示对齐到输入框顶部，使第一行文本的顶部落在输入框及其内边距范围内。0.0 表示对齐到输入框中心。1.0 表示对齐到使最后一行文本的底部与输入框内部底边对齐的位置。

另请参阅：

- [TextField.textAlignVertical]，该值会传递给 [InputDecorator]。
- [CupertinoTextField.textAlignVertical]，其行为与 TextField 中的该参数相同。
- [InputDecorator.textAlignVertical]，定义了 [InputDecorator] 内前缀、输入内容和后缀的对齐方式。

## 构造函数

### new

```dart
const TextAlignVertical({required double y})
```

根据 -1.0 到 1.0 之间的任意 y 值创建一个 TextAlignVertical。

## 静态属性

### bottom

将 TextField 的输入文本与 TextField 内的最底部位置对齐。

### center

将 TextField 的输入文本对齐到 TextField 的中心。

### top

将 TextField 的输入文本与 TextField 输入框内的最顶部位置对齐。

## 实例属性

### y

一个取值范围为 -1.0 到 1.0 的值，定义了输入框顶部和底部的最顶端与最底端位置。
