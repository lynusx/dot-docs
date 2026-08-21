---
title: SubmenuButton
slug: SubmenuButton-class
---

一个显示级联菜单的菜单按钮。

它可以作为 [MenuBar] 的一部分使用，也可以作为独立的组件使用。

此组件表示一个带有子菜单的菜单项。与叶子节点 [MenuItemButton] 类似，它会显示一个标签以及可选的前导或尾随图标，但还会额外显示一个箭头图标，表明它拥有子菜单。

默认情况下，子菜单会出现在控制按钮的旁边。可以分别通过设置 [style] 上的 [MenuStyle.alignment] 和 [alignmentOffset] 参数来控制子菜单的对齐方式和偏移量。

激活（通过点击、键盘导航或鼠标悬停）时，会打开一个包含 [menuChildren] 的子菜单。

如果 [menuChildren] 为空，则此菜单项会显示为禁用状态。

另请参阅：

- [MenuItemButton]，表示不承载子菜单的叶子菜单项的组件。
- [MenuBar]，以 Material Design 风格在一行中渲染菜单项的组件。
- [MenuAnchor]，一个组件，用于创建带有子菜单的区域，并在需要时显示该子菜单。
- [PlatformMenuBar]，使用平台原生 API（而非 Flutter）根据 [PlatformMenuItem] 渲染类似菜单栏项的组件。

## 构造函数

### new

```dart
const SubmenuButton({
  super.key,
  ValueChanged<bool>? onHover,
  ValueChanged<bool>? onFocusChange,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  MenuController? controller,
  ButtonStyle? style,
  MenuStyle? menuStyle,
  Offset? alignmentOffset,
  Clip clipBehavior = Clip.hardEdge,
  FocusNode? focusNode,
  MaterialStatesController? statesController,
  Widget? leadingIcon,
  Widget? trailingIcon,
  WidgetStateProperty<Widget?>? submenuIcon,
  bool useRootOverlay = false,
  Duration hoverOpenDelay = Duration.zero,
  bool animated = false,
  ValueChanged<AnimationStatus>? onAnimationStatusChanged,
  required List<Widget> menuChildren,
  required Widget? child,
})
```

创建一个 const 的 [SubmenuButton]。

[child] 和 [menuChildren] 属性是必需的。

## 静态方法

### styleFrom

```dart
ButtonStyle styleFrom({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? disabledForegroundColor,
  Color? disabledBackgroundColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? iconColor,
  double? iconSize,
  Color? disabledIconColor,
  TextStyle? textStyle,
  Color? overlayColor,
  double? elevation,
  EdgeInsetsGeometry? padding,
  Size? minimumSize,
  Size? fixedSize,
  Size? maximumSize,
  MouseCursor? enabledMouseCursor,
  MouseCursor? disabledMouseCursor,
  BorderSide? side,
  OutlinedBorder? shape,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
})
```

一个静态便捷方法，通过简单的值构造 [SubmenuButton] 的 [ButtonStyle]。

[foregroundColor] 颜色用于创建一个 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor] 值。指定 [foregroundColor] 的值可以设置按钮图标的颜色。用 [backgroundColor] 设置按钮的背景填充色。用 [disabledForegroundColor] 和 [disabledBackgroundColor] 分别设置按钮禁用时的图标颜色和填充色。

类似地，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

其余参数要么直接使用，要么用于创建一个所有状态下取值相同的 [WidgetStateProperty]。

所有参数默认值均为 null，因此默认情况下此方法返回一个不覆盖任何内容的 [ButtonStyle]。

例如，要覆盖 [SubmenuButton] 的默认前景色及其叠加颜色（overlay color），并对按下、聚焦和悬停状态应用标准的不透明度调整，可以这样写：

```dart
SubmenuButton(
  leadingIcon: const Icon(Icons.pets),
  style: SubmenuButton.styleFrom(foregroundColor: Colors.green),
  menuChildren: const <Widget>[ /* ... */ ],
  child: const Text('Button Label'),
),
```

## 实例属性

### alignmentOffset

