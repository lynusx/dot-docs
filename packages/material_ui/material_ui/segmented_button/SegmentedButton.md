---
title: SegmentedButton
slug: SegmentedButton-class
---

一种 Material 按钮，允许用户从有限的一组选项中进行选择。

分段按钮用于帮助用户选择选项、切换视图或对元素排序。通常用于只有 2 至 5 个选项的场景。

这些选项由 [segments] 字段中用 [ButtonSegment] 条目描述的分段来表示。每个分段都有一个 [ButtonSegment.value]，用于指示哪些分段被选中。

[selected] 字段是一组已选中的 [ButtonSegment.value]。应用应根据 [onSelectionChanged] 的更新来更新此字段。

默认情况下，一次只能选中一个分段（用于互斥选择）。可以通过 [multiSelectionEnabled] 字段放宽此限制。

与 [ButtonStyleButton] 一样，[SegmentedButton] 的外观可以通过 [ButtonStyle] 类型的 [style] 字段配置。不过，与其他按钮不同的是，部分样式参数应用于整个分段按钮，而其他参数则用于每个分段。

默认情况下，会用一个对勾图标来表示已选中的项。要配置此行为，可以使用 [showSelectedIcon] 和 [selectedIcon] 字段。

各个分段可以通过其 [ButtonSegment.enabled] 标志启用或禁用。如果 [onSelectionChanged] 字段为 null，则整个分段按钮都会被禁用，与各分段的设置无关。

<callout-box>

此示例展示了如何显示单选或多选的 [SegmentedButton]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/segmented_button/segmented_button.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [SegmentedButton.styleFrom] 自定义 [SegmentedButton]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/segmented_button/segmented_button.1.dart#body}

</callout-box>

另请参阅：

- Material Design 规范：<https://m3.material.io/components/segmented-buttons/overview>
- [ButtonStyle]，可用于 [style] 字段，配置按钮及其分段的外观。
- [ToggleButtons]，一个为 Material 2 构建的类似组件。[SegmentedButton] 应被视为 [ToggleButtons] 的替代方案。
- [Radio]，一种向用户呈现互斥选项集合的替代方式。
- [FilterChip]、[ChoiceChip]，当需要展示五个以上选项时可以使用它们。

## 构造函数

### new

```dart
const SegmentedButton({
  super.key,
  required List<ButtonSegment<T>> segments,
  required Set<T> selected,
  void Function(Set<T>)? onSelectionChanged,
  bool multiSelectionEnabled = false,
  bool emptySelectionAllowed = false,
  EdgeInsets? expandedInsets,
  ButtonStyle? style,
  bool showSelectedIcon = true,
  Widget? selectedIcon,
  Axis direction = Axis.horizontal,
})
```

创建一个 const 的 [SegmentedButton]。

[segments] 必须至少包含一个分段，但建议包含两到五个分段。如果只需要单个分段，可考虑改用 [Checkbox] 或 [Radio] 组件。如果需要五个以上的选项，可考虑使用 [FilterChip] 或 [ChoiceChip] 组件。

如果 [onSelectionChanged] 为 null，则整个分段按钮都会被禁用。

默认情况下，[selected] 只能包含一个条目。但是，如果 [multiSelectionEnabled] 为 true，则 [selected] 可以包含多个条目。如果 [emptySelectionAllowed] 为 true，则 [selected] 可以为空。

## 静态方法

### styleFrom

```dart
ButtonStyle styleFrom({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? selectedForegroundColor,
  Color? selectedBackgroundColor,
  Color? disabledForegroundColor,
  Color? disabledBackgroundColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? iconColor,
  double? iconSize,
  Color? disabledIconColor,
  Color? overlayColor,
  double? elevation,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  Size? minimumSize,
  Size? fixedSize,
  Size? maximumSize,
  BorderSide? side,
  OutlinedBorder? shape,
  MouseCursor? enabledMouseCursor,
  MouseCursor? disabledMouseCursor,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
})
```

一个静态便捷方法，通过简单的值构造分段按钮的 [ButtonStyle]。

[foregroundColor]、[selectedForegroundColor] 和 [disabledForegroundColor] 颜色用于创建一个 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor]；如果未指定 [overlayColor]，还会据此派生出一个 [ButtonStyle.overlayColor]。

如果指定了 [overlayColor] 且其值为 [Colors.transparent]，则按下/聚焦/悬停高亮效果实际上会被消除。否则会创建一个不透明度与默认值相同的 [WidgetStateProperty]。

[backgroundColor]、[selectedBackgroundColor] 和 [disabledBackgroundColor] 颜色用于创建一个 [WidgetStateProperty] 类型的 [ButtonStyle.backgroundColor]。

类似地，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

其余参数要么直接使用，要么用于创建一个所有状态下取值相同的 [WidgetStateProperty]。

所有参数默认值均为 null。因此默认情况下此方法返回一个不覆盖任何内容的 [ButtonStyle]。

<callout-box>

例如，要覆盖 [SegmentedButton] 的默认文字和图标颜色，以及其叠加颜色（overlay color），并对按下、聚焦和悬停状态应用标准的不透明度调整，可以这样写：

