---
title: MenuItemButton
slug: MenuItemButton-class
---

一个用于 [MenuBar]、用 [MenuAnchor] 创建的菜单中的按钮，也可单独使用，可通过点击或键盘导航激活。

此组件表示菜单层级结构中的一个叶子节点，通常是 [MenuBar] 的一部分，但也可以独立使用，或作为 [MenuAnchor] 创建的菜单的一部分使用。

{@macro material_ui.MenuBar.shortcuts_note}

另请参阅：

- [MenuBar]，一个以 Material Design 风格创建顶层菜单栏的类。
- [MenuAnchor]，一个组件，用于创建带有子菜单的区域，并在需要时显示该子菜单。
- [SubmenuButton]，与此组件类似的一种菜单项，用于管理子菜单。
- [PlatformMenuBar]，创建由宿主平台（而非 Flutter）渲染的菜单栏（例如在 macOS 上）。
- [ShortcutRegistry]，适用于整个应用的快捷键注册表。
- [VoidCallbackIntent]，用于定义会调用 [VoidCallback] 的意图（intent），并与 [Actions] 和 [Shortcuts] 系统配合使用。
- [CallbackShortcuts]，用于定义不涉及 [Actions] 即可调用回调的快捷键。

## 构造函数

### new

```dart
const MenuItemButton({
  super.key,
  VoidCallback? onPressed,
  ValueChanged<bool>? onHover,
  bool requestFocusOnHover = true,
  ValueChanged<bool>? onFocusChange,
  FocusNode? focusNode,
  bool autofocus = false,
  MenuSerializableShortcut? shortcut,
  String? semanticsLabel,
  ButtonStyle? style,
  MaterialStatesController? statesController,
  Clip clipBehavior = Clip.none,
  Widget? leadingIcon,
  Widget? trailingIcon,
  bool closeOnActivate = true,
  Axis overflowAxis = Axis.horizontal,
  Widget? child,
})
```

创建一个 const 的 [MenuItemButton]。

[child] 属性是必需的。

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

一个静态便捷方法，通过简单的值构造 [MenuItemButton] 的 [ButtonStyle]。

[foregroundColor] 颜色用于创建一个 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor] 值。指定 [foregroundColor] 的值可以设置按钮图标的颜色。用 [backgroundColor] 设置按钮的背景填充色。用 [disabledForegroundColor] 和 [disabledBackgroundColor] 分别设置按钮禁用时的图标颜色和填充色。

类似地，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

其余参数要么直接使用，要么用于创建一个所有状态下取值相同的 [WidgetStateProperty]。

所有参数默认值均为 null，因此默认情况下此方法返回一个不覆盖任何内容的 [ButtonStyle]。

例如，要覆盖 [MenuItemButton] 的默认前景色及其叠加颜色（overlay color），并对按下、聚焦和悬停状态应用标准的不透明度调整，可以这样写：

```dart
MenuItemButton(
  leadingIcon: const Icon(Icons.pets),
  style: MenuItemButton.styleFrom(foregroundColor: Colors.green),
  onPressed: () {
    // ...
  },
  child: const Text('Button Label'),
),
```

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

显示在此按钮中央的组件。

通常是使用 [Text] 组件表示的按钮标签。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### closeOnActivate

{@template material_ui.menu_anchor.closeOnActivate}
决定按下 [MenuItemButton] 时是否关闭菜单。

默认值为 true。
{@endtemplate}

### enabled

无 setter
按钮是启用还是禁用。

要启用按钮，需将其 [onPressed] 属性设置为非空值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### leadingIcon

一个可选图标，显示在 [child] 标签之前。

### onFocusChange

焦点变化时调用的处理函数。

当此组件的节点获得焦点时以 true 调用，失去焦点时以 false 调用。

### onHover

当指针进入或离开按钮的响应区域时调用。

如果指针已进入按钮区域，传给回调的值为 true；如果指针已离开，则为 false。

### onPressed

按钮被点击或以其他方式激活时调用。

如果此回调为 null，则按钮会被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### overflowAxis

菜单项展开的方向。

如果此菜单项按钮是 [MenuAnchor] 或 [MenuBar] 的后代，则此属性会被忽略。

如果 [overflowAxis] 为 [Axis.vertical]，菜单会纵向展开。如果 [overflowAxis] 为 [Axis.horizontal]，则菜单会横向展开。

默认值为 [Axis.horizontal]。

### requestFocusOnHover

决定悬停时是否可以请求焦点。

默认值为 true。

### semanticsLabel

一个可选的语义（Semantics）标签，应用于整个 [MenuItemButton]。

屏幕阅读器默认会读出 [MenuItemButton] 本身推导出的文本，但该文本不一定可读（对于逗号、分号等某些快捷键，屏幕阅读器会读出静音）。

设置此标签会覆盖整个 Widget（包括其子组件）的语义属性。如果除了标签之外还想自定义其他属性，可考虑用 [Semantics] 包裹此组件。

默认值为 null。

### shortcut

选中此 [MenuItemButton] 的可选快捷键。

{@macro material_ui.MenuBar.shortcuts_note}

### statesController

{@macro material_ui.inkwell.statesController}

### style

自定义此按钮的外观。

此样式中的非空属性会覆盖 [themeStyleOf] 和 [defaultStyleOf] 中对应的属性。解析为非空值的 [WidgetStateProperty] 同样会覆盖 [themeStyleOf] 和 [defaultStyleOf] 中对应的 [WidgetStateProperty]。

默认值为 null。

### trailingIcon

一个可选图标，显示在 [child] 标签之后。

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
