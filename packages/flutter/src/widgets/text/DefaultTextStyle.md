---
title: DefaultTextStyle
slug: DefaultTextStyle-class
---

应用于没有显式样式的后代 [Text] 组件的文本样式。

[Text] 组件的 [MediaQuery] 祖先节点仍可通过其 [MediaQueryData.lineHeightScaleFactorOverride]、[MediaQueryData.letterSpacingOverride] 和 [MediaQueryData.wordSpacingOverride] 成员，覆盖此 [DefaultTextStyle] 组件所设置的 [TextStyle] 中的 [TextStyle.height]、[TextStyle.letterSpacing] 和 [TextStyle.wordSpacing]。

{@tool dartpad}
此示例展示了如何使用 [DefaultTextStyle.merge] 创建一个默认文本样式，该样式继承当前默认文本样式的样式信息，并覆盖部分属性。

** See code in examples/api/lib/widgets/text/text.0.dart **
{@end-tool}

另请参阅：

- [AnimatedDefaultTextStyle]：在给定的时长内平滑地为文本样式的变化添加动画。
- [DefaultTextStyleTransition]：接收一个提供的 [Animation]，随时间平滑地为文本样式的变化添加动画。

## 构造函数

### new

```dart
const DefaultTextStyle({
  Key? key,
  required TextStyle style,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  required Widget child,
})
```

为给定子树创建一个默认文本样式。

可以考虑使用 [DefaultTextStyle.merge]，从给定 [BuildContext] 的当前默认文本样式中继承样式信息。

[maxLines] 属性可以为 null（实际上默认值就是 null），但如果它不为 null，则必须大于零。

### fallback

```dart
const DefaultTextStyle.fallback({Key? key})
```

一个可通过 const 构造的默认文本样式，提供回退值。

当给定的 [BuildContext] 没有外层默认文本样式时，[of] 会返回此值。

此构造函数创建的 [DefaultTextStyle] 的 [child] 无效，这意味着构造出的值无法被并入组件树。

## 静态方法

### merge

```dart
Widget merge({
  Key? key,
  TextStyle? style,
  TextAlign? textAlign,
  bool? softWrap,
  TextOverflow? overflow,
  int? maxLines,
  TextWidthBasis? textWidthBasis,
  TextHeightBehavior? textHeightBehavior,
  required Widget child,
})
```

创建一个默认文本样式，覆盖组件树中此处作用域内的文本样式。

给定的 [style] 会与该组件所插入的 [BuildContext] 对应默认文本样式中的 [style] 合并，其他非 null 的参数则会替换该默认文本样式中对应的属性。

此构造函数不能用于把祖先节点的 [maxLines] 属性覆盖为 null，因为此处 null 的含义是"沿用祖先节点的值"。要用 null 值替换祖先节点非 null 的 [maxLines]（即取消行数限制），需手动通过 [DefaultTextStyle.of] 获取环境中的 [DefaultTextStyle]，然后直接使用 [DefaultTextStyle.new] 构造函数创建一个新的 [DefaultTextStyle]。具体做法可参见下方源码中的示例（因为这本质上就是此构造函数所做的事）。

如果提供了 [textHeightBehavior]，现有配置将被完全替换。要保留原 [textHeightBehavior] 的部分设置，需手动通过 [DefaultTextStyle.of] 获取环境中的 [DefaultTextStyle]。

### of

```dart
DefaultTextStyle of(BuildContext context)
```

包含给定 context 的最近的此类实例。

如果不存在这样的实例，则返回由 [DefaultTextStyle.fallback] 创建的、包含回退值的实例。

典型用法如下：

```dart
DefaultTextStyle style = DefaultTextStyle.of(context);
```

## 实例属性

### maxLines

文本可跨越的最大行数（可选），超出部分会视需要换行。如果文本超出给定行数，将根据 [overflow] 进行截断。

如果此值为 1，文本将不换行。否则，文本会在容器边缘处换行。

如果此值非 null，即便 [Text.maxLines] 显式设为 null，也会被此值覆盖。

### overflow

应如何处理视觉溢出。

如果 [softWrap] 为 true 或 null，导致溢出的字形及其后续字形将不会被渲染。否则，将按照给定的溢出选项显示。

### softWrap

文本是否应在软换行处换行。

如果为 false，文本中的字形会被排列得如同拥有无限的水平空间。

这也决定了 [overflow] 属性的行为。如果此值为 true 或 null，导致溢出的字形及其后续字形将不会被渲染。

### style

要应用的文本样式。

### textAlign

Text 组件中每行文本应如何水平对齐。

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}

### textWidthBasis

计算 Text 宽度时使用的策略。

可能的取值及其含义参见 [TextWidthBasis]。
