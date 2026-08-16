---
title: Row
slug: Row-class
---

一个将其子组件在水平方向排列显示的组件。

要让某个子组件扩展以填充可用的水平空间，可以用 [Expanded] 组件包裹该子组件。

[Row] 组件本身不会滚动（通常，[Row] 中的子组件数量超出可用空间会被视为一个错误）。如果你有一排组件，并希望在空间不足时能够滚动，可以考虑使用 [ListView]。

如需垂直方向的对应组件，请参阅 [Column]。

如果你只有一个子组件，可以考虑使用 [Align] 或 [Center] 来定位该子组件。

默认情况下，[crossAxisAlignment] 为 [CrossAxisAlignment.center]，即在垂直轴上使子组件居中。如果多个子组件包含文本，且这些文本的字体度量不同（例如因为它们的 [TextStyle.fontSize] 或其他 [TextStyle] 属性不同，或因使用不同文字体系而使用了不同字体），这很可能导致它们在视觉上出现错位。可以考虑改用 [CrossAxisAlignment.baseline]。

{@tool snippet}

本示例将可用空间在水平方向划分为三份，前两格居中放置文字，第三格居中放置 Flutter 徽标：

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/row.png)

```dart
const Row(
  children: <Widget>[
    Expanded(
      child: Text('Deliver features faster', textAlign: TextAlign.center),
    ),
    Expanded(
      child: Text('Craft beautiful UIs', textAlign: TextAlign.center),
    ),
    Expanded(
      child: FittedBox(
        child: FlutterLogo(),
      ),
    ),
  ],
)
```

{@end-tool}

## 疑难排解

### 为什么我的 row 出现了黄黑相间的警告条纹？

如果 row 中所有不可伸缩的内容（即没有被 [Expanded] 或 [Flexible] 包裹的部分）加起来比 row 本身还宽，那么就称这个 row 发生了溢出。当 row 溢出时，它就没有剩余空间可以分配给它的 [Expanded] 和 [Flexible] 子组件了。row 会通过在发生溢出的边缘绘制一个黄黑相间的条纹警告框来报告这个问题。如果 row 外部还有空间，溢出的具体数值会以红色文字打印出来。

#### 故事时间

举例来说，假设你有下面这段代码：

```dart
const Row(
  children: <Widget>[
    FlutterLogo(),
    Text("Flutter's hot reload helps you quickly and easily experiment, build UIs, add features, and fix bug faster. Experience sub-second reload times, without losing state, on emulators, simulators, and hardware for iOS and Android."),
    Icon(Icons.sentiment_very_satisfied),
  ],
)
```

row 首先请求它的第一个子组件——[FlutterLogo]——按其想要的任意尺寸进行布局。这个 logo 十分友好，欣然决定自己边长为 24 像素。这就为下一个子组件留出了大量空间。接着 row 请求下一个子组件——文本——按其认为最合适的尺寸进行布局。

这时，文本不知道多宽算是过宽，于是说："好吧，那我就要这么～～～～～～～～～～～宽。"，然后远远超出了 row 可用的空间，并且不换行。row 回应道："这不公平，现在我没有剩余空间留给我的其他子组件了！"，于是它生气了，冒出了一条黄黑相间的条纹。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/row_error.png)

解决办法是用 [Expanded] 组件包裹第二个子组件，告诉 row 应该把剩余空间分配给这个子组件：

```dart
const Row(
  children: <Widget>[
    FlutterLogo(),
    Expanded(
      child: Text("Flutter's hot reload helps you quickly and easily experiment, build UIs, add features, and fix bug faster. Experience sub-second reload times, without losing state, on emulators, simulators, and hardware for iOS and Android."),
    ),
    Icon(Icons.sentiment_very_satisfied),
  ],
)
```

现在，row 首先请求 logo 进行布局，然后请求_图标_进行布局。[Icon] 和 logo 一样，也乐于采用一个合理的尺寸（同样恰好是 24 像素，这并非巧合，因为 [FlutterLogo] 和 [Icon] 都遵循环境中的 [IconTheme]）。这样就还剩下一些空间，此时 row 会明确告诉文本它应该有多宽：正好是剩余空间的宽度。文本现在乐于满足这个合理的要求，会在这个宽度内换行，于是你就得到了一段被拆分成多行的文字。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/row_fixed.png)

