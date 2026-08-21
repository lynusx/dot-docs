---
title: ChipThemeData
slug: ChipThemeData-class
---

保存 Material Design chip 主题的颜色、形状和文本样式。

使用此类配置 [ChipTheme] 组件，或为 [Theme] 组件设置 [ThemeData.chipTheme]。

要获取当前环境中的 chip 主题，请使用 [ChipTheme.of]。

chip 的组成部分包括：

- "avatar"（头像），出现在 chip 开头的组件。通常是一个 [CircleAvatar] 组件。
- "label"（标签），显示在 chip 中央的组件。通常是一个 [Text] 组件。
- "delete icon"（删除图标），出现在 chip 末尾的组件。
- 当 chip 不接受用户输入时即为禁用状态。只有部分 chip 具有禁用状态：[ActionChip]、[ChoiceChip]、[FilterChip] 和 [InputChip]。

创建 ChipThemeData 最简单的方式是对从 [ChipTheme.of] 获取的对象使用 [copyWith]，或使用 [ChipThemeData.fromDefaults] 创建一个全新的对象。

<callout-box>

```dart
class CarColor extends StatefulWidget {
  const CarColor({super.key});

  @override
  State createState() => _CarColorState();
}

class _CarColorState extends State<CarColor> {
  Color _color = Colors.red;

  @override
  Widget build(BuildContext context) {
    return ChipTheme(
      data: ChipTheme.of(context).copyWith(backgroundColor: Colors.lightBlue),
      child: ChoiceChip(
        label: const Text('Light Blue'),
        onSelected: (bool value) {
          setState(() {
            _color = value ? Colors.lightBlue : Colors.red;
          });
        },
        selected: _color == Colors.lightBlue,
      ),
    );
  }
}
```

</callout-box>

另请参阅：

- [Chip]，一种用于显示信息且可删除的 chip。
- [InputChip]，一种以紧凑形式表示复杂信息片段的 chip，例如实体（人物、地点或事物）或对话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型 chip 包含相关的描述性文本或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- [ActionChip]，表示与主要内容相关的操作。
- [CircleAvatar]，用于显示实体的图片或首字母缩写。
- [Wrap]，一个将其子组件按多个横向或纵向行显示的组件。
- [ChipTheme] 组件，可以覆盖其子组件的 chip 主题。
- [Theme] 组件，功能与 [ChipTheme] 类似，但作用于整体主题。
- [ThemeData]，其中包含一个默认的 [ChipThemeData]。

## 构造函数

### new

```dart
const ChipThemeData({
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  Color? deleteIconColor,
  Color? disabledColor,
  Color? selectedColor,
  Color? secondarySelectedColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? selectedShadowColor,
  bool? showCheckmark,
  Color? checkmarkColor,
  EdgeInsetsGeometry? labelPadding,
  EdgeInsetsGeometry? padding,
  BorderSide? side,
  OutlinedBorder? shape,
  TextStyle? labelStyle,
  TextStyle? secondaryLabelStyle,
  Brightness? brightness,
  double? elevation,
  double? pressElevation,
  IconThemeData? iconTheme,
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
})
```

根据一组确切的值创建 [ChipThemeData]。除 [shadowColor]、[selectedShadowColor]、[elevation] 和 [pressElevation] 可以为空外，其他值都必须指定。

此构造函数很少被直接使用，主要由 [lerp] 用于基于两个主题创建中间主题。

### fromDefaults

```dart
ChipThemeData.fromDefaults({
  Brightness? brightness,
  Color? primaryColor,
  required Color secondaryColor,
  required TextStyle labelStyle,
})
```

根据亮度、主色和文本样式生成 ChipThemeData。

[brightness] 用于从默认值中选择主色。

可选的 [primaryColor] 用作其他颜色的基础颜色。[primaryColor] 的不透明度会被忽略。如果指定了 [primaryColor]，则会忽略 [brightness]，主题的亮度由 [primaryColor] 决定。

[primaryColor] 和 [brightness] 只能指定其中一个。

[secondaryColor] 用于 [ChoiceChip] 所需的选中颜色。

此方法用于为 [ThemeData] 生成默认的 chip 主题。

## 静态方法

### lerp

```dart
ChipThemeData? lerp(ChipThemeData? a, ChipThemeData? b, double t)
```

在两个 chip 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### avatarBoxConstraints

覆盖 [ChipAttributes.avatarBoxConstraints] 的默认值，即头像组件的尺寸约束。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### backgroundColor

覆盖 [ChipAttributes.backgroundColor] 的默认值，用于未选中、已启用状态下的 chip 背景。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### brightness

覆盖所有 chip 的默认值，影响 chip 渲染中各种基础 material 颜色的选择。

### checkmarkColor

