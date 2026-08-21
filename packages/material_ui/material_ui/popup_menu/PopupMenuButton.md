---
title: PopupMenuButton
slug: PopupMenuButton-class
---

按下时显示一个菜单，当因选中某个菜单项而使菜单被关闭时调用 [onSelected]。传给 [onSelected] 的值是所选菜单项的值。

可以提供 [child] 或 [icon] 中的一个，但不能同时提供两者。如果提供了 [icon]，则 [PopupMenuButton] 的行为类似于 [IconButton]。

如果两者都为 null，则会创建一个标准的溢出图标（具体取决于平台）。

## 迁移到 [MenuAnchor]

对于配置为 Material 3 的应用程序（参见 [ThemeData.useMaterial3]），推荐使用 Material 3 组件 [MenuAnchor]。[MenuAnchor] 组件的视觉效果略有不同，详情请参阅 Material 3 规范：<https://m3.material.io/components/menus/guidelines>。

[MenuAnchor] 组件的 API 也略有不同。[MenuAnchor] 的设计目标是提供一个更底层的接口，用于创建从某个锚点显示的菜单。

从 [PopupMenuButton] 迁移到 [MenuAnchor] 需要经过以下几个步骤：

1. 不再使用 [PopupMenuButton.itemBuilder] 构建 [PopupMenuEntry] 列表，而是使用接受 [Widget] 列表的 [MenuAnchor.menuChildren]。通常会使用一组 [MenuItemButton]，如下面的示例所示。

2. 不再使用 [PopupMenuButton.onSelected] 回调，而是通过 [MenuItemButton.onPressed] 属性为每个 [MenuItemButton] 分别设置回调。

3. 要将 [MenuAnchor] 锚定到某个组件上，需要使用 [MenuAnchor.builder] 返回所选的组件——通常是 [TextButton] 或 [IconButton]。

4. 可能需要为 [MenuItemButton] 设置样式，详情请参阅 [MenuItemButton] 文档。

以下示例展示了如何从 [PopupMenuButton] 迁移到 [MenuAnchor]。

<callout-box>

此示例展示了一个包含三个菜单项的菜单，可以在一个枚举的取值之间进行选择，并根据所选内容设置 `selectedMenu` 字段。

{@macro material_ui.dartpad_guide}