菜单相对于对齐原点的偏移量，该原点由 [style] 属性上的 [MenuStyle.alignment] 决定。

用此属性来精细调整菜单的位置。

默认值会将菜单的内边距纳入考量，因此第一个菜单项的顶部起始角会与 [MenuAnchor] 区域的顶部对齐。

### animated

菜单打开和关闭时是否使用动画。

默认值为 false。

### child

显示在此按钮中间部分的组件。

通常是使用 [Text] 组件表示的按钮标签。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### controller

此子菜单的一个可选 [MenuController]。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### hoverOpenDelay

悬停在按钮上后、打开菜单前等待的时长。

由于 [MenuBar] 的子项只有在同级的 [SubmenuButton] 已经打开的情况下才能通过悬停打开，因此给 [MenuBar] 的直接子项设置 [hoverOpenDelay] 会抛出断言错误。这是为了避免出现以下情况：某个 [SubmenuButton] 的 [hoverOpenDelay] 比其同级菜单关闭动画的时长还要长，从而导致该菜单永远无法打开。

默认值为 [Duration.zero]。

### leadingIcon

一个可选图标，显示在 [child] 之前。

### menuChildren

菜单打开时出现在其中的组件列表。

这些可以是任意组件，但通常是 [MenuItemButton] 或 [SubmenuButton] 组件。

如果 [menuChildren] 为空，则此菜单项对应的按钮会被禁用。

### menuStyle

由 [menuChildren] 指定的菜单的 [MenuStyle]。

默认值为当前环境中 [MenuTheme] 的 [MenuThemeData.style]。

### onAnimationStatusChanged

一个可选回调，在菜单打开和关闭动画期间 [AnimationStatus] 发生变化时调用。

如果 [animated] 为 false，则此回调只会在菜单打开时以 [AnimationStatus.completed] 调用，在菜单关闭时以 [AnimationStatus.dismissed] 调用。

由于 [MenuController.isOpen] 属性在菜单打开中、已打开和关闭中这几个阶段都为 true，因此无法用它判断菜单是正在打开还是正在关闭。因此，此回调提供了一种判断菜单正在打开还是正在关闭的方式。

默认值为 null。

### onClose

菜单关闭时调用的回调。

### onFocusChange

焦点变化时调用的处理函数。

当此组件的 [focusNode] 获得焦点时以 true 调用，失去焦点时以 false 调用。

### onHover

当指针进入或离开按钮的响应区域时调用。

如果指针已进入按钮的这一部分，传给回调的值为 true；如果指针已离开，则为 false。

### onOpen

菜单打开时调用的回调。

### statesController

{@macro material_ui.inkwell.statesController}

### style

自定义此按钮的外观。

此样式中的非空属性会覆盖 [themeStyleOf] 和 [defaultStyleOf] 中对应的属性。解析为非空值的 [WidgetStateProperty] 同样会覆盖 [themeStyleOf] 和 [defaultStyleOf] 中对应的 [WidgetStateProperty]。

默认值为 null。

### submenuIcon

如果提供此参数，则该组件会替换默认的 [SubmenuButton] 箭头图标。

会在以下状态下解析：

- [WidgetState.disabled]。
- [WidgetState.hovered]。
- [WidgetState.focused]。

如果为 null，则使用 [MenuThemeData.submenuIcon] 的值。如果该值也为 null，则默认使用尺寸为 24 像素的右箭头图标。

### trailingIcon

一个可选图标，显示在 [child] 之后。

### useRootOverlay

{@macro flutter.widgets.RawMenuAnchor.useRootOverlay}

默认值为 false。

## 实例方法

### defaultStyleOf

```dart
ButtonStyle defaultStyleOf(BuildContext context)
```

定义按钮的默认外观。

{@macro material_ui.text_button.default_style_of}

{@macro material_ui.text_button.material3_defaults}

### themeStyleOf

```dart
ButtonStyle? themeStyleOf(BuildContext context)
```

返回最近的 [MenuButtonTheme] 祖先的 [MenuButtonThemeData.style]。
