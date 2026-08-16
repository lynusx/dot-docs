---
title: Text
slug: Text-class
---

一段具有单一样式的文本。

[Text] 组件以单一样式显示一串文本字符串。根据布局约束的不同，该字符串可能会跨多行显示，也可能全部显示在同一行。

[style] 参数是可选的。省略时，文本将使用最近外层 [DefaultTextStyle] 的样式。如果给定样式的 [TextStyle.inherit] 属性为 true（默认值），给定样式会与最近外层的 [DefaultTextStyle] 合并。举例来说，这种合并行为可以在保留默认字体族和字号的同时，使文本加粗。

{@tool snippet}

此示例展示了如何使用 [Text] 组件显示文本，并将 [overflow] 设为 [TextOverflow.ellipsis]。

![If the text overflows, the Text widget displays an ellipsis to trim the overflowing text](https://flutter.github.io/assets-for-api-docs/assets/widgets/text_ellipsis.png)

```dart
Container(
  width: 100,
  decoration: BoxDecoration(border: Border.all()),
  child: const Text(
    'Hello, how are you?',
    overflow: TextOverflow.ellipsis,
  ),
)
```

{@end-tool}

{@tool snippet}

将 [maxLines] 设为 `1` 并不等同于通过 [softWrap] 禁用软换行。如下面的示例所示，使用 [TextOverflow.fade] 时这一点表现得很明显。

![If a second line overflows the Text widget displays a horizontal fade](https://flutter.github.io/assets-for-api-docs/assets/widgets/text_fade_max_lines.png)

```dart
const Text(
  'Hello, how are you?',
  overflow: TextOverflow.fade,
  maxLines: 1,
)
```

此处软换行是启用的，[Text] 组件试图把"how are you?"这几个词换行到第二行，但因为 [maxLines] 的值为 `1` 而被阻止。结果是第二行溢出，渐隐效果出现在底部的水平方向上。

![If a single line overflows the Text widget displays a horizontal fade](https://flutter.github.io/assets-for-api-docs/assets/widgets/text_fade_soft_wrap.png)

```dart
const Text(
  'Hello, how are you?',
  overflow: TextOverflow.fade,
  softWrap: false,
)
```

此处通过 `softWrap: false` 禁用了软换行，[Text] 组件试图将文本显示在不间断的单行中。结果是单行溢出，渐隐效果出现在右侧的垂直方向上。

{@end-tool}

使用 [Text.rich] 构造函数，[Text] 组件可以显示由不同样式的 [TextSpan] 组成的段落。下面的示例为"Hello beautiful world"这句话的每个单词应用了不同的样式。

{@tool snippet}

![The word "Hello" is shown with the default text styles. The word "beautiful" is italicized. The word "world" is bold.](https://flutter.github.io/assets-for-api-docs/assets/widgets/text_rich.png)

```dart
const Text.rich(
  TextSpan(
    text: 'Hello', // default text style
    children: <TextSpan>[
      TextSpan(text: ' beautiful ', style: TextStyle(fontStyle: FontStyle.italic)),
      TextSpan(text: 'world', style: TextStyle(fontWeight: FontWeight.bold)),
    ],
  ),
)
```

{@end-tool}

## 交互性

要让 [Text] 响应触摸事件，可将其包裹在带有 [GestureDetector.onTap] 处理函数的 [GestureDetector] 组件中。

在 Material Design 应用中，可以考虑改用 [TextButton]；如果不合适，至少应使用 [InkWell] 而非 [GestureDetector]。

要让文本的部分区域具有交互性，可使用 [RichText]，并为文本相应部分的 [TextSpan.recognizer] 指定一个 [TapGestureRecognizer]。

## 选中

[Text] 默认不可被选中。要让 [Text] 可选中，可以用 [SelectionArea] 组件包裹一个子树。要将 [SelectionArea] 下子树的某一部分排除在选中范围之外，也可以用 [SelectionContainer.disabled] 包裹该部分子树。

{@tool dartpad}
此示例演示了如何为 SelectionArea 下的 Text 禁用选中功能。

** See code in examples/api/lib/material/selection_container/selection_container_disabled.0.dart **
{@end-tool}

另请参阅：

- [RichText]：让你对文本样式拥有更多控制权。
- [DefaultTextStyle]：为 [Text] 组件设置默认样式。
- [SelectableRegion]：提供了对选中系统的概览介绍。

## 构造函数

### new

```dart
const Text(
  String? data, {
  Key? key,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign? textAlign,
  TextDirection? textDirection,
  Locale? locale,
  bool? softWrap,
  TextOverflow? overflow,
  double? textScaleFactor,
  TextScaler? textScaler,
  int? maxLines,
  String? semanticsLabel,
  String? semanticsIdentifier,
  TextWidthBasis? textWidthBasis,
  ui.TextHeightBehavior? textHeightBehavior,
  Color? selectionColor,
})
```

创建一个文本组件。

如果 [style] 参数为 null，文本将使用最近外层 [DefaultTextStyle] 的样式。

[overflow] 属性的行为受 [softWrap] 参数影响。如果 [softWrap] 为 true 或 null，导致溢出的字形及其后续字形将不会被渲染。否则，将按照给定的溢出选项显示。

### rich

```dart
const Text.rich(
  InlineSpan? textSpan, {
  Key? key,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign? textAlign,
  TextDirection? textDirection,
  Locale? locale,
  bool? softWrap,
  TextOverflow? overflow,
  double? textScaleFactor,
  TextScaler? textScaler,
  int? maxLines,
  String? semanticsLabel,
  String? semanticsIdentifier,
  TextWidthBasis? textWidthBasis,
  ui.TextHeightBehavior? textHeightBehavior,
  Color? selectionColor,
})
```

创建一个带有 [InlineSpan] 的文本组件。

以下 [InlineSpan] 的子类可用于构建富文本：

- [TextSpan] 定义文本及其子 [InlineSpan]。
- [WidgetSpan] 定义内嵌的行内组件。

参见 [RichText]，它提供了一种更底层的文本绘制方式。

## 实例属性

### data

要显示的文本。

如果改为提供 [textSpan]，此值将为 null。

### locale

当相同的 Unicode 字符可能因区域设置不同而渲染方式不同时，用于选择字体。

通常很少需要设置此属性。默认情况下，其值通过 `Localizations.localeOf(context)` 从外层应用继承而来。

更多信息参见 [RenderParagraph.locale]。

### maxLines

文本可跨越的最大行数（可选），超出部分会视需要换行。如果文本超出给定行数，将根据 [overflow] 进行截断。

如果此值为 1，文本将不换行。否则，文本会在容器边缘处换行。

如果此值为 null，但存在环境中的 [DefaultTextStyle] 为其 [DefaultTextStyle.maxLines] 指定了明确的数值，则以 [DefaultTextStyle] 中的值为准。你可以直接使用 [RichText] 组件来完全覆盖 [DefaultTextStyle]。

### overflow

应如何处理视觉溢出。

如果此值为 null，将使用 [TextStyle.overflow]；否则将使用最近的 [DefaultTextStyle] 祖先节点中的值。

### selectionColor

绘制选中内容时使用的颜色。

如果在 [Text] 组件的 [BuildContext] 中 [SelectionContainer.maybeOf] 返回 null，则忽略此值。

如果为 null，则使用环境中的 [DefaultSelectionStyle]（如果存在）；如果也不存在，选中颜色将默认为 [DefaultSelectionStyle.defaultColor]（半透明灰色）。

### semanticsIdentifier

此组件语义节点的唯一标识符。

这适用于文本组件需要拥有一个可被自动化工具识别的唯一 ID、且不依赖于可能动态变化的实际文本内容的场景。

### semanticsLabel

{@template flutter.widgets.Text.semanticsLabel}
此文本的替代语义标签。

如果提供了该值，此组件的语义信息将包含此值而非实际文本，这会覆盖直接应用于 [TextSpan] 的所有语义标签。

这适用于用完整文本值替换缩写或简写的场景：

```dart
const Text(r'$$', semanticsLabel: 'Double dollars')
```

{@endtemplate}

### softWrap

文本是否应在软换行处换行。

如果为 false，文本中的字形会被排列得如同拥有无限的水平空间。

### strutStyle

{@macro flutter.painting.textPainter.strutStyle}

用户或平台可以通过 [MediaQuery] 祖先的 [MediaQueryData.lineHeightScaleFactorOverride] 覆盖此 [strutStyle] 的 [StrutStyle.height]。

### style

如果非空，则表示该文本要使用的样式。

如果该样式的 "inherit" 属性为 true，此样式将与最近外层的 [DefaultTextStyle] 合并；否则，此样式将替换最近外层的 [DefaultTextStyle]。

无论此 [style] 的 [TextStyle.inherit] 值如何，用户或平台都可以通过 [MediaQuery] 祖先的 [MediaQueryData.boldText]、[MediaQueryData.lineHeightScaleFactorOverride]、[MediaQueryData.letterSpacingOverride] 和 [MediaQueryData.wordSpacingOverride]，覆盖此 [style] 的 [TextStyle.fontWeight]、[TextStyle.height]、[TextStyle.letterSpacing] 和 [TextStyle.wordSpacing]。

### textAlign

文本应如何水平对齐。

### textDirection

文本的方向性。

这决定了 [textAlign] 中诸如 [TextAlign.start] 和 [TextAlign.end] 这类取值的解释方式。

这也用于消除双向文本渲染方式的歧义。例如，如果 [data] 是一段英文短语后跟一段希伯来语短语，在 [TextDirection.ltr] 环境下，英文短语会在左侧、希伯来语短语在其右侧；而在 [TextDirection.rtl] 环境下，英文短语会在右侧、希伯来语短语在其左侧。

默认使用环境中的 [Directionality]（如果存在的话）。

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}

### textScaleFactor

已弃用。将在 Flutter 未来的版本中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放系数为 1.5，文本将比指定字号大 50%。

这是构造函数中作为 textScaleFactor 给定的值。如果为 null，将使用从环境中的 [MediaQuery] 获取的 [MediaQueryData.textScaleFactor]；如果作用域内没有 [MediaQuery]，则使用 1.0。

### textScaler

{@macro flutter.painting.textPainter.textScaler}

### textSpan

以 [InlineSpan] 形式显示的文本。

如果改为提供 [data]，此值将为 null。

### textWidthBasis

{@macro flutter.painting.textPainter.textWidthBasis}