{@example /example/lib/segmented_button/segmented_button.1.dart#body}

```dart
SegmentedButton<int>(
  style: SegmentedButton.styleFrom(
    foregroundColor: Colors.black,
    selectedForegroundColor: Colors.white,
    backgroundColor: Colors.amber,
    selectedBackgroundColor: Colors.red,
  ),
  segments: const <ButtonSegment<int>>[
    ButtonSegment<int>(
      value: 0,
      label: Text('0'),
      icon: Icon(Icons.calendar_view_day),
    ),
    ButtonSegment<int>(
      value: 1,
      label: Text('1'),
      icon: Icon(Icons.calendar_view_week),
    ),
  ],
  selected: const <int>{0},
  onSelectionChanged: (Set<int> selection) {},
),
```

</callout-box>

## 实例属性

### direction

按钮 [segments] 的排列方向。

如果为 [Axis.vertical]，各分段会纵向排列，[segments] 中的第一项会位于顶部。

默认值为 [Axis.horizontal]。

### emptySelectionAllowed

决定是否允许没有分段被选中。

如果为 true，则允许没有任何分段被选中，即 [selected] 可以为空。如果用户点击一个已选中的分段，它会从传给 [onSelectionChanged] 的选中集合中移除。

如果为 false（默认值），则必须至少有一个分段被选中。如果用户点击唯一被选中的分段，它不会被取消选中，[onSelectionChanged] 也不会被调用。

### expandedInsets

根据 [expandedInsets] 决定分段按钮的尺寸和内边距。

如果为 null（默认值），按钮会采用其固有内容尺寸。如果指定了该值，按钮会扩展以填满其父组件的空间，[EdgeInsets] 定义了内边距。

### multiSelectionEnabled

决定是否可以同时选中多个分段。

如果为 true，则可以选中多个分段。选中一个分段时，其他已选中的分段会保持选中状态。再次选中一个已选中的分段会取消选中它。

如果为 false，则同一时间只能选中一个分段。选中某个分段时，之前选中的分段会被取消选中。

默认值为 false，即同一时间只能选中一个分段。

### onSelectionChanged

选择发生变化时调用的函数。

回调的参数表示哪些分段被选中。

回调为 null 时，整个 [SegmentedButton] 会被禁用，不再响应输入。

默认值为 null。

### segments

按钮中各分段的描述。

这是一个必需参数，且必须至少包含一个分段，但建议包含两到五个分段。如果只需要单个分段，可考虑改用 [Checkbox] 或 [Radio] 组件。如果需要五个以上的选项，可考虑使用 [FilterChip] 或 [ChoiceChip] 组件。

### selected

一组 [ButtonSegment.value]，表示哪些 [segments] 被选中。

由于 [SegmentedButton] 不会维护选择状态，因此需要在响应 [onSelectionChanged] 调用时更新此值。

这是一个必需参数。

### selectedIcon

用于表示某个分段已被选中的图标。

如果 [showSelectedIcon] 为 true，则对于已选中的分段，此图标会显示在 [ButtonSegment.label] 之前，并替换 [ButtonSegment.icon]（如果指定了的话）。

默认为使用 [Icons.check] 的 [Icon]。

### showSelectedIcon

决定已选中的分段上是否显示 [selectedIcon]（通常是使用 [Icons.check] 的图标）。

如果为 true，[selectedIcon] 会显示在分段的起始位置。如果同时提供了 [ButtonSegment.label] 和 [ButtonSegment.icon]，则图标会被替换为 [selectedIcon]。如果只提供了图标或标签，则 [selectedIcon] 会显示在分段的起始位置。

如果为 false，则不使用 [selectedIcon]，已选中的分段上不会显示它。

默认值为 true，即已选中的分段上会显示 [selectedIcon]。

### style

自定义此按钮的外观。

以下样式属性应用于整个分段按钮：

- [ButtonStyle.shadowColor]
- [ButtonStyle.elevation]
- [ButtonStyle.side]——用于外部形状以及分段之间的分隔线。
- [ButtonStyle.shape]

以下样式属性应用于每个单独的按钮分段。对于类型为 [WidgetStateProperty] 的属性，会根据分段当前的状态进行解析：

- [ButtonStyle.textStyle]
- [ButtonStyle.backgroundColor]
- [ButtonStyle.foregroundColor]
- [ButtonStyle.overlayColor]
- [ButtonStyle.surfaceTintColor]
- [ButtonStyle.elevation]
- [ButtonStyle.padding]
- [ButtonStyle.iconColor]
- [ButtonStyle.iconSize]
- [ButtonStyle.mouseCursor]
- [ButtonStyle.visualDensity]
- [ButtonStyle.tapTargetSize]
- [ButtonStyle.animationDuration]
- [ButtonStyle.enableFeedback]
- [ButtonStyle.alignment]
- [ButtonStyle.splashFactory]

如果提供了 [ButtonStyle.side]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.focused]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。
- [WidgetState.selected]。
