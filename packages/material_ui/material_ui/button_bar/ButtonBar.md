---
title: ButtonBar
slug: ButtonBar-class
---

一行末端对齐的按钮，当水平空间不足时会排列成一列。

## 迁移到 [OverflowBar]

[ButtonBar] 已被更高效的组件 [OverflowBar] 取代。

```dart
// Before
// ignore: deprecated_member_use
ButtonBar(
  alignment: MainAxisAlignment.spaceEvenly,
  children: <Widget>[
    TextButton( child: const Text('Button 1'), onPressed: () {}),
    TextButton( child: const Text('Button 2'), onPressed: () {}),
    TextButton( child: const Text('Button 3'), onPressed: () {}),
  ],
);
```

```dart
// After
OverflowBar(
  alignment: MainAxisAlignment.spaceEvenly,
  children: <Widget>[
    TextButton( child: const Text('Button 1'), onPressed: () {}),
    TextButton( child: const Text('Button 2'), onPressed: () {}),
    TextButton( child: const Text('Button 3'), onPressed: () {}),
  ],
);
```

更多细节请参阅 [OverflowBar] 的文档。

## 使用 [ButtonBar]

根据 [buttonPadding] 水平放置按钮。子组件在一个采用 [MainAxisAlignment.end] 的 [Row] 中排列。当 [Directionality] 为 [TextDirection.ltr] 时，button bar 的子组件靠右对齐，最后一个子组件成为最右侧的子组件。当 [Directionality] 为 [TextDirection.rtl] 时，子组件靠左对齐，最后一个子组件成为最左侧的子组件。

如果 button bar 的宽度超过了组件上的最大宽度约束，它会将按钮排列成一列。这里的关键区别在于，此时 [MainAxisAlignment] 会被当作交叉轴/水平方向的对齐方式处理。例如，如果按钮溢出，且 [ButtonBar.alignment] 被设为 [MainAxisAlignment.start]，按钮会对齐到 button bar 的水平起始位置。

[ButtonBar] 可以使用 [ButtonBarTheme] 进行配置。对于 ButtonBar 上任何为 null 的属性，会改用周围 ButtonBarTheme 的相应属性。如果 ButtonBarTheme 的属性也为 null，该属性会使用下方字段文档中描述的默认值。

[children] 会被包裹在一个 [ButtonTheme] 中，这个 ButtonTheme 是周围 ButtonTheme 的副本，其按钮属性会按上述方式被 ButtonBar 的属性覆盖。这些属性包括 [buttonTextTheme]、[buttonMinWidth]、[buttonHeight]、[buttonPadding] 和 [buttonAlignedDropdown]。

[Dialog] 用它来排列对话框底部的操作按钮。

另请参阅：

- [TextButton]：一个没有阴影的简单扁平按钮。
- [ElevatedButton]：一个按下时 Material 会升高的填充按钮。
- [OutlinedButton]：带边框轮廓的 [TextButton]。
- [Card]：通常在其底部放置 [ButtonBar]。
- [Dialog]：使用 [ButtonBar] 放置其操作按钮。
- [ButtonBarTheme]：配置 [ButtonBar]。

## 构造函数

### new

```dart
const ButtonBar({
  super.key,
  MainAxisAlignment? alignment,
  MainAxisSize? mainAxisSize,
  ButtonTextTheme? buttonTextTheme,
  double? buttonMinWidth,
  double? buttonHeight,
  EdgeInsetsGeometry? buttonPadding,
  bool? buttonAlignedDropdown,
  ButtonBarLayoutBehavior? layoutBehavior,
  VerticalDirection? overflowDirection,
  double? overflowButtonSpacing,
  List<Widget> children = const <Widget>[],
})
```

创建一个 button bar。

如果 [buttonMinWidth] 和 [buttonHeight] 不为 null，两者都必须为非负数。

## 实例属性

### alignment

子组件沿水平轴的排列方式。

如果为 null，则使用 [ButtonBarThemeData.alignment]。如果该值也为 null，默认值为 [MainAxisAlignment.end]。

### buttonAlignedDropdown

重写周围的 [ButtonThemeData.alignedDropdown]，用于定义 [DropdownButton] 菜单的宽度是否与按钮宽度一致。

如果为 null，则使用周围的 [ButtonBarThemeData.buttonAlignedDropdown]。如果该值也为 null，默认值为 false。

### buttonHeight

重写周围的 [ButtonThemeData.height]，用于定义按钮的最小高度。

如果为 null，则使用周围的 [ButtonBarThemeData.buttonHeight]。如果该值也为 null，默认值为 36.0 逻辑像素。

### buttonMinWidth

重写周围的 [ButtonThemeData.minWidth]，用于定义按钮的最小宽度。

如果为 null，则使用周围的 [ButtonBarThemeData.buttonMinWidth]。如果该值也为 null，默认值为 64.0 逻辑像素。

### buttonPadding

重写周围的 [ButtonThemeData.padding]，用于定义按钮子组件（通常是按钮的标签）的内边距。

如果为 null，则使用周围的 [ButtonBarThemeData.buttonPadding]。如果该值也为 null，默认值为左右各 8.0 逻辑像素。

### buttonTextTheme

重写周围的 [ButtonBarThemeData.buttonTextTheme]，用于定义按钮的基础颜色、大小、内部内边距和形状。

如果为 null，则使用周围的 [ButtonBarThemeData.buttonTextTheme]。如果该值也为 null，默认值为 [ButtonTextTheme.primary]。

### children

要水平排列的按钮。

通常是 [ElevatedButton] 或 [TextButton] 组件。

### layoutBehavior

定义 [ButtonBar] 应根据最小尺寸约束确定自身大小，还是根据内边距确定自身大小。

重写周围的 [ButtonThemeData.layoutBehavior]。

如果为 null，则使用周围的 [ButtonBarThemeData.layoutBehavior]。如果该值也为 null，默认值为 [ButtonBarLayoutBehavior.padded]。

### mainAxisSize

有多少水平空间可用。参见 [Row.mainAxisSize]。

如果为 null，则使用周围的 [ButtonBarThemeData.mainAxisSize]。如果该值也为 null，默认值为 [MainAxisSize.max]。

### overflowButtonSpacing

button bar 溢出时按钮之间的间距。

如果 [children] 无法排在一行内，就会被排列成一列。当发生溢出时，此参数会在按钮之间添加额外的垂直间距。

按钮间距的视觉效果可能比设定的值更大。这是因为大多数按钮遵循 48px 的 [MaterialTapTargetSize]。因此，即使一个按钮在视觉上高度为 36px，它在垂直方向上占用的空间仍可能达到 48px。

如果为 null，则在溢出状态下按钮之间不会添加任何间距。

### overflowDirection

定义 [ButtonBar] 的子组件溢出时的垂直排列方向。

如果 [children] 无法排在一行内，就会被排列成一列。如果此属性设为 [VerticalDirection.down]，第一个操作会位于列的顶部，因为它"从"顶部"开始"，"到"底部"结束"。反之，如果此属性设为 [VerticalDirection.up]，第一个操作会位于列的底部，因为它"从"底部"开始"，"到"顶部"结束"。

如果为 null，则使用周围的 [ButtonBarThemeData.overflowDirection]。如果该值也为 null，默认值为 [VerticalDirection.down]。
</content>
