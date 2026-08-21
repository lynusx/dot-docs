---
title: NavigationRail
slug: NavigationRail-class
---

一个 Material Design 组件，用于显示在应用的左侧或右侧，以便在少量视图（通常为 3 到 5 个）之间切换导航。

要了解更多关于 [NavigationRail] 的信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=y9xchtVTtqQ)。

navigation rail 适用于视口较宽的布局，例如桌面端 Web 或平板横屏布局。对于较小的布局（如移动端竖屏），应改用 [BottomNavigationBar]。

navigation rail 通常作为 [Row] 的第一个或最后一个元素使用，该 [Row] 定义了应用 [Scaffold] 的 body。

应用内所有 [NavigationRail] 的外观都可以通过 [NavigationRailTheme] 指定。主题属性为 null 时的默认值，基于 [Theme] 的 [ThemeData.textTheme]、[ThemeData.iconTheme] 和 [ThemeData.colorScheme]。

自适应布局可以构建不同的 [Scaffold] 实例，从而在更偏水平的布局中使用 navigation rail，在更偏垂直的布局中使用底部导航栏。示例请参阅 [adaptive_scaffold.dart 示例](https://github.com/flutter/demos/blob/main/web_dashboard/lib/src/widgets/third_party/adaptive_scaffold.dart)。

<callout-box>

此示例展示了如何在 Scaffold 中创建一个包含 3 个 [NavigationRailDestination] 的 [NavigationRail] 组件，如下文所述：https://m3.material.io/components/navigation-rail/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_rail/navigation_rail.0.dart#body}

</callout-box>

另请参阅：

- [Scaffold]，可以在其 [Scaffold.body] 插槽的 [Row] 内显示 navigation rail。
- [NavigationRailDestination]，用作在 navigation rail 中创建可点击目的地的模型。
- [BottomNavigationBar]，一个类似的导航组件，采用水平布局。
- <https://material.io/components/navigation-rail/>
- <https://m3.material.io/components/navigation-rail>

## 构造函数

### new

```dart
const NavigationRail({
  super.key,
  Color? backgroundColor,
  bool extended = false,
  Widget? leading,
  Widget? trailing,
  required List<NavigationRailDestination> destinations,
  required int? selectedIndex,
  ValueChanged<int>? onDestinationSelected,
  double? elevation,
  double? groupAlignment,
  NavigationRailLabelType? labelType,
  TextStyle? unselectedLabelTextStyle,
  TextStyle? selectedLabelTextStyle,
  IconThemeData? unselectedIconTheme,
  IconThemeData? selectedIconTheme,
  double? minWidth,
  double? minExtendedWidth,
  bool? useIndicator,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  bool leadingAtTop = true,
  bool trailingAtBottom = false,
  bool scrollable = false,
  MainAxisAlignment? mainAxisAlignment,
})
```

创建一个 Material Design navigation rail。

[destinations] 的值必须是包含零个或多个 [NavigationRailDestination] 值的列表。

如果指定了 [elevation]（阴影高度），其值必须为非负数。

如果指定了 [minWidth]，其值必须为非负数；如果指定了 [minExtendedWidth]，其值必须为非负数且大于 [minWidth]。

只有当 [labelType] 为 null 或 [NavigationRailLabelType.none] 时，才能将 [extended] 参数设置为 true。

如果 [backgroundColor]、[elevation]、[groupAlignment]、[labelType]、[unselectedLabelTextStyle]、[selectedLabelTextStyle]、[unselectedIconTheme] 或 [selectedIconTheme] 为 null，则会使用它们在 [NavigationRailThemeData] 中的值。如果对应的 [NavigationRailThemeData] 属性也为 null，则使用 navigation rail 的默认值。更多信息请参阅各个属性。

通常在定义 [Scaffold.body] 属性的 [Row] 中使用。

## 静态方法

### extendedAnimation

```dart
Animation<double> extendedAnimation(BuildContext context)
```

返回控制 [NavigationRail.extended] 状态的动画。

可用它来同步 [leading] 或 [trailing] 组件中的动画，例如动画菜单或 [FloatingActionButton] 的动画。

<callout-box>

此示例展示了如何使用此动画创建一个 [FloatingActionButton]，使其在 [NavigationRail] 的普通状态和扩展状态之间自行产生动画过渡。

为 [NavigationRail.leading] 创建了一个 `MyNavigationRailFab` 实例。按下 FAB 按钮会切换 [NavigationRail] 的"扩展"状态。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_rail/navigation_rail.extended_animation.0.dart#body}

</callout-box>

## 实例属性

### backgroundColor

设置容纳 [NavigationRail] 所有内容的 Container 的颜色。

默认值为 [NavigationRailThemeData.backgroundColor]。如果 [NavigationRailThemeData.backgroundColor] 为 null，则默认值基于 [ThemeData.colorScheme] 的 [ColorScheme.surface]。

### destinations

定义 navigation rail 内排列的按钮项的外观。

该值必须是包含零个或多个 [NavigationRailDestination] 值的列表。

### elevation

该 rail 的阴影高度（elevation），即 z 轴坐标。

如果 [Directionality] 为 [TextDirection.ltr]，内侧为右侧；如果 [Directionality] 为 [TextDirection.rtl]，内侧为左侧。

默认值为 0。

### extended

表示 [NavigationRail] 应处于扩展状态。

在扩展状态下，rail 容器更宽，标签位于图标旁边。可以使用 [minExtendedWidth] 设置该状态下 rail 的最小宽度。

该 rail 会在扩展状态和普通状态之间隐式地产生动画过渡。

如果该 rail 将处于扩展状态，则 [labelType] 必须设置为 [NavigationRailLabelType.none]。

默认值为 false。

### groupAlignment

rail 内 [destinations] 分组的垂直对齐方式。

由于 [trailingAtBottom] 默认为 `false`，[NavigationRailDestination] 默认会与 [trailing] 组件分为一组。将 [leadingAtTop] 设为 `false`，也可以让 [leading] 组件加入这个对齐分组。如果这些组件不包含在分组内，则会分别放置在 rail 的顶部和底部，对齐时只考虑它们之间的空间。

该值必须介于 -1.0 到 1.0 之间。

如果 [groupAlignment] 为 -1.0，则条目对齐到顶部。如果为 0.0，则对齐到居中位置。如果为 1.0，则对齐到底部。

默认值为 -1.0。

另请参阅：

- [Alignment.y]

### indicatorColor

当 [useIndicator] 为 true 时，覆盖 [NavigationRail] 选中指示器颜色的默认值。

如果此值为 null，则使用 [NavigationRailThemeData.indicatorColor]。如果该值也为 null，则默认使用 [ColorScheme.secondaryContainer]。

### indicatorShape

当 [useIndicator] 为 true 时，覆盖 [NavigationRail] 选中指示器形状的默认值。

如果此值为 null，则使用 [NavigationRailThemeData.indicatorShape]。如果该值也为 null，则默认使用 [StadiumBorder]。

### labelType

定义默认（未扩展）状态下 [NavigationRail] 标签的布局和行为。

当 navigation rail 处于 [extended] 状态时，标签始终会显示。

默认值为 [NavigationRailThemeData.labelType]。如果 [NavigationRailThemeData.labelType] 为 null，则默认值为 [NavigationRailLabelType.none]。

另请参阅：

- [NavigationRailLabelType]，了解不同类型的具体含义。

### leading

位于 rail 中、放置在 destinations 上方的 leading 组件。

它放置在 rail 的顶部、[destinations] 上方，其位置不受 [groupAlignment] 影响。

通常是 [FloatingActionButton]，但也可以是非按钮元素，例如 logo。

默认值为 null。

### leadingAtTop

将 [leading] 组件固定在顶部。

如果为 `true`，则 [leading] 组件固定在 [NavigationRail] 的顶部；否则它会紧接在 [destinations] 主分组之前。

关于这些参数如何相互作用，另请参阅 [scrollable]。

### mainAxisAlignment

[destinations] 沿垂直轴的放置方式。

当 [NavigationRail] 中存在多余的垂直空间时，此属性控制各条目的对齐方式和间距。例如，将其设置为 [MainAxisAlignment.spaceEvenly] 会使 destinations 沿可用垂直空间平均分布。

此属性不为 null 时，[groupAlignment] 会被忽略。

如果为 null，布局表现得如同指定了 [MainAxisAlignment.start]。

另请参阅：

- [Column.mainAxisAlignment]，描述了不同取值及其对布局的影响。

### minExtendedWidth

将 [extended] 设为 true 时，动画完成后的最终宽度。

仅当 [extended] 设为 true 时才会使用此属性。

默认值为 256。

### minWidth

无论 destination 图标或标签尺寸如何，该 rail 可能达到的最小宽度。

默认值为 72。

此值同时也定义了 destinations 的最小宽度和最小高度。

要创建紧凑型 rail，可将此值设为 56，并使用 [NavigationRailLabelType.none]。

### onDestinationSelected

当选中某个 [destinations] 时调用。

创建该 navigation rail 的有状态组件需要跟踪所选中 [NavigationRailDestination] 的索引，并调用 `setState`，以新的 [selectedIndex] 重建该 navigation rail。

### scrollable

当垂直空间不足以显示所有 [destinations]、[leading] 和 [trailing] 时，主条目分组是否应支持滚动。

如果 [leadingAtTop] 或 [trailingAtBottom] 为 false，则相应的 [leading] 或 [trailing] 组件会作为主分组的一部分，与 [destinations] 一起显示；否则它们会分别静态固定在顶部或底部。

### selectedIconTheme

选中 destination 中图标的可视属性。

当 [NavigationRailDestination] 未被选中时，会使用 [unselectedIconTheme]。

默认值为 [Theme] 的 [ThemeData.iconTheme]，其颜色为 [Theme] 的 [ColorScheme.primary]。该图标主题的属性（若此值为 null 则使用 [NavigationRailThemeData.selectedIconTheme] 的属性）会与默认值合并。

### selectedIndex

当前选中的 [NavigationRailDestination] 在 [destinations] 中的索引；如果没有选中任何 destination，则为 null。

### selectedLabelTextStyle

destination 标签被选中时的 [TextStyle]。

当 [NavigationRailDestination] 未被选中时，会使用 [unselectedLabelTextStyle]。

默认值基于 [ThemeData.textTheme] 的 [TextTheme.bodyLarge]。默认颜色基于 [Theme] 的 [ColorScheme.primary]。

该文本样式的属性（若此值为 null 则使用 [NavigationRailThemeData.selectedLabelTextStyle] 的属性）会与默认值合并。

### trailing

位于 rail 中、放置在 destinations 下方的 trailing 组件。

trailing 组件放置在最后一个 [NavigationRailDestination] 下方，其位置受 [groupAlignment] 影响。

通常是一份附加选项或 destination 列表，一般只在 [extended] 为 true 时才会渲染。

默认值为 null。

### trailingAtBottom

将 [trailing] 组件固定在底部。

如果为 `true`，则 [trailing] 组件固定在 [NavigationRail] 的底部；否则它会紧跟在 [destinations] 主分组之后。

关于这些参数如何相互作用，另请参阅 [scrollable]。

### unselectedIconTheme

未选中 destination 中图标的可视属性。

如果未提供此字段，或提供的字段中含有空属性，则会使用 [IconThemeData.fallback] 的副本，并搭配 [NavigationRail] 专属的自定义颜色。

默认值为 [Theme] 的 [ThemeData.iconTheme]，其颜色为 [Theme] 的 [ColorScheme.onSurface]，不透明度为 0.64。该图标主题的属性（若此值为 null 则使用 [NavigationRailThemeData.unselectedIconTheme] 的属性）会与默认值合并。

### unselectedLabelTextStyle

destination 标签未被选中时的 [TextStyle]。

当选中某个 [destinations] 时，会改用 [selectedLabelTextStyle]。

默认值基于 [Theme] 的 [TextTheme.bodyLarge]。默认颜色基于 [Theme] 的 [ColorScheme.onSurface]。

该文本样式的属性（若此值为 null 则使用 [NavigationRailThemeData.unselectedLabelTextStyle] 的属性）会与默认值合并。

### useIndicator

如果为 `true`，会在选中 destination 的图标后方添加一个圆角 [NavigationIndicator]。

当 [labelType] 为 [NavigationRailLabelType.none] 时，指示器形状为圆形；当 [labelType] 为 [NavigationRailLabelType.all] 或 [NavigationRailLabelType.selected] 时，指示器形状为 [StadiumBorder]。

如果为 `null`，默认使用 [NavigationRailThemeData.useIndicator]。如果该值也为 `null`，则默认使用 [ThemeData.useMaterial3]。
