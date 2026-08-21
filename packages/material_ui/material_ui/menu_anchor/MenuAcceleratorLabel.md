---
title: MenuAcceleratorLabel
slug: MenuAcceleratorLabel-class
---

一个组件，用于绘制菜单项（通常是 [MenuItemButton] 或 [SubmenuButton]）的标签文字，并渲染其子组件，同时附带当前活跃键盘加速键的信息。

在 macOS 和 iOS 以外的平台上，此组件会监听 Alt 键按下事件；按下时，它会带着加速键在标签字符串中的位置再次调用构建器以更新标签。按住 Alt 键期间，它会向 [ShortcutRegistry] 注册一个快捷键，映射到一个 [VoidCallbackIntent]，其中包含由最近的 [MenuAcceleratorCallbackBinding] 定义的回调。

由于加速键是注册在 [ShortcutRegistry] 中的，[primaryFocus] 与 [ShortcutRegistry] 之间组件树中任何使用相同按键定义了基于 Alt 键快捷键的其他快捷键，都会优先于这些加速键生效。

由于 macOS 和 iOS 不使用加速键，该标签在这些平台上会忽略 Alt 键，[builder] 收到的加速键索引始终为 -1。加速键标签仍会去除其加速键标记。

内置菜单项 [MenuItemButton] 和 [SubmenuButton] 已经提供了合适的 [MenuAcceleratorCallbackBinding]，因此除非你正在创建自己的、接受 [MenuAcceleratorLabel] 的自定义菜单项类型，否则无需自行提供。

{@template material_ui.MenuAcceleratorLabel.accelerator_sample}
<callout-box>

此示例展示了一个使用 [MenuAcceleratorLabel] 处理键盘加速键的 [MenuBar]。要使用加速键，请按住 Alt 键查看菜单栏中哪些字母带有下划线，然后按下相应的字母。由于 macOS 和 iOS 原生不支持加速键，因此在这些平台上此演示只会显示普通的 Material 菜单栏。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_accelerator_label.0.dart#body}

</callout-box>
{@endtemplate}

## 构造函数

### new

```dart
const MenuAcceleratorLabel(
  String label, {
  super.key,
  MenuAcceleratorChildBuilder builder = defaultLabelBuilder,
})
```

创建一个 const 的 [MenuAcceleratorLabel]。

[label] 参数是必需的。

## 静态方法

### defaultLabelBuilder

```dart
Widget defaultLabelBuilder(
  BuildContext context,
  String label,
  int index,
)
```

作为 [builder] 的默认值：当 [index] 为非负数时，将标签渲染为带有相应 [TextSpan] 的 [RichText] 组件，在选中的加速键下方加下划线；当 [index] 为负数时，则渲染为 [Text] 组件。

{@macro material_ui.menu_anchor.menu_accelerator_child_builder.args}

### stripAcceleratorMarkers

```dart
String stripAcceleratorMarkers(
  String label, {
  void Function(int index)? setIndex,
})
```

从给定的 [label] 中去除所有加速键标记，并将转义的和号还原。

如果提供了 [setIndex]，此函数会在返回前调用它，并传入加速键字符在返回字符串中的索引。

{@macro material_ui.menu_anchor.menu_accelerator_label.label}

## 实例属性

### builder

可选的 [MenuAcceleratorChildBuilder]，用于构建显示标签本身的组件。

[defaultLabelBuilder] 函数作为 [builder] 的默认值：当加速键已激活时，将标签渲染为带有相应 [TextSpan] 的 [RichText] 组件，在选中的加速键下方加下划线。

{@macro material_ui.menu_anchor.menu_accelerator_child_builder.args}

编写构建器函数时，无需考虑当前平台。在不支持加速键的平台（例如 macOS 和 iOS）上，传入的加速键索引始终为 -1，且加速键标记已被去除。

### displayLabel

无设置器
返回去除了所有加速键标记的 [label]。

此获取器只是用 [label] 调用 [stripAcceleratorMarkers]。

### hasAccelerator

无设置器
[label] 是否包含加速键定义。

{@macro material_ui.menu_anchor.menu_accelerator_label.label}

### label

应显示的标签字符串。

该标签字符串既提供标签文字，也提供菜单系统中可用作加速键的候选字符。

{@template material_ui.menu_anchor.menu_accelerator_label.label}
要指明标签中哪些字母可用作加速键，在字符串中相应字符前加一个"&"字符。如果有多个字符前都带有"&"，则以字符串中较靠前的字符为准。要表示字面意义上的"&"，在字符串中插入"&&"。在调用 [MenuAcceleratorLabel.builder] 之前，其余所有单独的"&"都会从字符串中移除。位于字符串末尾或空白字符前的单独"&"会被去除并忽略。
{@endtemplate}

另请参阅：

- [displayLabel]，返回去除了所有"&"、并将双"&"转换为单个"&"后的 [label]。
- [stripAcceleratorMarkers]，返回去除了所有"&"、并将双"&"转换为单个"&"后的字符串，还可选地在找到加速键字符的索引时调用回调。
