---
title: DefaultTextStyleTransition
slug: DefaultTextStyleTransition-class
---

[DefaultTextStyle] 的动画版本，用于对其 [TextStyle] 的各项属性做动画。

{@tool dartpad}
以下代码实现了 [DefaultTextStyleTransition]，展示了粗体蓝色字体与细体红色字体之间的过渡效果。

** See code in examples/api/lib/widgets/transitions/default_text_style_transition.0.dart **
{@end-tool}

另请参阅：

- [AnimatedDefaultTextStyle]：无需显式传入 [Animation] 参数即可对文字样式的变化做动画。
- [DefaultTextStyle]：同样为其后代组件定义 [TextStyle]，但不带动画。

## 构造函数

### new

```dart
const DefaultTextStyleTransition({
  Key? key,
  required Animation<TextStyle> style,
  required Widget child,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
})
```

创建一个动画版的 [DefaultTextStyle]，其 [TextStyle] 动画会更新该组件。

## 实例属性

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### maxLines

文本可跨越的可选最大行数，超出时会自动换行。

更多细节参见 [DefaultTextStyle.maxLines]。

### overflow

应如何处理视觉溢出。

### softWrap

文本是否应在软换行处断行。

更多细节参见 [DefaultTextStyle.softWrap]。

### style

无 setter
控制后代组件文字样式的动画。

### textAlign

文本应如何水平对齐。