[textDirection] 属性控制着子组件的渲染方向。[TextDirection.ltr] 是 [Row] 子组件默认的 [textDirection]，因此第一个子组件会渲染在 [Row] 的 `start`（起始）位置，即左侧，后续子组件依次向右排列。如果你想按相反方向（从右到左）排列子组件，可以将 [textDirection] 设为 [TextDirection.rtl]。下面的示例展示了这一点

```dart
const Row(
  textDirection: TextDirection.rtl,
  children: <Widget>[
    FlutterLogo(),
    Expanded(
      child: Text("Flutter's hot reload helps you quickly and easily experiment, build UIs, add features, and fix bug faster. Experience sub-second reload times, without losing state, on emulators, simulators, and hardware for iOS and Android."),
    ),
    Icon(Icons.sentiment_very_satisfied),
  ],
)
```

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/row_textDirection.png)

## 布局算法

_本节介绍框架是如何渲染 [Row] 的。_ _关于盒模型布局的入门介绍，请参阅 [BoxConstraints]。_

[Row] 的布局分六个步骤进行：

1. 对每个 flex 因子为 null 或零的子组件（例如非 [Expanded] 的子组件），使用无界的水平约束和传入的垂直约束进行布局。如果 [crossAxisAlignment] 为 [CrossAxisAlignment.stretch]，则改用与传入的最大高度匹配的紧约束（tight constraints）。2. 按 flex 因子将剩余的水平空间分配给 flex 因子非零的子组件（例如 [Expanded] 的子组件）。例如，flex 因子为 2.0 的子组件获得的水平空间是 flex 因子为 1.0 的子组件的两倍。3. 对剩余的每个子组件，使用与步骤 1 相同的垂直约束进行布局，但不再使用无界的水平约束，而是根据步骤 2 中分配的空间量来确定水平约束。[Flexible.fit] 属性为 [FlexFit.tight] 的子组件会被赋予紧约束（即被强制填满分配的空间），而 [Flexible.fit] 属性为 [FlexFit.loose] 的子组件会被赋予松约束（即不被强制填满分配的空间）。4. [Row] 的高度是其子组件中的最大高度（该高度始终满足传入的垂直约束）。5. [Row] 的宽度由 [mainAxisSize] 属性决定。如果 [mainAxisSize] 属性为 [MainAxisSize.max]，则 [Row] 的宽度为传入约束中的最大宽度。如果 [mainAxisSize] 属性为 [MainAxisSize.min]，则 [Row] 的宽度为各子组件宽度之和（并受传入约束限制）。6. 根据 [mainAxisAlignment] 和 [crossAxisAlignment] 确定每个子组件的位置。例如，如果 [mainAxisAlignment] 为 [MainAxisAlignment.spaceBetween]，那么任何未分配给子组件的水平空间都会被平均分配并放置在各子组件之间。

另请参阅：

- [Column]，其垂直方向的对应组件。
- [Flex]，如果你事先不确定想要水平排列还是垂直排列，可以使用它。
- [Expanded]，用于表示应占据所有剩余空间的子组件。
- [Flexible]，用于表示应共享剩余空间、但可以缩小尺寸（从而留下部分未使用的剩余空间）的子组件。
- [Spacer]，一个占据与其 flex 值成比例空间的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Row({
  Key? key,
  MainAxisAlignment mainAxisAlignment,
  MainAxisSize mainAxisSize,
  CrossAxisAlignment crossAxisAlignment,
  TextDirection? textDirection,
  VerticalDirection verticalDirection,
  TextBaseline? textBaseline,
  double spacing,
  List<Widget> children,
})
```

创建一个子组件的水平数组。

如果 [crossAxisAlignment] 为 [CrossAxisAlignment.baseline]，则 [textBaseline] 不能为 null。

[textDirection] 参数默认为环境中的 [Directionality]（如果存在）。如果没有环境中的 directionality，且需要文本方向来确定布局顺序（除非该 row 没有子组件或只有一个子组件，否则总是需要的），或消除 [mainAxisAlignment] 中 `start` 或 `end` 取值的歧义，则 [textDirection] 不能为 null。
