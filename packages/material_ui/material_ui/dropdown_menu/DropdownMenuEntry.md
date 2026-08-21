---
title: DropdownMenuEntry
slug: DropdownMenuEntry-class
---

定义一个 [DropdownMenu] 菜单按钮，表示菜单中的一个条目视图。

另请参阅：

- [DropdownMenu]

## 构造函数

### new

```dart
const DropdownMenuEntry({
  required T value,
  required String label,
  Widget? labelWidget,
  Widget? leadingIcon,
  Widget? trailingIcon,
  bool enabled = true,
  ButtonStyle? style,
})
```

创建一个条目，用于 [DropdownMenu.dropdownMenuEntries]。

## 实例属性

### enabled

菜单项是启用还是禁用。

默认值为 true。如果为 true，则点击此条目时，[DropdownMenuEntry.label] 会被填入 [DropdownMenu] 的文本框中；否则，此条目处于禁用状态。

### label

显示在菜单项中央的标签。

### labelWidget

覆盖默认的标签组件（即 `Text(label)`）。

此组件仅在下拉菜单展开时显示。选中某一项后，菜单会关闭，文本框会显示 [label] 的纯文本。

下拉菜单的关闭状态是一个文本框（在移动端为只读文本框），只能显示文本。虽然在菜单展开时可以在 [labelWidget] 中显示图标或图片等自定义组件，但选中后文本框只会显示 [label] 字符串。

如需控制选中某一项后文本框中显示的文本，请将 [label] 属性设置为一个描述性字符串。

<callout-box>

此示例演示了如何用一个覆盖了默认标签的 [Text] 组件，通过指定 [Text.maxLines] 和 [Text.overflow] 来强制菜单条目单行显示。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown_menu/dropdown_menu_entry_label_widget.0.dart#body}

</callout-box>

### leadingIcon

显示在标签之前的可选图标。

### style

自定义此菜单项的外观。

默认为 null。

### trailingIcon

显示在标签之后的可选图标。

### value

用于标识该条目的值。

此值在一个 [DropdownMenu] 的所有条目中必须唯一。
