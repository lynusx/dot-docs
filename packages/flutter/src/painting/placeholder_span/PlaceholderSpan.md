---
title: PlaceholderSpan
slug: PlaceholderSpan-class
---

一个内嵌在文本中的不可变占位符。

[PlaceholderSpan] 表示一个占位符，作为其他内容的替身。[PlaceholderSpan] 本身不包含用于改变 [TextSpan] 的有用信息。widgets 库中的 [WidgetSpan] 继承自 [PlaceholderSpan]，可以使用它来指定一个组件作为占位符的内容。

诸如 [TextField]、[Text] 和 [RichText] 之类的 Flutter 组件不识别除 [WidgetSpan] 之外的 [PlaceholderSpan] 子类。**建议实现 [WidgetSpan] 接口，而不是 [Placeholder] 接口。**

另请参阅：

- [WidgetSpan]，表示内嵌行内组件的叶子节点。
- [TextSpan]，表示 [TextSpan] 树中文本的节点。
- [Text]，用于显示样式统一的文本的组件。
- [RichText]，用于更精细地控制文本渲染的组件。
- [TextPainter]，用于在 [Canvas] 上绘制 [TextSpan] 对象的类。

## 构造函数

### new

```dart
const PlaceholderSpan({
  ui.PlaceholderAlignment alignment = ui.PlaceholderAlignment.bottom,
  TextBaseline? baseline,
  TextStyle? style,
})
```

使用给定的值创建一个 [PlaceholderSpan]。

可以通过 [style] 属性提供 [TextStyle]，但只有装饰、前景、背景和间距选项会生效。

## 静态属性

### placeholderCodeUnit

表示占位符的 Unicode 字符。

## 实例属性

### alignment

占位符与文本的垂直对齐方式。

各模式的详细说明请参阅 [ui.PlaceholderAlignment]。

### baseline

使用 [ui.PlaceholderAlignment.baseline]、[ui.PlaceholderAlignment.aboveBaseline] 和 [ui.PlaceholderAlignment.belowBaseline] 时用于对齐的 [TextBaseline]。

使用其他对齐模式时，此值会被忽略。

## 实例方法

### computeToPlainText

```dart
void computeToPlainText(
  StringBuffer buffer, {
  bool includeSemanticsLabels = true,
  bool includePlaceholders = true,
})
```

override
当 `includePlaceholders` 为 true 时，在纯文本表示中，[PlaceholderSpan] 会被压平为一个 `0xFFFC` 对象替换字符。
