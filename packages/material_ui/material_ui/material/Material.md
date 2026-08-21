---
title: Material
slug: Material-class
---

一块 Material（材质）。

Material 组件负责以下工作：

1. 裁剪：如果 [clipBehavior] 不是 [Clip.none]，Material 会将其组件子树裁剪为 [shape]、[type] 和 [borderRadius] 指定的形状。出于性能考虑，[clipBehavior] 默认是 [Clip.none]。有关这如何影响 [Ink] 组件裁剪的示例，请参阅 [Ink]。2. 高度（elevation）：Material 会将其组件子树沿 Z 轴抬高 [elevation] 像素，并绘制相应的阴影。3. 水波纹效果：Material 会在其子组件下方显示由 [InkFeature]（如 [InkSplash] 和 [InkHighlight]）实现的水波纹效果。

## Material 隐喻

Material 是 Material Design 中的核心隐喻。每一块 Material 都存在于特定的高度（elevation），这决定了该 Material 在视觉上与其他 Material 的关系，以及它投射阴影的方式。

大多数用户界面元素在概念上要么是印刷在一块 Material 上，要么本身就由 Material 构成。Material 会通过 [InkSplash] 和 [InkHighlight] 效果对用户输入做出反应。要触发 Material 上的反应，可使用通过 [Material.of] 获取的 [MaterialInkController]。

通常，[Material] 的特性不应随时间改变（例如，[Material] 不应改变其 [color]、[shadowColor] 或 [type]）。[elevation]、[shadowColor] 和 [surfaceTintColor] 的变化会在 [animationDuration] 内产生动画。如果 [type] 不是 [MaterialType.transparency]，且前后两个 [shape] 值之间支持 [ShapeBorder.lerp]，那么 [shape] 的变化也会产生动画。形状变化同样会在 [animationDuration] 内产生动画。

## 形状

Material 的形状由 [shape]、[type] 和 [borderRadius] 决定。

- 如果 [shape] 非空，则由它决定形状。
- 如果 [shape] 为空且 [borderRadius] 非空，则形状为圆角矩形，圆角由 [borderRadius] 指定。
- 如果 [shape] 和 [borderRadius] 均为空，则由 [type] 按以下方式决定形状：
- [MaterialType.canvas]：默认的 Material 形状为矩形。
- [MaterialType.card]：默认的 Material 形状为带圆角的矩形，圆角半径由 [kMaterialEdges] 指定。
- [MaterialType.circle]：默认的 Material 形状为圆形。
- [MaterialType.button]：默认的 Material 形状为带圆角的矩形，圆角半径由 [kMaterialEdges] 指定。
- [MaterialType.transparency]：默认的 Material 形状为矩形。

## 边框

如果 [shape] 非空，则其边框（如果有）也会被绘制。

## 布局变化通知

如果布局发生变化（例如因为 Material 上有一个列表且已被滚动），必须在相关子树上派发 [LayoutChangedNotification]。这尤其意味着不应将过渡动画（例如 [SlideTransition]）放在 [Material] 组件内部，用来移动包含 [InkResponse]、[InkWell]、[Ink] 或其他使用 [InkFeature] 机制的组件的子树。否则，进行中的水波纹效果（例如水波纹扩散和水波纹高亮）不会随新布局移动。

## 在 Material 上方绘制

Material 组件通常会触发其最近的 Material 祖先上的反应。例如，当指针悬停在列表项上时，[ListTile.hoverColor] 会触发其 Material 上的反应。如果它们与该 Material 之间的任何组件以遮挡 Material 的方式进行绘制（例如在 [DecoratedBox] 上设置 [BoxDecoration.color]），这些反应就会被遮挡。要避免这种情况，请使用 [InkDecoration] 来装饰 Material 本身。

另请参阅：

- [MergeableMaterial]：可以拆分和重新合并的一块 Material。
- [Card]：[type] 为 [MaterialType.card] 的 [Material] 的封装组件。
- <https://material.io/design/>
- <https://m3.material.io/styles/color/the-color-system/color-roles>

## 构造函数

### new

```dart
const Material({
  super.key,
  MaterialType type = MaterialType.canvas,
  double elevation = 0.0,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  TextStyle? textStyle,
  BorderRadiusGeometry? borderRadius,
  ShapeBorder? shape,
  bool borderOnForeground = true,
  Clip clipBehavior = Clip.none,
  Duration animationDuration = kThemeChangeDuration,
  Widget? child,
  bool animateColor = false,
})
```

创建一块 Material。

[elevation] 必须为非负数。

如果指定了 [shape]，则 [borderRadius] 属性必须为 null，且 [type] 属性不能是 [MaterialType.circle]。如果指定了 [borderRadius]，则 [type] 属性同样不能是 [MaterialType.circle]。这两种限制都是为了捕获可能出现的错误。

## 静态属性

### defaultSplashRadius

水波纹扩散效果的默认半径，单位为逻辑像素。

## 静态方法

### maybeOf

```dart
MaterialInkController? maybeOf(BuildContext context)
```

在最近的 [LookupBoundary] 范围内，从包含给定 context 的最近一个此类实例中获取水波纹控制器。

典型用法如下：

```dart
MaterialInkController? inkController = Material.maybeOf(context);
```