覆盖 [CheckmarkableChipAttributes.checkmarkColor] 的默认值。

此属性适用于 [FilterChip]、[InputChip]、[RawChip]。

### color

覆盖 [ChipAttributes.color] 的默认值。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### deleteIconBoxConstraints

覆盖 [DeletableChipAttributes.deleteIconBoxConstraints] 的默认值，即删除图标组件的尺寸约束。

此属性适用于 [Chip]、[FilterChip]、[InputChip]、[RawChip]。

### deleteIconColor

覆盖 [DeletableChipAttributes.deleteIconColor] 的默认值。

此属性适用于 [Chip]、[InputChip]、[RawChip]。

### disabledColor

覆盖 [DisabledChipAttributes.disabledColor] 的默认值，即表示 chip 未启用的背景颜色。

此属性适用于 [ActionChip]、[ChoiceChip]、[FilterChip]、[InputChip] 和 [RawChip]。

### elevation

覆盖 [ChipAttributes.elevation] 的默认值，即 chip 的 [Material] 的高度提升值。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### iconTheme

覆盖 [ChipAttributes.iconTheme] 的默认值，即 chip 中所有图标使用的主题。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### labelPadding

覆盖 [ChipAttributes.labelPadding] 的默认值，即 chip 标签组件周围的内边距。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### labelStyle

覆盖 [ChipAttributes.labelStyle] 的默认值，即包含 chip 标签的 [DefaultTextStyle] 的样式。

此设置只对遵循 [DefaultTextStyle] 的标签组件（如 [Text]）有效。

此属性适用于 [ActionChip]、[Chip]、[FilterChip]、[InputChip]、[RawChip]。

### padding

覆盖 [ChipAttributes.padding] 的默认值，即 chip 内容与外部 [shape] 之间的内边距。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### pressElevation

覆盖 [TappableChipAttributes.pressElevation] 的默认值，即 chip 被"按下"或点击时其 [Material] 的高度提升值。

此属性适用于 [ActionChip]、[InputChip]、[RawChip]。

### secondaryLabelStyle

覆盖 [ChoiceChip.labelStyle] 的默认值，即包含 chip 标签的 [DefaultTextStyle] 的样式。

此设置只对遵循 [DefaultTextStyle] 的标签组件（如 [Text]）有效。

### secondarySelectedColor

覆盖 [ChoiceChip.selectedColor] 的默认值，即表示 chip 已选中的背景颜色。

### selectedColor

覆盖 [SelectableChipAttributes.selectedColor] 的默认值，即表示 chip 已选中的背景颜色。

此属性适用于 [ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### selectedShadowColor

覆盖 [SelectableChipAttributes.selectedShadowColor] 的默认值，即当 chip 的高度提升值大于 0 且 chip 处于选中状态时，其阴影的颜色。

此属性适用于 [ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### shadowColor

覆盖 [ChipAttributes.shadowColor] 的默认值，即当 chip 的高度提升值大于 0 时，其阴影的颜色。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### shape

覆盖 [ChipAttributes.shape] 的默认值，即绘制在 chip 周围的边框形状。

此形状与 [side] 结合，创建带有描边装饰的形状。如果它是一个 [WidgetStateOutlinedBorder]，则会使用 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 进行解析：

- [WidgetState.disabled]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.pressed]。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### showCheckmark

覆盖 [CheckmarkableChipAttributes.showCheckmark] 的默认值，指示是否显示对勾标记。

此属性适用于 [FilterChip]、[InputChip]、[RawChip]。

### side

覆盖 [ChipAttributes.side] 的默认值，即 chip 描边的颜色和粗细。

此值与 [shape] 结合，创建带有描边装饰的形状。如果它是一个 [WidgetStateBorderSide]，则会使用 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 进行解析：

- [WidgetState.disabled]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.pressed]。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

### surfaceTintColor

覆盖 [ChipAttributes.surfaceTintColor] 的默认值，即当 chip 的高度提升值大于 0 时，其表面色调叠加层的颜色。

此属性适用于 [ActionChip]、[Chip]、[ChoiceChip]、[FilterChip]、[InputChip]、[RawChip]。

## 实例方法

### copyWith

```dart
ChipThemeData copyWith({
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  Color? deleteIconColor,
  Color? disabledColor,
  Color? selectedColor,
  Color? secondarySelectedColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? selectedShadowColor,
  bool? showCheckmark,
  Color? checkmarkColor,
  EdgeInsetsGeometry? labelPadding,
  EdgeInsetsGeometry? padding,
  BorderSide? side,
  OutlinedBorder? shape,
  TextStyle? labelStyle,
  TextStyle? secondaryLabelStyle,
  Brightness? brightness,
  double? elevation,
  double? pressElevation,
  IconThemeData? iconTheme,
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
</content>
