---
title: OverflowBar
slug: OverflowBar-class
---

一个将其 [children] 以行的形式布局的组件，但当子组件"溢出"可用水平空间时，会改为以列的形式布局。

该组件的宽度会扩展以容纳其子组件和指定的 [spacing]，直到发生溢出为止。溢出后的列会占用全部可用宽度。[overflowAlignment] 定义了每个子组件在溢出列中的对齐方式，[overflowSpacing] 定义了各子组件之间的间距。

子组件在水平布局中出现的顺序由 [textDirection] 决定，与 [Row] 组件的规则相同。如果布局发生溢出，则子组件在其列中的顺序改为由 [overflowDirection] 指定。

{@tool dartpad}
此示例定义了一个简单近似的对话框布局，其中对话框操作按钮的布局由 [OverflowBar] 定义。内容被包裹在 [SingleChildScrollView] 中，因此即使发生溢出，无论可用的垂直空间有多少，操作按钮始终都可以通过滚动访问到。

** See code in examples/api/lib/widgets/overflow_bar/overflow_bar.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const OverflowBar({
  Key? key,
  double spacing = 0.0,
  MainAxisAlignment? alignment,
  double overflowSpacing = 0.0,
  OverflowBarAlignment overflowAlignment = OverflowBarAlignment.start,
  VerticalDirection overflowDirection = VerticalDirection.down,
  TextDirection? textDirection,
  List<Widget> children,
})
```

构造一个 OverflowBar。

## 实例属性

### alignment

按照与 [Row.mainAxisAlignment] 相同的规则定义 [children] 的水平布局。

如果此属性非 null，并且以 [spacing] 分隔的 [children] 在可用宽度内容纳得下，那么溢出栏（overflow bar）会尽可能宽。如果子组件在可用宽度内容纳不下，则此属性会被忽略，转而应用 [overflowAlignment]。

如果此属性为 null（默认值），则溢出栏的宽度不会超过布局以 [spacing] 分隔的 [children] 所需的宽度（并受限于传入的约束）。

如果 [alignment] 取值为 [MainAxisAlignment.spaceAround]、[MainAxisAlignment.spaceBetween] 或 [MainAxisAlignment.spaceEvenly] 之一，则 [spacing] 参数仅用于判断水平布局是否会溢出。

默认值为 null。

另请参阅：

- [overflowAlignment]，即 [children] 在垂直"溢出"布局中的水平对齐方式。

### overflowAlignment

[children] 在垂直"溢出"布局中的水平对齐方式。

此参数仅在水平布局发生溢出时使用，即当 [children] 和 [spacing] 所需的水平空间不足时。在这种情况下，溢出栏会扩展以填满可用宽度，并将其 [children] 以列的形式布局。该列中每个子组件的水平对齐方式由此参数和 [textDirection] 共同决定。如果 [textDirection] 为 [TextDirection.ltr]，则在取值为 [OverflowBarAlignment.start] 时每个子组件会与可用空间的左边缘对齐，在取值为 [OverflowBarAlignment.end] 时与可用空间的右边缘对齐。类似地，如果 [textDirection] 为 [TextDirection.rtl]，则在取值为 [OverflowBarAlignment.start] 时每个子组件会与可用空间的右边缘对齐，在取值为 [OverflowBarAlignment.end] 时与可用空间的左边缘对齐。取值为 [OverflowBarAlignment.center] 时，每个子组件都会在可用空间内水平居中。

默认值为 [OverflowBarAlignment.start]。

另请参阅：

- [alignment]，当以 [spacing] 分隔的子组件在可用空间内容纳得下时，用于定义 [children] 的水平布局（遵循与 [Row.mainAxisAlignment] 相同的规则）。
- [overflowDirection]，当水平布局发生溢出时，用于定义 [OverflowBar] 子组件出现的顺序。

### overflowDirection

当水平布局发生溢出时，定义 [children] 出现的顺序。

此参数仅在水平布局发生溢出时使用，即当 [children] 和 [spacing] 所需的水平空间不足时。

如果子组件无法容纳在单独一行中，则会以列的形式排列。如果此属性设置为 [VerticalDirection.down]，第一个子组件会位于列的顶部，因为它"从"顶部"开始""到"底部"结束"。反之，如果此属性设置为 [VerticalDirection.up]，第一个子组件会位于列的底部，因为它"从"底部"开始""到"顶部"结束"。

默认值为 [VerticalDirection.down]。

另请参阅：

- [overflowAlignment]，用于定义子组件在垂直"溢出"布局中的水平对齐方式。

### overflowSpacing

在垂直"溢出"布局中，[children] 之间间隙的高度。

此参数仅在水平布局发生溢出时使用，即当 [children] 和 [spacing] 所需的水平空间不足时。

默认值为 0.0。

另请参阅：

- [spacing]，即默认水平布局中每对相邻子组件之间间隙的宽度。

### spacing

在默认水平布局中，[children] 之间间隙的宽度。

如果水平布局发生溢出，则改为使用 [overflowSpacing]。

默认值为 0.0。

### textDirection

决定 [children] 在默认水平布局中出现的顺序，以及在垂直溢出布局中 [OverflowBarAlignment.start] 和 [OverflowBarAlignment.end] 的具体含义。

对于默认水平布局，如果 [textDirection] 为 [TextDirection.rtl]，则最后一个子组件会最先布局。如果 [textDirection] 为 [TextDirection.ltr]，则第一个子组件会最先布局。

如果此参数为 null，则使用 `Directionality.of(context)` 的值。

另请参阅：

- [overflowDirection]，当水平布局发生溢出时，用于定义 [OverflowBar] 子组件出现的顺序。
- [Directionality]，用于定义文本以及对文本方向敏感的渲染对象所处环境的方向性。
