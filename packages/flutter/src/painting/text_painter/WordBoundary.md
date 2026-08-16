---
title: WordBoundary
slug: WordBoundary-class
---

用于定位单词边界的 [TextBoundary] 子类。

其底层实现使用 [UAX #29](https://unicode.org/reports/tr29/) 定义的默认单词边界规则。

默认的单词分隔规则可以根据不同使用场景的需求进行定制。例如，默认规则集会将连续的水平空白字符视为同一个单词的一部分，这在需要统计单词数量的场景中可能并不合理——"hello world" 会被统计为 3 个单词，而不是 2 个。[moveByWordBoundary] 变体就是一个例子，它是经过定制的单词边界定位器，在处理按单词移动或删除的文本编辑键盘快捷键时，能更贴近大多数平台和编辑器的默认行为。

## 构造函数

### _

```dart
WordBoundary._(InlineSpan _text, ui.Paragraph _paragraph)
```

使用文本和布局信息创建一个 [WordBoundary]。

## 实例属性

### moveByWordBoundary

返回一个适用于处理按单词逐个改变当前选区的键盘导航命令的 [TextBoundary]。

Flutter 框架中的文本组件使用此 [TextBoundary] 为文本编辑快捷键（例如"删除到上一个单词"）提供默认实现。

该实现应用了与 [WordBoundary] 相同的规则集，区别在于会跳过以空格分隔符或标点符号结尾的单词边界，以匹配大多数平台的行为。未来可能会添加更多规则，以更好地匹配各平台的行为。
