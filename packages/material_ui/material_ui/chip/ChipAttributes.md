---
title: ChipAttributes
slug: ChipAttributes-class
---

一个接口，定义了 Material Design 纸片的基本属性。

纸片是紧凑的元素，用于表示属性、文本、实体或操作。

各属性文档中提到的默认值是实现类通常采用的默认值（但此类本身不提供也不强制这些默认值）。

另请参阅：

- [Chip]，一种可显示信息并可删除的纸片。
- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型纸片包含相关的描述文字或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- [ActionChip]，表示与主要内容相关的操作。
- <https://material.io/design/components/chips.html>

## 实例属性

### autofocus

无设置器
{@macro flutter.widgets.Focus.autofocus}

### avatar

无设置器
一个显示在纸片标签之前的组件。

通常是一个 [CircleAvatar] 组件。

### avatarBoxConstraints

无设置器
头像的可选尺寸约束。

如果未指定，默认最小尺寸为纸片高度或标签高度中的较大值，且四周内边距为 8.0 像素。

默认约束能确保头像的可访问性。指定此参数可以创建小于最小尺寸的头像，但不推荐这样做。

<callout-box>

此示例展示了如何使用 [avatarBoxConstraints] 调整头像的尺寸约束。

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/chip_attributes.avatar_box_constraints.0.dart#body}

</callout-box>

### backgroundColor

无设置器
用于未选中、已启用纸片背景的颜色。

默认值为浅灰色。

### chipAnimationStyle

无设置器
用于覆盖纸片默认动画的持续时间。

如果提供了带有持续时间或反向持续时间的 [ChipAnimationStyle.enableAnimation]，将用它覆盖纸片启用和禁用动画的持续时间。如果为空，默认持续时间为 75 毫秒。

如果提供了带有持续时间或反向持续时间的 [ChipAnimationStyle.selectAnimation]，将用它覆盖纸片选中和取消选中动画的持续时间。如果为空，默认持续时间为 195 毫秒。

如果提供了带有持续时间或反向持续时间的 [ChipAnimationStyle.avatarDrawerAnimation]，将用它覆盖纸片对勾标记的动画持续时间。如果为空，默认持续时间为 150 毫秒。

如果提供了带有持续时间或反向持续时间的 [ChipAnimationStyle.deleteDrawerAnimation]，将用它覆盖纸片删除图标的动画持续时间。如果为空，默认持续时间为 150 毫秒。

<callout-box>

此示例展示了如何使用 [ChipAnimationStyle] 覆盖纸片动画的持续时间。

{@macro material_ui.dartpad_guide}

{@example /example/lib/chip/chip_attributes.chip_animation_style.0.dart#body}

</callout-box>

### clipBehavior

无设置器
{@macro cupertino_ui.Material.clipBehavior}

默认为 [Clip.none]。

### color

无设置器
填充纸片的颜色，适用于所有 [WidgetState]。

默认为空。

在以下状态下会进行解析：

- [WidgetState.selected]。
- [WidgetState.disabled]。

### elevation

无设置器
相对于父组件应用在纸片上的高度。

用于控制纸片下方阴影的大小。

默认为 0。该值始终为非负数。

### focusNode

无设置器
{@macro flutter.widgets.Focus.focusNode}

### iconTheme

无设置器
纸片中所有图标使用的主题。

如果此值为空且 [ThemeData.useMaterial3] 为 true，则纸片启用时使用颜色为 [ColorScheme.primary]、大小为 18.0 的 [IconThemeData]；纸片禁用时使用颜色为 [ColorScheme.onSurface]、大小为 18.0 的 [IconThemeData]。否则默认为空。

### label

无设置器
纸片的主要内容。

通常是一个 [Text] 组件。

### labelPadding

无设置器
[label] 组件周围的内边距。

默认情况下，标签的开始和结束位置各留 4 个逻辑像素，上下留白为 0。

### labelStyle

无设置器
应用于纸片标签的样式。

如果此值为空且 [ThemeData.useMaterial3] 为 true，则使用 [TextTheme.labelLarge]。否则使用 [TextTheme.bodyLarge]。此设置仅对遵循 [DefaultTextStyle] 的组件（如 [Text]）生效。

如果 [TextStyle.color] 是 [WidgetStateProperty<Color>]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.disabled]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.pressed]。

### materialTapTargetSize

无设置器
配置点击目标的最小大小。

默认为 [ThemeData.materialTapTargetSize]。

另请参阅：

- [MaterialTapTargetSize]，了解此设置如何影响点击目标。

### mouseCursor

无设置器
鼠标指针进入或悬停在该组件上时的光标样式。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

如果此属性为空，将使用 [WidgetStateMouseCursor.adaptiveClickable]。

### padding

无设置器
纸片内容与外部 [shape] 之间的内边距。

如果此值为空且 [ThemeData.useMaterial3] 为 true，则四周使用 8.0 逻辑像素的内边距。否则默认四周使用 4.0 逻辑像素的内边距。

### shadowColor

无设置器
当高度大于 0 时，纸片阴影的颜色。

如果此值为空且 [ThemeData.useMaterial3] 为 true，则使用 [Colors.transparent] 颜色。否则默认为空。

### shape

无设置器
绘制在纸片周围的 [OutlinedBorder]。

默认为环境 [ChipThemeData] 中的形状。如果主题形状解析为空且 [ThemeData.useMaterial3] 为 true，则使用圆角半径为 8.0 的 [RoundedRectangleBorder]。否则使用 [StadiumBorder]。

此形状会与 [side] 结合，生成带有轮廓线的形状。如果 [side] 非空，或 [shape] 的 side 为 [BorderSide.none]，则忽略 [shape] 的 side。要完全省略轮廓线，请将 [BorderSide.none] 传给 [side]。

如果它是 [WidgetStateOutlinedBorder]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.disabled]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.pressed]。

### side

无设置器
纸片轮廓线的颜色和粗细。

默认为环境 [ChipThemeData] 中的边框样式。如果主题边框样式解析为空且 [ThemeData.useMaterial3] 为 true，则纸片启用时使用颜色为 [ColorScheme.outline] 的 [BorderSide]，禁用时使用颜色为 [ColorScheme.onSurface]、不透明度为 0.12 的 [BorderSide]。否则默认为空。

此值会与 [shape] 结合，生成带有轮廓线的形状。要完全省略轮廓线，请将 [BorderSide.none] 传给 [side]。

如果它是 [WidgetStateBorderSide]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.disabled]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.pressed]。

### surfaceTintColor

无设置器
当高度大于 0 时，纸片表面色调叠加层的颜色。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的表面和表面容器，提供了更高的灵活性。框架的意图是最终从中移除表面色调颜色。

如果此值为空，默认为 [Colors.transparent]。

### visualDensity

无设置器
定义纸片布局的紧凑程度。

纸片不受水平密度变化的影响。

{@macro material_ui.themedata.visualDensity}

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。
