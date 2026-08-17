---
title: ParagraphBuilder
slug: ParagraphBuilder-class
---

构建一个包含文本、并附带给定样式信息的 [Paragraph]。

要设置该段落的对齐方式、截断和省略号处理行为，需向 [ParagraphBuilder.new] 构造函数传入一个配置得当的 [ParagraphStyle] 对象。

之后，通过组合调用 [pushStyle]、[addText] 和 [pop]，向该对象添加带样式的文本。

最后，调用 [build] 获取构建出的 [Paragraph] 对象。此后，该构建器将无法继续使用。

构造出 [Paragraph] 后，对其调用 [Paragraph.layout]，然后使用 [Canvas.drawParagraph] 绘制它。

## 构造函数

### new

```dart
ParagraphBuilder(ParagraphStyle style)
```

创建一个新的 [ParagraphBuilder] 对象，用于创建 [Paragraph]。

## 实例属性

### placeholderCount

无设置器（no setter）
段落中当前占位符的数量。

### placeholderScales

无设置器（no setter）
段落中各占位符的缩放比例。

## 实例方法

### addPlaceholder

```dart
void addPlaceholder(
  double width,
  double height,
  PlaceholderAlignment alignment, {
  double scale = 1.0,
  double? baselineOffset,
  TextBaseline? baseline,
})
```

向段落中添加一个行内占位空间。

该段落将包含一个不含文本、具有指定尺寸的矩形空间。

`width` 和 `height` 参数指定该占位矩形的大小。

`alignment` 参数指定该占位矩形在垂直方向上应如何与周围文本对齐。使用 [PlaceholderAlignment.baseline]、[PlaceholderAlignment.aboveBaseline] 和 [PlaceholderAlignment.belowBaseline] 对齐模式时，需要通过 `baseline` 设置基线。使用 [PlaceholderAlignment.baseline] 时，`baselineOffset` 表示基线在矩形顶部以下的距离，`baselineOffset` 的默认值为 `height`。

示例：

- 要创建一个 30x50 的占位符，且下边缘与文本底部对齐，使用：`addPlaceholder(30, 50, PlaceholderAlignment.bottom);`
- 要创建一个 30x50、垂直居中于文本的占位符，使用：`addPlaceholder(30, 50, PlaceholderAlignment.middle);`。
- 要创建一个 30x50、完全位于字母基线之上的占位符，使用：`addPlaceholder(30, 50, PlaceholderAlignment.aboveBaseline, baseline: TextBaseline.alphabetic)`。
- 要创建一个 30x50、字母基线以上 40 像素、以下 10 像素的占位符，使用：`addPlaceholder(30, 50, PlaceholderAlignment.baseline, baseline: TextBaseline.alphabetic, baselineOffset: 40)`。

允许在每个占位符周围进行换行。

装饰会根据最近一次压入的 [TextStyle] 中定义的字体来绘制。这些装饰的绘制方式，就好像占位空间中存在 Unicode 文本一样，无论占位符的高度和对齐方式如何，绘制结果都相同。要隐藏或手动调整装饰以适配，应在添加占位符之前压入一个具有所需装饰行为的文本样式。

通过占位符绘制的任何装饰，都与文本处于同一个画布/图层上。这意味着，绘制在占位符所占空间之上的任何内容，都会覆盖在该装饰之上，可能会遮挡该装饰。

占位符在文本缓冲区中以一个 Unicode 0xFFFC"对象替换字符"表示。每个占位符都会在文本缓冲区中添加一个对象替换字符。

`scale` 参数会按指定的量缩放 `width` 和 `height`，并记录该缩放比例。已添加占位符的缩放比例可通过 [placeholderScales] 访问，主要用于无障碍缩放。

### addText

```dart
void addText(String text)
```

向段落中添加给定的文本。

该文本会根据当前文本样式栈进行样式化。

### build

```dart
Paragraph build()
```

应用给定的段落样式，返回一个包含已添加文本及相应样式的 [Paragraph]。

调用此函数后，该段落构建器对象即失效，无法继续使用。

### pop

```dart
void pop()
```

结束最近一次 [pushStyle] 调用的效果。

段落构建器内部维护一个文本样式栈，添加到段落中的文本会受栈中所有样式的影响。调用 [pop] 会移除栈顶的样式，其余样式继续生效。

### pushStyle

```dart
void pushStyle(TextStyle style)
```

将给定样式应用于之后添加的文本，直到调用 [pop] 为止。

详情参阅 [pop]。