{@example /example/lib/popup_menu/popup_menu.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何将上述示例迁移为 [MenuAnchor]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.2.dart#body}

</callout-box>

<callout-box>

此示例展示了弹出菜单的创建方式，具体描述参见：https://m3.material.io/components/menus/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/popup_menu/popup_menu.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [AnimationStyle] 覆盖 [PopupMenuButton] 的动画曲线和持续时间。

{@macro material_ui.dartpad_guide}

{@example /example/lib/popup_menu/popup_menu.2.dart#body}

</callout-box>

另请参阅：

- [PopupMenuItem]，表示单个值的弹出菜单项。
- [PopupMenuDivider]，仅显示为一条水平线的弹出菜单项。
- [CheckedPopupMenuItem]，带有选中标记的弹出菜单项。
- [showMenu]，一个用于在指定位置动态显示弹出菜单的方法。

## 构造函数

### new

```dart
const PopupMenuButton({
  super.key,
  required PopupMenuItemBuilder<T> itemBuilder,
  T? initialValue,
  VoidCallback? onOpened,
  PopupMenuItemSelected<T>? onSelected,
  PopupMenuCanceled? onCanceled,
  String? tooltip,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  EdgeInsetsGeometry padding = const EdgeInsets.all(8.0),
  EdgeInsetsGeometry? menuPadding,
  Widget? child,
  BorderRadius? borderRadius,
  double? splashRadius,
  Widget? icon,
  double? iconSize,
  Offset offset = Offset.zero,
  bool enabled = true,
  ShapeBorder? shape,
  Color? color,
  Color? iconColor,
  bool? enableFeedback,
  BoxConstraints? constraints,
  PopupMenuPosition? position,
  Clip clipBehavior = Clip.none,
  bool useRootNavigator = false,
  AnimationStyle? popUpAnimationStyle,
  RouteSettings? routeSettings,
  ButtonStyle? style,
  bool? requestFocus,
})
```

创建一个显示弹出菜单的按钮。

## 实例属性

### borderRadius

包裹 [child] 的 [InkWell] 的圆角半径。

默认值为 null，表示不应用圆角。

### child

如果提供，[child] 是此按钮所使用的组件，按钮将利用 [InkWell] 实现点击效果。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

[clipBehavior] 参数用于确定菜单的裁剪形状。

默认值为 [Clip.none]。

### color

如果提供，用作菜单的背景颜色。

如果此属性为 null，则使用 [PopupMenuThemeData.color]。如果 [PopupMenuThemeData.color] 也为 null，则在 Material 2 中使用 [ThemeData.cardColor]，在 Material 3 中默认使用 [ColorScheme.surfaceContainer]。

### constraints

菜单的可选尺寸约束。

如果未指定，默认值为：

```dart
const BoxConstraints(
  minWidth: 2.0 * 56.0,
  maxWidth: 5.0 * 56.0,
)
```

此默认约束确保菜单宽度符合 Material Design 规范建议的最大宽度。指定此参数可以创建比默认最大宽度更宽的菜单。

### elevation

菜单打开时所处的 z 轴坐标，用于控制菜单下方阴影的大小，即阴影高度（elevation）。

默认值为 8，是弹出菜单的适当阴影高度。

### enableFeedback

检测到的手势是否应提供声音和（或）触感反馈。

例如在 Android 上，启用反馈后点击会产生咔哒声，长按会产生短促振动。

另请参阅：

- [Feedback]，用于为特定操作提供平台专属的反馈。

### enabled

此弹出菜单按钮是否可交互。

默认值为 true。

如果为 true，按下按钮会响应并显示菜单。

如果为 false，按钮会使用当前 [Theme] 的禁用颜色进行样式设置，不会响应按下操作，也不会显示弹出菜单，[onSelected]、[onCanceled] 和 [itemBuilder] 也不会被调用。

这在应用需要显示该按钮、但当前菜单中没有任何内容可显示的情况下很有用。

### icon

如果提供，[icon] 会用于此按钮，按钮的行为会类似于 [IconButton]。

### iconColor

如果提供，此颜色会用于按钮图标。

如果此属性为 null，则使用 [PopupMenuThemeData.iconColor]。如果 [PopupMenuThemeData.iconColor] 也为 null，则默认使用 [IconThemeData.color]。

### iconSize

如果提供，指定 [Icon] 的大小。

如果此属性为 null，则使用 [IconThemeData.size]。如果 [IconThemeData.size] 也为 null，则默认大小为 24.0 像素。

### initialValue

菜单打开时应高亮显示的菜单项的值（如果有）。

### itemBuilder

按下按钮时调用，用于创建菜单中要显示的菜单项。

### menuPadding

如果提供，menuPadding 用于弹出菜单外部的空白间距。

如果此属性为 null，则使用 [PopupMenuThemeData.menuPadding]。如果 [PopupMenuThemeData.menuPadding] 也为 null，则使用 8 像素的垂直内边距。

### offset

此偏移量是相对于 [position] 所设置的初始位置施加的。

如果未设置，偏移量默认使用 [Offset.zero]。

### onCanceled

用户在未选择任何菜单项的情况下关闭弹出菜单时调用。

如果用户选择了某个值，则改为调用 [onSelected]。

### onOpened

弹出菜单显示时调用。

### onSelected

用户从此按钮创建的弹出菜单中选择某个值时调用。

如果弹出菜单在未选择任何值的情况下被关闭，则改为调用 [onCanceled]。

### padding

默认与 IconButton 的 8 dp 内边距一致。在某些情况下，特别是此按钮作为列表项尾部元素出现时，能够将内边距设为 0 会很有用。

### popUpAnimationStyle

用于覆盖弹出菜单打开和关闭过渡的默认动画曲线和持续时间。

如果提供了 [AnimationStyle.curve]，会用它覆盖默认的弹出动画曲线；否则默认使用 [Curves.linear]。

如果提供了 [AnimationStyle.reverseCurve]，会用它覆盖默认的弹出动画反向曲线；否则默认使用 `Interval(0.0, 2.0 / 3.0)`。

如果提供了 [AnimationStyle.duration]，会用它覆盖默认的弹出动画持续时间；否则默认为 300 毫秒。

要禁用主题动画，请使用 [AnimationStyle.noAnimation]。

如果此属性为 null，则使用默认动画。

### position

弹出菜单是位于弹出菜单按钮的上方还是下方。

[offset] 用于相对此参数设置的位置来改变弹出菜单的位置。

如果此属性为 `null`，则使用 [PopupMenuThemeData.position]。如果 [PopupMenuThemeData.position] 也为 `null`，则位置默认使用 [PopupMenuPosition.over]，使弹出菜单直接显示在用于创建它的按钮上方。

### requestFocus

菜单出现时是否请求焦点。

如果为 null，则改用 [Navigator.requestFocus]。

### routeSettings

菜单的可选路由设置。

详情请参阅 [RouteSettings]。

### shadowColor

用于绘制菜单下方阴影的颜色。

如果为 null，则使用所处环境中的 [PopupMenuThemeData.shadowColor]。如果该值也为 null，则使用整体主题的 [ThemeData.shadowColor]（默认黑色）。

### shape

如果提供，用作菜单的形状。

如果此属性为 null，则使用 [PopupMenuThemeData.shape]。如果 [PopupMenuThemeData.shape] 也为 null，则使用 [MaterialType.card] 的默认形状。此默认形状是一个圆角矩形，圆角为 BorderRadius.circular(2.0)。

### splashRadius

水波纹的半径。

如果为 null，则使用 [InkWell] 或 [IconButton] 的默认水波纹半径。

### style

自定义此图标按钮的外观。

[style] 仅用于 Material 3 的 [IconButton]。如果 [ThemeData.useMaterial3] 设为 true，则优先使用 [style] 自定义图标按钮外观，[style] 中定义的任何参数都会覆盖 [IconButton] 中的同名参数。

默认值为 null。

### surfaceTintColor

用作 [color] 之上叠加层的颜色，用于表示阴影高度。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的表面和表面容器，提供了更强的灵活性。框架的目标是最终从中移除表面色调（surface tint color）。

如果为 null，则使用 [PopupMenuThemeData.surfaceTintColor]。如果该值也为 null，则默认值为 [Colors.transparent]。

有关此叠加层如何应用的更多详情，请参阅 [Material.surfaceTintColor]。

### tooltip

描述按下按钮后将发生的操作的文本。

此文本会在用户长按按钮时显示，并用于无障碍访问。

### useRootNavigator

用于确定是将菜单推入距离给定 `context` 最远还是最近的 [Navigator]。

默认值为 false。
