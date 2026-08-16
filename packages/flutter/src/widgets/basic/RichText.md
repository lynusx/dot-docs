---
title: RichText
slug: RichText-class
---

一段富文本段落。

{@youtube 560 315 https://www.youtube.com/watch?v=rykDVh-QFfw}

[RichText] 组件用于显示使用多种不同样式的文本。要显示的文本通过一棵 [TextSpan] 对象树来描述，每个节点都关联一个用于该子树的样式。根据布局约束的不同，文本可能会跨多行显示，也可能全部显示在同一行上。

在 [RichText] 组件中显示的文本必须显式设置样式。在选择使用哪种样式时，可以考虑使用当前 [BuildContext] 的 [DefaultTextStyle.of] 来提供默认值。也可以使用 [MediaQuery.maybeBoldTextOf]、[MediaQuery.maybeLineHeightScaleFactorOverrideOf]、[MediaQuery.maybeLetterSpacingOverrideOf]、[MediaQuery.maybeWordSpacingOverrideOf] 和 [MediaQuery.maybeParagraphSpacingOverrideOf] 来确保文本样式具有良好的无障碍性。关于如何在 [RichText] 组件中设置文本样式的更多细节，请参阅 [TextStyle] 的文档。

可以考虑使用 [Text] 组件，以自动与 [DefaultTextStyle] 集成。当所有文本都使用相同样式时，默认构造函数的写法会更简洁。[Text.rich] 构造函数允许你在使用默认文本样式的同时，为每个 span 单独指定样式。

{@tool snippet}

本示例展示了如何使用 [RichText] 组件混合搭配不同的文本样式。它会显示文本 "Hello bold world,"，并用加粗字重强调其中的 "bold" 一词。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/rich_text.png)

```dart
RichText(
  text: TextSpan(
    text: 'Hello ',
    style: DefaultTextStyle.of(context).style,
    children: const <TextSpan>[
      TextSpan(text: 'bold', style: TextStyle(fontWeight: FontWeight.bold)),
      TextSpan(text: ' world!'),
    ],
  ),
)
```

{@end-tool}

## 选择功能

要让这个 [RichText] 可选择，该 [RichText] 需要位于 [SelectionArea] 或 [SelectableRegion] 的子树中，并且需要为 [RichText.selectionRegistrar] 指定一个 [SelectionRegistrar]。可以使用 [SelectionContainer.maybeOf]，从组件树中位于 [SelectionArea] 或 [SelectableRegion] 之下的某个 context 获取 [SelectionRegistrar]。这样用户就可以通过鼠标或触摸事件来选择 [RichText] 中的文本。

如果同一个 build 方法同时创建了 [SelectionArea] 和 [RichText]，请使用 [Builder]，使 [SelectionContainer.maybeOf] 是用组件树中位于 [SelectionArea] 之下的 [BuildContext] 来调用的。

如果启用了选择功能，还需要设置 [selectionColor] 才能绘制选择高亮。

{@tool snippet}

本示例展示了如何为 SelectionArea 子树中的 RichText 分配一个 [SelectionRegistrar]。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/rich_text.png)

```dart
SelectionArea(
  child: Builder(
    builder: (BuildContext context) {
      return RichText(
        text: const TextSpan(text: 'Hello'),
        selectionRegistrar: SelectionContainer.maybeOf(context),
        selectionColor: const Color(0xAF6694e8),
      );
    },
  ),
)
```

{@end-tool}

另请参阅：

- [TextStyle]，其中讨论了如何设置文本样式。
- [TextSpan]，用于描述段落中的文本。
- [Text]，它会自动将 [DefaultTextStyle] 描述的环境样式应用到单个字符串上。
- [Text.rich]，一个提供与 [RichText] 类似功能的 const 文本组件。[Text.rich] 会从 [DefaultTextStyle] 继承 [TextStyle]。
- [SelectableRegion]，其中概述了选择系统。

## 构造函数

### new

```dart
RichText({
  Key? key,
  required InlineSpan text,
  TextAlign textAlign = TextAlign.start,
  TextDirection? textDirection,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = TextScaler.noScaling,
  int? maxLines,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  SelectionRegistrar? selectionRegistrar,
  Color? selectionColor,
})
```

创建一段富文本段落。

[maxLines] 属性可以为 null（实际上默认也是 null），但如果非 null，则必须大于零。

如果 [textDirection] 为 null，默认为环境中的 [Directionality]，此时该值不能为 null。

## 实例属性

### locale

当同一个 Unicode 字符会因语言区域（locale）不同而呈现出不同的渲染效果时，用于选择字体。

这个属性很少需要设置。默认情况下，它的值通过 `Localizations.localeOf(context)` 从外层应用继承而来。

更多信息请参阅 [RenderParagraph.locale]。

### maxLines

一个可选的文本最大行数，超出时会换行。如果文本超出给定的行数，会按 [overflow] 进行截断。

如果该值为 1，文本将不会换行。否则，文本会在盒子边缘处换行。

### overflow

应当如何处理视觉上的溢出。

### selectionColor

绘制选择区域时使用的颜色。

如果 [selectionRegistrar] 为 null，该值会被忽略。

关于如何在 [RichText] 组件中启用选择功能的更多细节，请参阅 [RichText] 顶层 API 文档中关于选择功能的章节。

### selectionRegistrar

该富文本所订阅的 [SelectionRegistrar]。

如果设置了该值，[selectionColor] 必须非 null。

### softWrap

文本是否应在软换行处断行。

如果为 false，文本中的字形会被定位得如同存在无限的水平空间。

### strutStyle

{@macro flutter.painting.textPainter.strutStyle}

### text

要在该组件中显示的文本。

### textAlign

文本应如何在水平方向对齐。

### textDirection

文本的方向性。

这决定了 [textAlign] 中诸如 [TextAlign.start] 和 [TextAlign.end] 这样的取值应如何被解释。

它还用于消除双向文本渲染方式的歧义。例如，如果 [text] 是一段英语短语后跟一段希伯来语短语，那么在 [TextDirection.ltr] 上下文中，英语短语会在左侧，希伯来语短语在其右侧；而在 [TextDirection.rtl] 上下文中，英语短语会在右侧，希伯来语短语在其左侧。

默认为环境中的 [Directionality]（如果存在）。如果没有环境中的 [Directionality]，则该值不能为 null。

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}

### textScaleFactor

无 setter
已弃用。将在 Flutter 未来版本中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放因子为 1.5，文本将比指定的字体大小大 50%。

### textScaler

{@macro flutter.painting.textPainter.textScaler}

### textWidthBasis

{@macro flutter.painting.textPainter.textWidthBasis}
