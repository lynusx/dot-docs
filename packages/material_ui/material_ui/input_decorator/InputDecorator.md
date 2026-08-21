---
title: InputDecorator
slug: InputDecorator-class
---

定义 Material Design 文本字段的外观。

[InputDecorator] 会在其输入子组件 [child] 周围显示 Material Design 文本字段的视觉元素。这些视觉元素本身由 [InputDecoration] 对象定义，它们的布局和外观取决于 `baseStyle`、`textAlign`、`isFocused` 和 `isEmpty` 参数。

[TextField] 使用此组件来装饰其 [EditableText] 子组件。

可以使用 [InputDecorator] 创建外观和行为都类似 [TextField]、但支持其他输入方式的组件。

需要其祖先节点中有一个 [Material] 组件。[child] 组件以及 [decoration] 中指定的装饰性组件，其基线值都必须为非负数。

另请参阅：

- [TextField]，使用 [InputDecorator] 在其 [EditableText] 子组件周围显示边框、标签和图标。
- [Decoration] 和 [DecoratedBox]，用于在其他组件周围绘制任意装饰。

## 构造函数

### new

```dart
const InputDecorator({
  super.key,
  required InputDecoration decoration,
  TextStyle? baseStyle,
  TextAlign? textAlign,
  TextAlignVertical? textAlignVertical,
  bool isFocused = false,
  bool isHovering = false,
  bool expands = false,
  bool isEmpty = false,
  Widget? child,
})
```

创建一个为 [TextField] 显示边框、标签和图标的组件。

[isFocused]、[isHovering]、[expands] 和 [isEmpty] 参数不能为 null。

## 静态方法

### containerOf

```dart
RenderBox? containerOf(BuildContext context)
```

定义此装饰器"容器"的 RenderBox。这是当 [InputDecoration.filled] 为 true 时被填充的区域。该区域与 [InputDecoration.icon] 相邻，且位于包含 [InputDecoration.helperText]、[InputDecoration.errorText] 和 [InputDecoration.counterText] 的组件上方。

[TextField] 会在该容器内渲染墨水涟漪效果。

## 实例属性

### baseStyle

当 [decoration] 未提供显式样式时，用作标签、提示、计数器和错误样式基础的样式。

如果为 null，[baseStyle] 默认使用当前 [Theme] 中的 `titleMedium` 样式，参见 [ThemeData.textTheme]。

[baseStyle] 的 [TextStyle.textBaseline] 用于确定文本对齐所使用的基线。

### child

此组件在组件树中的下方组件。

通常是 [EditableText]、[DropdownButton] 或 [InkWell]。

### decoration

装饰子组件时使用的文字和样式。

[InputDecoration] 中为 null 的属性会使用环境 [InputDecorationThemeData] 中对应的值进行初始化。

### expands

如果为 true，输入字段的高度会尽可能大。

如果被包裹在会约束其子组件高度的组件中（例如 Expanded 或 SizedBox），只有当 [expands] 设为 true 时，输入字段才会受到影响。

参见 [TextField.minLines] 和 [TextField.maxLines]，它们是影响输入高度的相关方式。当 [expands] 为 true 时，两者都必须为 null，以避免在确定高度时产生歧义。

默认值为 false。

### isEmpty

输入字段是否为空。

决定标签文字的位置，以及是否显示提示文字。

默认值为 false。

### isFocused

输入字段是否获得焦点。

决定标签文字的位置，以及边框的颜色和粗细。

默认值为 false。

另请参阅：

- [InputDecoration.hoverColor]，当 [isHovering] 为 true 时，此颜色也会混合进焦点颜色和填充色中，以生成最终颜色。

### isHovering

输入字段是否正被鼠标指针悬停。

决定容器的填充色：为 true 时是 [InputDecoration.hoverColor] 与 [InputDecoration.fillColor] 的混合色，为 false 时则为 [InputDecoration.fillColor]。

默认值为 false。

### textAlign

装饰中的文字应如何水平对齐。

### textAlignVertical

{@macro cupertino_ui.InputDecorator.textAlignVertical}
