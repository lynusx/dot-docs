---
title: Card
slug: Card-class
---

一个 Material Design 卡片：一个带有轻微圆角和高度阴影的面板。

卡片是一张 [Material]，用于展示一些相关信息，例如专辑、地理位置、餐食、联系方式等。

运行效果如下：

![A card with a slight shadow, consisting of two rows, one with an icon and some text describing a musical, and the other with buttons for buying tickets or listening to the show.](https://flutter.github.io/assets-for-api-docs/assets/material/card.png)

<callout-box>

此示例展示了如何创建一个 [Card] 组件，用于展示专辑信息和两个操作按钮。

{@macro material_ui.dartpad_guide}

{@example /example/lib/card/card.0.dart#body}

</callout-box>

有时卡片本身就是主要的操作区域。卡片可以是一个大的触摸目标，点击时显示详情页面。

<callout-box>

此示例展示了如何创建一个可点击的 [Card] 组件。点击此 [Card] 时，其内部的 [InkWell] 会显示一个填满整个卡片的“水波纹”效果。

{@macro material_ui.dartpad_guide}

{@example /example/lib/card/card.1.dart#body}

</callout-box>

对于 Material Design 2（即 [ThemeData.useMaterial3] 为 false 时），只有一种卡片类型：凸起卡片。在该模式下，具名构造函数（[Card.filled]、[Card.outlined]）的行为与默认的 [Card] 相同。

对于 Material Design 3（即 [ThemeData.useMaterial3] 为 true 时），提供三种视觉变体：默认的 [Card]（凸起）、[Card.filled] 和 [Card.outlined]。所有变体共用同一个主题类 [CardThemeData]，因此主题属性（例如 [CardThemeData.shape]）会应用于该主题作用域内的每一种卡片变体。

<callout-box>

此示例展示了如何创建凸起、填充和描边这三种类型的 [Card] 组件，具体说明参见：https://m3.material.io/components/cards/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/card/card.2.dart#body}

</callout-box>

另请参阅：

- [ListTile]，用于在卡片中显示图标和文本。
- [showDialog]，用于显示一个模态卡片。
- <https://material.io/design/components/cards.html>
- <https://m3.material.io/components/cards>

## 构造函数

### new

```dart
const Card({
  super.key,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  ShapeBorder? shape,
  bool borderOnForeground = true,
  EdgeInsetsGeometry? margin,
  Clip? clipBehavior,
  Widget? child,
  bool semanticContainer = true,
})
```

创建 Card 的凸起变体。

凸起卡片带有投影，与背景的分离感比填充卡片更强，但弱于描边卡片。

[elevation] 必须为 null 或非负数。

### filled

```dart
const Card.filled({
  super.key,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  ShapeBorder? shape,
  bool borderOnForeground = true,
  EdgeInsetsGeometry? margin,
  Clip? clipBehavior,
  Widget? child,
  bool semanticContainer = true,
})
```

创建 Card 的填充变体。

填充卡片与背景之间有细微的分离感，其强调程度低于凸起卡片（默认）或描边卡片。

如果 [ThemeData.useMaterial3] 为 false，此构造函数与 [Card] 的默认构造函数等效。

### outlined

```dart
const Card.outlined({
  super.key,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  ShapeBorder? shape,
  bool borderOnForeground = true,
  EdgeInsetsGeometry? margin,
  Clip? clipBehavior,
  Widget? child,
  bool semanticContainer = true,
})
```

创建 Card 的描边变体。

描边卡片在容器周围有一圈可见边界，强调程度比其他类型更高。

卡片的描边由 [shape] 属性定义。默认情况下，卡片使用一个 [RoundedRectangleBorder]，圆角半径为 12.0，边框宽度为 1.0，颜色取自 [ColorScheme.outlineVariant]。如果提供自定义 [shape]，建议使用带有非空 [OutlinedBorder.side] 的 [OutlinedBorder]，以保持边框可见。

如果 [ThemeData.useMaterial3] 为 false，此构造函数与 [Card] 的默认构造函数等效。

## 实例属性

### borderOnForeground

是否在 [child] 前面绘制 [shape] 边框。

默认值为 true。如果为 false，边框将绘制在 [child] 后面。

### child

此组件在组件树中下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

如果此属性为 null，则使用环境中的 [CardThemeData.clipBehavior]。如果该值也为 null，则行为为 [Clip.none]。

### color

卡片的背景颜色。

定义卡片的 [Material.color]。

如果此属性为 null，则使用环境中的 [CardTheme.color]。如果该值也为 null，且 [ThemeData.useMaterial3] 为 true，则使用 [ThemeData.colorScheme] 的 [ColorScheme.surfaceContainerLow]。否则使用 [ThemeData.cardColor]。

### elevation

放置此卡片的 z 坐标，用于控制卡片下方阴影的大小。

定义卡片的 [Material.elevation]。

如果此属性为 null，则使用环境中的 [CardThemeData.elevation]。如果该值也为 null，默认值为 1.0。

### margin

卡片周围的空白区域。

定义卡片外部的 [Container.margin]。

如果此属性为 null，则使用环境中的 [CardThemeData.margin]。如果该值也为 null，默认边距为四周各 4.0 逻辑像素：`EdgeInsets.all(4.0)`。

### semanticContainer

此组件是表示单个语义容器，还是（若为 false）表示一组独立的语义节点。

默认为 true。

将此标志设置为 true 会尝试将所有子组件的语义合并到此节点中。将此标志设置为 false 会强制所有子语义节点保持独立。

如果卡片包含多种不同类型的内容，此标志应设置为 false。

### shadowColor

在卡片下方绘制阴影所用的颜色。

如果为 null，则使用环境中的 [CardThemeData.shadowColor]。如果该值也为 null，则使用整体主题的 [ThemeData.shadowColor]（默认黑色）。

### shape

卡片 [Material] 的形状。

定义卡片的 [Material.shape]。

如果为 null，则使用 [ThemeData.cardTheme] 中环境的 [CardTheme.shape]。如果该值也为 null，则形状默认为 [RoundedRectangleBorder]。当 [ThemeData.useMaterial3] 为 true 时，默认圆角半径为 12.0，否则为 4.0。对于 Material 3 描边卡片，默认 [shape] 还包含一个边框侧（参见 [OutlinedBorder.side]）。

### surfaceTintColor

作为叠加层用于 [color] 之上、以指示高度的颜色。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的表面（surface）和表面容器（surface container），提供了更高的灵活性。框架的意图是最终从中移除表面色调叠加颜色。

如果此属性为 null，则不应用任何叠加层。否则，此颜色会以与 [elevation] 相关的不透明度叠加在 [color] 之上，用于绘制卡片的背景。

默认值为 [Colors.transparent]。

有关此叠加层如何应用的更多详情，参见 [Material.surfaceTintColor]。