此方法可能开销较大（因为它会遍历元素树）。

另请参阅：

- [Material.of]：与此方法类似，但在找不到 [Material] 祖先时会触发断言。

### of

```dart
MaterialInkController of(BuildContext context)
```

在最近的 [LookupBoundary] 范围内，从包含给定 context 的最近一个 [Material] 实例中获取水波纹控制器。

如果找不到 [Material] 组件祖先，此方法会在调试模式下触发断言，并在发布模式下抛出异常。

典型用法如下：

```dart
MaterialInkController inkController = Material.of(context);
```

此方法可能开销较大（因为它会遍历元素树）。

另请参阅：

- [Material.maybeOf]：与此方法类似，但在找不到 [Material] 祖先时返回 null。

## 实例属性

### animateColor

颜色是否应产生动画效果。

### animationDuration

定义 [shape]、[elevation]、[shadowColor]、[surfaceTintColor] 以及高度叠加层（如果应用）的动画变化时长。

默认值为 [kThemeChangeDuration]。

### borderOnForeground

是否在 [child] 前方绘制 [shape] 边框。

默认值为 true。如果为 false，边框会被绘制在 [child] 后方。

### borderRadius

如果非空，此盒子的边角会按此 [BorderRadiusGeometry] 值进行圆角处理。

否则，会使用当前 Material [type] 所指定的边角。

如果 [shape] 非空，则边框半径会被忽略。

若 [type] 为 [MaterialType.circle]，则必须为 null。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### color

用于绘制 Material 的颜色。

必须是不透明的。要创建透明的 Material，请使用 [MaterialType.transparency]。

如果 [ThemeData.useMaterial3] 为 true，则可能会在此颜色之上应用一层可选的 [surfaceTintColor] 叠加层，以表示高度。

如果 [ThemeData.useMaterial3] 为 false，且 [ThemeData.applyElevationOverlayColor] 为 true，且 [ThemeData.brightness] 为 [Brightness.dark]，则会在此颜色之上合成一层半透明的叠加颜色以表示高度。Material Design 3 不再需要这种做法，因为它改用 [surfaceTintColor]。

默认情况下，颜色由 Material 的 [type] 派生而来。

### elevation

{@template material_ui.material.elevation}
此 Material 相对于其父组件放置的 z 坐标。

它控制 Material 下方阴影的大小，以及高度叠加颜色（如果应用）的不透明度。

如果此值非零，Material 的内容会被裁剪，因为该组件在概念上定义了一块独立的、印刷有内容的 Material。

默认值为 0。更改此值会使阴影以及高度叠加层或表面色调，在 [Material.animationDuration] 内产生动画变化。

该值为非负数。

另请参阅：

- [ThemeData.useMaterial3]：定义是使用表面色调还是高度叠加层来表示高度。
- [ThemeData.applyElevationOverlayColor]：控制是否应用叠加颜色来表示高度。
- [Material.color]：可能会应用高度叠加层的颜色。
- [Material.shadowColor]：用作投影阴影的颜色。
- [Material.surfaceTintColor]：用作表示高度的叠加色调。
  {@endtemplate}

### shadowColor

用于绘制 Material 下方阴影的颜色。

{@template material_ui.material.shadowColor}
如果为 null 且 [ThemeData.useMaterial3] 为 true，则会使用 [ThemeData] 的 [ColorScheme.shadow]。如果 [ThemeData.useMaterial3] 为 false，则会使用 [ThemeData.shadowColor]。

要在 [elevation] 大于 0 时移除投影阴影，可将 [shadowColor] 设置为 [Colors.transparent]。

另请参阅：

- [ThemeData.useMaterial3]：当此属性为 null 时，决定其默认值。
- [ThemeData.applyElevationOverlayColor]：控制深色主题下高度叠加层的开关。
  {@endtemplate}

### shape

定义 Material 的形状及其阴影。

{@template material_ui.material.shape}
如果 shape 非空，[borderRadius] 会被忽略，Material 的裁剪边界和阴影由该形状定义。

只有当 [elevation] 大于零时才会显示阴影。
{@endtemplate}

### surfaceTintColor

应用于 Material 颜色之上、用于表示高度的表面色调叠加颜色。

{@template material_ui.material.surfaceTintColor}
Material Design 3 引入了一种新方式，让部分组件通过在基础 Material [color] 之上叠加表面色调颜色来表示其高度。该叠加层的不透明度与 Material 的 [elevation] 相关。

如果 [ThemeData.useMaterial3] 为 false，则不使用此属性。

如果 [ThemeData.useMaterial3] 为 true，且 [surfaceTintColor] 既非 null 也不是 [Colors.transparent]，则会以基于 [elevation] 的不透明度，将其叠加到基础 [color] 之上。

否则，不会应用任何表面色调。

另请参阅：

- [ThemeData.useMaterial3]：开启此功能。
- [ElevationOverlay.applySurfaceTint]：用于实现该色调叠加效果。
- https://m3.material.io/styles/color/the-color-system/color-roles：指定叠加层的应用方式。
  {@endtemplate}

### textStyle

此 Material 内文本所使用的排版样式。

### type

要显示的 Material 种类（例如 card 或 canvas）。这会影响组件的形状、形状为矩形时边角的圆润程度，以及默认颜色。
