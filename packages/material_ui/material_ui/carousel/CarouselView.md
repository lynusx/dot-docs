---
title: CarouselView
slug: CarouselView-class
---

一个 Material Design 轮播组件。

[CarouselView] 展示一个可滚动的项目列表，其中每个项目都可以根据所选布局动态改变尺寸。

当 [infinite] 为 true 时，轮播会创建一个无限循环的项目序列，允许在两个方向上连续滚动。

Material Design 3 引入了 4 种轮播布局：

- 多项浏览（Multi-browse）：此布局同时显示至少一个大、中、小的轮播项目。[CarouselView.weighted] 支持此布局。
- 无边界（Uncontained，默认）：此布局显示滚动到容器边缘的项目。[CarouselView] 支持此布局。
- 主打项（Hero）：此布局同时显示至少一个大项目和一个小项目。[CarouselView.weighted] 支持此布局。
- 全屏（Full-screen）：此布局一次显示一个通栏的大项目并垂直滚动。两种构造函数都可以支持全屏布局。

默认构造函数实现的是无边界布局模型，它显示滚动到容器边缘的项目，行为类似于所有子组件尺寸统一的 [ListView]。[CarouselView.weighted] 支持动态项目尺寸——每个项目都会被分配一个权重，用来决定其占据视口的比例。该构造函数有助于创建多项浏览、主打项等布局。若要实现全屏布局：使用 [CarouselView] 时，将 [itemExtent] 设置为屏幕尺寸；使用 [CarouselView.weighted] 时，将 [flexWeights] 数组中只设置一个整数。

<callout-box>

以下代码片段展示了如何在 [CarouselView] 中通过 [itemExtent] 实现垂直全屏轮播。

```dart
Scaffold(
  body: CarouselView(
    scrollDirection: Axis.vertical,
    itemExtent: double.infinity,
    children: List<Widget>.generate(10, (int index) {
      return Center(child: Text('Item $index'));
    }),
  ),
),
```

下面的代码片段展示了如何在 [CarouselView.weighted] 中通过 [flexWeights] 实现同样的垂直全屏轮播。

```dart
Scaffold(
  body: CarouselView.weighted(
    scrollDirection: Axis.vertical,
    flexWeights: const <int>[1], // 或任意正整数，只要数组长度为 1 即可。
    children: List<Widget>.generate(10, (int index) {
      return Center(child: Text('Item $index'));
    }),
  ),
),
```

</callout-box>

