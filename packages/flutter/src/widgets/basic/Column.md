---
title: Column
slug: Column-class
---

一个将其子组件在垂直方向排列显示的组件。

要让某个子组件扩展以填充可用的垂直空间，可以用 [Expanded] 组件包裹该子组件。

[Column] 组件本身不会滚动（通常，[Column] 中的子组件数量超出可用空间会被视为一个错误）。如果你有一排组件，并希望在空间不足时能够滚动，可以考虑使用 [ListView]。

如需水平方向的对应组件，请参阅 [Row]。

如果你只有一个子组件，可以考虑使用 [Align] 或 [Center] 来定位该子组件。

{@tool snippet}

本示例使用 [Column] 垂直排列三个组件，最后一个组件被设置为填充所有剩余空间。

![Using the Column in this way creates two short lines of text with a large Flutter underneath.](https://flutter.github.io/assets-for-api-docs/assets/widgets/column.png)

```dart
const Column(
  children: <Widget>[
    Text('Deliver features faster'),
    Text('Craft beautiful UIs'),
    Expanded(
      child: FittedBox(
        child: FlutterLogo(),
      ),
    ),
  ],
)
```

{@end-tool}
{@tool snippet}

在上面的示例中，每一行的文字和图标都居中显示。在下面的示例中，[crossAxisAlignment] 被设为 [CrossAxisAlignment.start]，因此子组件左对齐。[mainAxisSize] 被设为 [MainAxisSize.min]，因此这个 column 会收缩以适应子组件。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/column_properties.png)

```dart
Column(
  crossAxisAlignment: CrossAxisAlignment.start,
  mainAxisSize: MainAxisSize.min,
  children: <Widget>[
    const Text('We move under cover and we move as one'),
    const Text('Through the night, we have one shot to live another day'),
    const Text('We cannot let a stray gunshot give us away'),
    const Text('We will fight up close, seize the moment and stay in it'),
    const Text("It's either that or meet the business end of a bayonet"),
    const Text("The code word is 'Rochambeau,' dig me?"),
    Text('Rochambeau!', style: DefaultTextStyle.of(context).style.apply(fontSizeFactor: 2.0)),
  ],
)
```

{@end-tool}

## 疑难排解

### 当传入的垂直约束是无界的时

当 [Column] 有一个或多个 [Expanded] 或 [Flexible] 子组件，且被放置在另一个 [Column]、[ListView]，或其他不为 [Column] 提供最大高度约束的上下文中时，你会在运行时得到一个异常，提示存在具有非零 flex 值的子组件，但垂直约束是无界的。

如该异常附带的详细信息所述，问题在于使用 [Flexible] 或 [Expanded] 意味着在布局完所有其他子组件后，剩余空间必须被平分，但如果传入的垂直约束是无界的，剩余空间就是无限的。

解决这个问题的关键通常在于弄清楚为什么 [Column] 收到的是无界的垂直约束。

导致这种情况的一个常见原因是，[Column] 被放置在另一个 [Column] 中（内层嵌套的 [Column] 外面没有使用 [Expanded] 或 [Flexible] 包裹）。当 [Column] 对其非 flex 子组件（即外面既没有 [Expanded] 也没有 [Flexible] 包裹的子组件）进行布局时，会给它们无界的约束，使它们能够自行确定尺寸（传入无界约束通常意味着告知子组件应该收缩以适应其内容）。这种情况下的解决办法通常只需用 [Expanded] 包裹内层的 column，表明它应该占据外层 column 的剩余空间，而不是可以随意占用任意大小的空间。

出现这条提示信息的另一个原因是，将 [Column] 嵌套在 [ListView] 或其他垂直可滚动组件中。在这种场景下，垂直方向确实存在无限空间（垂直滚动列表的整个意义就在于允许垂直方向的无限空间）。在这类场景中，通常值得思考的是：内层的 [Column] 为什么需要一个 [Expanded] 或 [Flexible] 子组件——内层的子组件实际上应该是多大的尺寸？这种情况下的解决办法通常是移除内层子组件外面的 [Expanded] 或 [Flexible] 组件。

{@youtube 560 315 https://www.youtube.com/watch?v=jckqXR5CrPI}

关于约束的更多讨论，请参阅 [BoxConstraints]。

### 黄黑相间的条纹横幅

当 [Column] 的内容超出可用空间时，[Column] 会溢出，内容会被裁剪。在调试模式下，会在溢出的边缘渲染一条黄黑相间的条纹横幅来提示这个问题，并在 [Column] 下方打印一条消息，说明检测到的溢出量。

通常的解决办法是使用 [ListView] 而不是 [Column]，以便在垂直空间不足时让内容可以滚动。

## 布局算法

_本节介绍框架是如何渲染 [Column] 的。_ _关于盒模型布局的入门介绍，请参阅 [BoxConstraints]。_

[Column] 的布局分六个步骤进行：

1. 对每个 flex 因子为 null 或零的子组件（例如非 [Expanded] 的子组件），使用无界的垂直约束和传入的水平约束进行布局。如果 [crossAxisAlignment] 为 [CrossAxisAlignment.stretch]，则改用与传入的最大宽度匹配的紧约束（tight constraints）。2. 按 flex 因子将剩余的垂直空间分配给 flex 因子非零的子组件（例如 [Expanded] 的子组件）。例如，flex 因子为 2.0 的子组件获得的垂直空间是 flex 因子为 1.0 的子组件的两倍。3. 对剩余的每个子组件，使用与步骤 1 相同的水平约束进行布局，但不再使用无界的垂直约束，而是根据步骤 2 中分配的空间量来确定垂直约束。[Flexible.fit] 属性为 [FlexFit.tight] 的子组件会被赋予紧约束（即被强制填满分配的空间），而 [Flexible.fit] 属性为 [FlexFit.loose] 的子组件会被赋予松约束（即不被强制填满分配的空间）。4. [Column] 的宽度是其子组件中的最大宽度（该宽度始终满足传入的水平约束）。5. [Column] 的高度由 [mainAxisSize] 属性决定。如果 [mainAxisSize] 属性为 [MainAxisSize.max]，则 [Column] 的高度为传入约束中的最大高度。如果 [mainAxisSize] 属性为 [MainAxisSize.min]，则 [Column] 的高度为各子组件高度之和（并受传入约束限制）。6. 根据 [mainAxisAlignment] 和 [crossAxisAlignment] 确定每个子组件的位置。例如，如果 [mainAxisAlignment] 为 [MainAxisAlignment.spaceBetween]，那么任何未分配给子组件的垂直空间都会被平均分配并放置在各子组件之间。

另请参阅：

- [Row]，其水平方向的对应组件。
- [Flex]，如果你事先不确定想要水平排列还是垂直排列，可以使用它。
- [Expanded]，用于表示应占据所有剩余空间的子组件。
- [Flexible]，用于表示应共享剩余空间、但可以缩小尺寸（从而留下部分未使用的剩余空间）的子组件。
- [SingleChildScrollView]，其文档讨论了在滚动容器中使用 [Column] 的一些方式。
- [Spacer]，一个占据与其 flex 值成比例空间的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Column({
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

创建一个子组件的垂直数组。

如果 [crossAxisAlignment] 为 [CrossAxisAlignment.baseline]，则 [textBaseline] 不能为 null。

[textDirection] 参数默认为环境中的 [Directionality]（如果存在）。如果没有环境中的 directionality，且需要文本方向来消除 [crossAxisAlignment] 中 `start` 或 `end` 取值的歧义，则 [textDirection] 不能为 null。
