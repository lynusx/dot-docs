---
title: MenuBar
slug: MenuBar-class
---

一个管理级联子菜单的菜单栏。

这是一个 Material Design 菜单栏，通常位于应用主体上方（但也可以放在任何位置），用于定义一套菜单系统，以响应用户对菜单项的选择来调用回调。

菜单可以通过点击或轻触打开。菜单打开后，可以使用方向键和 Tab 键或鼠标悬停来导航。选中菜单项可以通过按回车键，或点击、轻触该菜单项来完成。点击或轻触用户界面中不属于同一控制器所控制菜单系统的任何部分，都会导致该控制器所控制的所有菜单关闭，按 Esc 键同样会关闭菜单。

点击带有子菜单的菜单项时，会切换该子菜单的显示状态。鼠标悬停在菜单项上时，子菜单会打开；悬停到其他菜单项上时会关闭之前的菜单并打开新悬停的菜单。发生这些打开/关闭转换时，菜单栏中对应的 [SubmenuButton] 子组件会调用其 [SubmenuButton.onOpen] 和 [SubmenuButton.onClose]。

{@template material_ui.MenuBar.shortcuts_note}
使用 [MenuItemButton] 的菜单项可以将 [SingleActivator] 或 [CharacterActivator] 指定为其 [MenuItemButton.shortcut]，这会显示相应的快捷键提示。虽然快捷键标签会显示在菜单中，但快捷键并不会被自动处理，必须在其适用的上下文中可用，并通过其他机制加以处理。

如果希望快捷键普遍启用，但难以在菜单栏周围的上下文中直接定义，可以考虑将它们注册到 [ShortcutRegistry] 中（[WidgetsApp] 中已经内置了一个，因此 [MaterialApp] 和 [CupertinoApp] 中也有），如下面的示例所示。为确保选中菜单项与触发快捷键的效果一致，建议二者调用同一个回调。

<callout-box>

此示例展示了一个 [MenuBar]，其中包含一个顶层菜单，该菜单又包含三个菜单项："About"、一个用于显示消息的复选框菜单项，以及"Quit"。这些菜单项用枚举值标识，快捷键通过 [ShortcutRegistry] 全局注册。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_bar.0.dart#body}

</callout-box>
{@endtemplate}

{@macro material_ui.MenuAcceleratorLabel.accelerator_sample}

另请参阅：

- [MenuAnchor]，用于创建带有子菜单的区域，并在需要时显示该子菜单的组件。
- [SubmenuButton]，管理子菜单的菜单项。
- [MenuItemButton]，一个叶子菜单项，显示标签、可选的快捷键标签，以及可选的前导和尾随图标。
- [PlatformMenuBar]，创建由宿主平台（而非 Flutter）渲染的菜单栏（例如在 macOS 上）。
- [ShortcutRegistry]，适用于整个应用的快捷键注册表。
- [VoidCallbackIntent]，用于定义调用 [VoidCallback] 的意图，并与 [Actions] 和 [Shortcuts] 系统配合使用。
- [CallbackShortcuts]，用于定义调用回调而不涉及 [Actions] 的快捷键。

## 构造函数

### new

```dart
const MenuBar({
  super.key,
  MenuStyle? style,
  Clip clipBehavior = Clip.none,
  MenuController? controller,
  required List<Widget> children,
})
```

创建一个 const 的 [MenuBar]。

[children] 参数是必需的。

## 实例属性

### children

作为 [MenuBar] 顶层子组件的菜单项列表。

Flutter 中的 Widget 是不可变的，因此直接用 [List] 的 API（例如 `someMenuBarWidget.menus.add(...)`）修改 [children] 会导致行为异常。每当需要修改菜单列表时，都必须提供一个新的列表对象。

{@macro material_ui.MenuBar.shortcuts_note}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### controller

此菜单栏使用的 [MenuController]。

### style

定义菜单栏视觉属性的 [MenuStyle]。

菜单的颜色和尺寸可通过 [MenuStyle] 控制。

默认值为环境中的 [MenuThemeData.style]。