在 [CarouselView.weighted] 中，权重是相对比例。例如，若布局权重为 `[3, 2, 1]`，表示第一个可见项目占据视口的 3/6，第二个可见项目占据 2/6，最后一个可见项目占据 1/6。随着轮播滚动，后一个项目的尺寸会逐渐变化为前一个项目的尺寸。因此，当第一个可见项目完全滑出屏幕后，后续项目会遵循与之前相同的布局。使用 [CarouselView.weighted] 有助于构建 [轮播规范](https://m3.material.io/components/carousel/specs) 中所述的多项浏览、主打项、居中对齐主打项和全屏布局。

[CarouselController] 用于控制 [CarouselController.initialItem]，该属性决定了 [CarouselView] 或 [CarouselView.weighted] 首次显示时完全展开的第一个项目。对于 [CarouselView] 来说这很直观，因为视图中每个项目都是固定尺寸。而在 [CarouselView.weighted] 中，例如布局权重为 `[1, 2, 3, 2, 1]`，初始项目为第 4 个（索引 4）时，视图会显示第 2、3、4、5、6 项，权重分别为 1、2、3、2、1。

[CarouselView.itemExtent] 属性必须为非空值，用于定义项目的基础尺寸。项目通常会保持这个尺寸，但在滚动过程中，第一个和最后一个可见项目可能会被轻微压缩。[shrinkExtent] 属性控制这些被压缩项目的最小允许尺寸。

<callout-box>

以下示例展示了 [CarouselView] 和 [CarouselView.weighted] 可以构建的不同轮播布局。

在桌面平台及运行于桌面平台的 Web 上，出于对齐自然行为的考虑，默认禁用了通过鼠标拖动来滚动的功能。

为了进一步对齐这类预期行为，用户可以在滚动鼠标滚轮的同时按住 Shift 键，以水平方向滚动。

这种按键驱动的行为由 [ScrollBehavior.pointerAxisModifiers] 决定，而 [ScrollBehavior.dragDevices] 则管理哪些设备可以拖动一个可滚动组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/carousel/carousel.0.dart#body}

</callout-box>

另请参阅：

- [CarouselController]，控制视图中第一个完全可见的项目。
- [PageView]，一个按页滚动的可滚动列表。

## 构造函数

### new

```dart
const CarouselView({
  super.key,
  EdgeInsets? padding,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? itemClipBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  bool itemSnapping = false,
  double shrinkExtent = 0.0,
  CarouselController? controller,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  ValueChanged<int>? onTap,
  bool enableSplash = true,
  bool infinite = false,
  required double? itemExtent,
  required List<Widget> children,
  ValueChanged<int>? onIndexChanged,
})
```

创建一个 Material Design 轮播。

### builder

```dart
const CarouselView.builder({
  super.key,
  EdgeInsets? padding,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? itemClipBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  bool itemSnapping = false,
  double shrinkExtent = 0.0,
  CarouselController? controller,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  ValueChanged<int>? onTap,
  bool enableSplash = true,
  required double? itemExtent,
  required NullableIndexedWidgetBuilder? itemBuilder,
  int? itemCount,
  ValueChanged<int>? onIndexChanged,
  bool infinite = false,
})
```

创建一个可滚动的轮播，其中固定尺寸的项目按需创建。

该构造函数支持轮播项目的惰性加载，只构建可见（或即将可见）的项目，在处理大量项目时可以提升性能。

[itemBuilder] 回调只会以大于或等于 0 且小于 [itemCount] 的索引调用。

<callout-box>

以下示例展示了如何使用惰性加载创建一个包含 1000 个项目的轮播：

{@macro material_ui.dartpad_guide}

{@example /example/lib/carousel/carousel.1.dart#body}

</callout-box>

另请参阅：

- [CarouselView.new]，创建具有显式子组件的轮播。
- [CarouselView.weighted]，创建具有加权项目的轮播。
- [CarouselView.weightedBuilder]，使用惰性加载创建具有加权项目的轮播。

### weighted

```dart
const CarouselView.weighted({
  super.key,
  EdgeInsets? padding,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? itemClipBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  bool itemSnapping = false,
  double shrinkExtent = 0.0,
  CarouselController? controller,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  bool consumeMaxWeight = true,
  ValueChanged<int>? onTap,
  bool enableSplash = true,
  bool infinite = false,
  required List<int>? flexWeights,
  required List<Widget> children,
  ValueChanged<int>? onIndexChanged,
})
```

创建一个可滚动列表，其中每个子组件的尺寸由提供的 [flexWeights] 动态决定。

[flexWeights] 参数为必需项，用于定义各个子组件的相对尺寸比例。

滚动过程中，每个可见项目的主轴尺寸会根据滚动进度动态变化，交叉轴尺寸则由父级约束决定。当第一个可见项目完全滑出屏幕后，下一个项目会成为新的第一个可见项目，并具有与之前第一个项目相同的尺寸。其余可见项目会保持相对布局不变。

例如，若布局权重为 `[1, 6, 1]`，[flexWeights] 的长度表明同时会有三个项目可见。这些项目的布局为：

- 第一个项目：尺寸为（1 / (1 + 6 + 1)）× 视口尺寸。
- 第二个项目：尺寸为（6 / (1 + 6 + 1)）× 视口尺寸。
- 第三个项目：尺寸为（1 / (1 + 6 + 1)）× 视口尺寸。

假设主轴上的视口尺寸为 800，且第一个项目是项目 0，那么会有三个可见项目，尺寸分别为 100、600 和 100。当项目 0 滑出屏幕时，项目 1 的尺寸会从 600 平滑地减小到 100。例如，若项目 0 已滑出 30%，项目 1 的尺寸应相应减小 600 与 100 之差的 30%，即其尺寸为 600 - 0.3 * (600 - 100)。同样，项目 2 的尺寸会从 100 增大到 600，变为 100 + 0.3 * (600 - 100)。

随着最初可见的项目在滚动过程中改变尺寸，项目 3 会进入视图以填充剩余空间。它的尺寸从最小值 [shrinkExtent]（若未提供 [shrinkExtent] 则为 0）开始，逐渐增大至与最后一个可见项目相同的尺寸（本例中为 100）。

当 [consumeMaxWeight] 设置为 `true` 时，每个子组件在滚动过程中都可以展开以占据最大权重。例如，若 [flexWeights] 为 `[1, 7, 1]`，第一个项目的初始权重为 1。但启用 [consumeMaxWeight] 并向前滚动后，第一个项目可以展开占据权重 7，在其前方留下权重为 1 的空白空间。此特性对于实现 Material Design 3 中所述的 [主打项](https://m3.material.io/components/carousel/specs#b33a5579-d648-42a9-b934-98718d65454f) 和 [居中对齐主打项](https://m3.material.io/components/carousel/specs#92c779ce-de8b-4dee-8201-95d3e429204f) 布局特别有用。

### weightedBuilder

```dart
const CarouselView.weightedBuilder({
  super.key,
  EdgeInsets? padding,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? itemClipBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  bool itemSnapping = false,
  double shrinkExtent = 0.0,
  CarouselController? controller,
  Axis scrollDirection = Axis.horizontal,
  bool reverse = false,
  bool consumeMaxWeight = true,
  ValueChanged<int>? onTap,
  bool enableSplash = true,
  required List<int>? flexWeights,
  required NullableIndexedWidgetBuilder? itemBuilder,
  int? itemCount,
  ValueChanged<int>? onIndexChanged,
  bool infinite = false,
})
```

创建一个可滚动的轮播，其中加权项目按需创建。

该构造函数结合了 [CarouselView.weighted] 的优势与惰性加载能力，在保持加权布局系统的同时按需构建项目。

[flexWeights] 参数决定布局，[itemBuilder] 会在项目变为可见时创建它们。

<callout-box>

以下示例展示了如何使用惰性加载创建加权轮播：

```dart
CarouselView.weightedBuilder(
  flexWeights: const <int>[1, 7, 1],
  itemCount: 100,
  itemBuilder: (BuildContext context, int index) {
    return ColoredBox(
      color: Colors.primaries[index % Colors.primaries.length],
      child: Center(
        child: Text('Item $index'),
      ),
    );
  },
)
```

</callout-box>

另请参阅：

- [CarouselView.new]，创建具有显式子组件的轮播。
- [CarouselView.weighted]，创建具有加权项目的轮播。
- [CarouselView.builder]，使用惰性加载创建具有固定尺寸项目的轮播。

## 实例属性

### backgroundColor

每个轮播项目的背景颜色。

默认为 [ColorScheme.surface]。

### children

轮播的子组件。

### consumeMaxWeight

是否允许折叠的项目展开到最大尺寸。

若为 false，轮播的布局不会改变。这在 [CarouselView.weighted] 的权重列表中间为最大项目、两侧至少各有一个小项目（例如 `[1, 7, 1, 1]`）时特别有用：此时若该属性为 false，第一个和最后两个项目无法展开到最大尺寸；若为 true，则第一个项目前方或最后一个项目后方会留出一些空间，使每个项目都有机会完全展开。

默认为 true。

### controller

一个可用于控制该滚动视图滚动位置的对象。

### elevation

每个轮播项目的 z 坐标。

默认为 0.0。

### enableSplash

决定是否用一个 [InkWell] 覆盖每个轮播项目。

若为 true，点击项目会按照 [ThemeData.splashFactory] 的定义产生水波纹效果。

将其设置为 false 可以让 [children] 响应用户手势。

默认为 true。

### flexWeights

每个可见子组件在视口中应占据的权重。

[flexWeights] 的长度表示视口中同时应可见的项目数量。例如，将 [flexWeights] 设置为 `<int>[3, 2, 1]` 表示有 3 个轮播项目，其尺寸分别为视口尺寸的 3/6、2/6 和 1/6。

该属性在 [CarouselView.weighted] 中是必需的；在默认的 [CarouselView] 中为 null。这些整数必须大于 0。

### infinite

轮播是否应无限循环。

若为 true，轮播会创建一个无限循环的项目序列，允许在两个方向上连续滚动。

默认为 false。

### itemBuilder

按需调用以构建轮播项目。

仅会以大于或等于 0 且小于 [itemCount]（若 [itemCount] 非空）的索引调用。

若要求构建一个超出已有数量的索引对应的组件，应返回 null。

### itemClipBehavior

每个轮播项目的裁剪行为。

项目内容是否会被裁剪取决于此选项。有关不同裁剪选项的更多详情，请参阅 [Clip] 枚举。

默认为 [Clip.antiAlias]。

### itemCount

轮播中的项目数量。

若为 null，轮播会持续构建项目，直到 [itemBuilder] 返回 null。

当 [infinite] 为 true 时，轮播会无限循环。

### itemExtent

强制子组件在主轴上具有的尺寸。

项目尺寸不应超过轮播视图占用的可用空间，以确保至少有一个项目完全可见。

该属性在 [CarouselView] 中是必需的；在 [CarouselView.weighted] 中为 null。

### itemSnapping

轮播是否应持续滚动到上一个/下一个项目，以维持原始布局。

默认为 false。

### onIndexChanged

{@template material_ui.CarouselView.onIndexChanged}
首个项目发生变化时调用的回调。

首个项目是轮播视图中第一个可见的项目。

只有当首个项目完全移出视图（无论是由于用户交互还是程序控制的滚动）时，此回调才会触发。若首个项目仍部分可见，首个项目的索引不会改变，回调也不会被调用。
{@endtemplate}

示例：

```dart
CarouselView(
  itemExtent: 200.0,
  onIndexChanged: (int index) {
    print('首个项目已变为：$index');
  },
  children: <Widget>[
    Container(color: Colors.red),
    Container(color: Colors.green),
    Container(color: Colors.blue),
  ],
)
```

### onTap

在 [children] 中的某一项被点击时调用。

### overlayColor

用于指示轮播项目处于按下、悬停或聚焦状态的高亮颜色。

默认值为：

- [WidgetState.pressed]——不透明度为 0.1 的 [ColorScheme.onSurface]
- [WidgetState.hovered]——不透明度为 0.08 的 [ColorScheme.onSurface]
- [WidgetState.focused]——不透明度为 0.1 的 [ColorScheme.onSurface]

### padding

围绕每个轮播项目的空间大小。

默认为 [EdgeInsets.all] 4 像素。

### reverse

轮播列表是否沿阅读方向滚动。

例如，若阅读方向为从左到右，且 [scrollDirection] 为 [Axis.horizontal]，则当 [reverse] 为 false 时轮播从左向右滚动，为 true 时从右向左滚动。

类似地，若 [scrollDirection] 为 [Axis.vertical]，则当 [reverse] 为 false 时轮播视图从上向下滚动，为 true 时从下向上滚动。

默认为 false。

### scrollDirection

滚动视图偏移量随每个项目增加所沿的 [Axis]。

默认为 [Axis.horizontal]。

### shape

每个轮播项目的 [Material] 的形状。

定义每个项目的 [Material.shape]。

默认为圆角半径为 28.0 的 [RoundedRectangleBorder]。

### shrinkExtent

轮播项目在滚动过渡期间，主轴方向上允许的最小尺寸。

轮播滚动时，第一个可见项目会被固定并逐渐收缩，直到达到这个最小尺寸后才滑出屏幕。类似地，最后一个可见项目会以这个最小尺寸进入视口，然后展开到完整的 [itemExtent]。

如果最后一个可见项目在视口中剩余的空间大于定义的 [shrinkExtent]，[shrinkExtent] 会动态调整以匹配这部分剩余空间，从而确保尺寸过渡平滑。

默认为 0.0。设置为 0.0 可以让项目在 0.0 与完整项目尺寸之间完全收缩/展开。如果最后一个可见项目在视口中剩余的空间大于定义的 [shrinkExtent]，[shrinkExtent] 会动态调整以匹配这部分剩余空间，从而确保尺寸过渡平滑。
