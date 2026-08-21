---
title: DeletableChipAttributes
slug: DeletableChipAttributes-class
---

一个接口，用于可以被删除的 Material Design 纸片。

各属性文档中提到的默认值是实现类通常采用的默认值（但此类本身不提供也不强制这些默认值）。

另请参阅：

- [Chip]，一种可显示信息并可删除的纸片。
- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- <https://material.io/design/components/chips.html>

## 实例属性

### deleteButtonTooltipMessage

无设置器
纸片删除按钮的工具提示文字。

如果提供空字符串，删除按钮的工具提示将被禁用。

如果为空，将使用默认的 [MaterialLocalizations.deleteButtonTooltip]。

如果纸片被禁用，则不会显示删除按钮的工具提示。

### deleteIcon

无设置器
设置 [onDeleted] 后显示的图标。

如果提供了 [deleteIconColor]，将用它作为删除图标的颜色。如果 [deleteIconColor] 为空，则图标使用纸片 [IconTheme] 中指定的颜色。如果 [IconTheme] 为空，则图标使用 [ThemeData.iconTheme] 中指定的颜色。

如果在纸片 [IconTheme] 中指定了大小，则删除图标将使用该大小。否则默认为 18 像素。

默认为使用 [Icons.clear] 的 [Icon] 组件。如果 [ThemeData.useMaterial3] 为 false，则默认为使用 [Icons.cancel] 的 [Icon] 组件。

### deleteIconBoxConstraints

无设置器
删除图标的可选尺寸约束。

如果未指定，默认最小尺寸为纸片高度或标签高度中的较大值，且四周内边距为 8.0 像素。

默认约束能确保删除图标的可访问性。指定此参数可以创建小于最小尺寸的删除图标，但不推荐这样做。

<callout-box>

此示例展示了如何使用 [deleteIconBoxConstraints] 调整删除图标的尺寸约束。

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/deletable_chip_attributes.delete_icon_box_constraints.0.dart#body}

</callout-box>

### deleteIconColor

无设置器
用于通过包含该图标的 [IconTheme] 定义删除图标的颜色。

浅色主题下默认值为 `Color(0xde000000)`（略带透明的黑色），深色主题下默认值为 `Color(0xdeffffff)`（略带透明的白色）。

当 [DeletableChipAttributes.onDeleted] 非空时，会显示删除图标。

### onDeleted

无设置器
当用户点击 [deleteIcon] 以删除纸片时调用。

如果为空，纸片上将不会显示删除按钮。

纸片不会自动删除自身：这只是告知应用用户点击了删除按钮。要真正删除纸片，需要执行类似以下示例的操作：

<callout-box>

此示例展示了如何使用 [onDeleted] 在点击删除按钮时移除一个条目。

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/deletable_chip_attributes.on_deleted.0.dart#body}

</callout-box>
