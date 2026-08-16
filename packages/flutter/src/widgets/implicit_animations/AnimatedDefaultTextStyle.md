---
title: AnimatedDefaultTextStyle
slug: AnimatedDefaultTextStyle-class
---

[DefaultTextStyle] 的动画版本，只要给定的样式发生变化，就会在给定的时长内自动过渡默认文本样式（即应用于没有显式样式的后代 [Text] 组件的文本样式）。

[textAlign]、[softWrap]、[overflow]、[maxLines]、[textWidthBasis] 和 [textHeightBehavior] 属性不会执行动画，变化时会立即生效。

下面是使用此组件效果的示意，使用了 [Curves.elasticInOut] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_default_text_style.mp4}

对于动画效果，你可以选择一个 [curve] 以及一个 [duration]，组件会自动动画过渡到新的默认文本样式。如果你需要对动画有更多控制（例如想在动画中途停止它），可以考虑改用 [DefaultTextStyleTransition]，它接受一个提供好的 [Animation] 作为参数。虽然这样可以精细调整动画，但也需要更多的开发成本，因为你必须手动管理底层 [AnimationController] 的生命周期。

## 构造函数

### new

```dart
const AnimatedDefaultTextStyle({
  Key? key,
  required Widget child,
  required TextStyle style,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对默认文本样式执行动画的组件。

## 实例属性

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### maxLines

文本可跨越的可选最大行数，必要时会换行。

此属性变化时会立即生效，不会执行动画。

更多细节见 [DefaultTextStyle.maxLines]。

### overflow

应如何处理视觉溢出。

此属性变化时会立即生效，不会执行动画。

### softWrap

文本是否应在软换行处断行。

此属性变化时会立即生效，不会执行动画。

更多细节见 [DefaultTextStyle.softWrap]。

### style

目标文本样式。

此属性变化时，样式会在 [duration] 时间内执行动画过渡。

### textAlign

文本应如何水平对齐。

此属性变化时会立即生效，不会执行动画。

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}

### textWidthBasis

计算 Text 宽度时使用的策略。

可能的取值及其含义见 [TextWidthBasis]。
