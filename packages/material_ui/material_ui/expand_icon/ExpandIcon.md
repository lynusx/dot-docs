---
title: ExpandIcon
slug: ExpandIcon-class
---

一个表示可旋转展开/折叠按钮的组件。图标在被按下时会旋转 180 度，再次按下时则会反向执行该动画。其底层图标为 [Icons.expand_more]。

展开图标本身不包含用于无障碍访问的语义标签。若要使其具备无障碍访问能力，应使用 [MergeSemantics] 将其与标签合并。[ExpansionPanel] 组件会自动完成这一操作。

若需要更通用的带图标可按压按钮实现，请参阅 [IconButton]。

另请参阅：

- https://material.io/design/iconography/system-icons.html

## 构造函数

### new

```dart
const ExpandIcon({
  super.key,
  bool isExpanded = false,
  double size = 24.0,
  required ValueChanged<bool>? onPressed,
  EdgeInsetsGeometry padding = const EdgeInsets.all(8.0),
  Color? color,
  Color? disabledColor,
  Color? expandedColor,
  Color? splashColor,
  Color? highlightColor,
})
```

创建一个 [ExpandIcon]，指定给定的内边距，以及图标被按下时触发的回调。

## 实例属性

### color

{@template material_ui.ExpandIcon.color}
图标的颜色。

当主题的 [ThemeData.brightness] 为 [Brightness.light] 时，默认值为 [Colors.black54]；为 [Brightness.dark] 时，默认值为 [Colors.white60]。此设定符合 Material Design 关于[图标](https://material.io/design/iconography/system-icons.html#color)和[深色主题](https://material.io/design/color/dark-theme.html#ui-application)的规范。
{@endtemplate}

### disabledColor

图标在禁用状态（即 [onPressed] 为 null）下的颜色。

当主题的 [ThemeData.brightness] 为 [Brightness.light] 时，默认值为 [Colors.black38]；为 [Brightness.dark] 时，默认值为 [Colors.white38]。此设定符合 Material Design 关于[图标](https://material.io/design/iconography/system-icons.html#color)和[深色主题](https://material.io/design/color/dark-theme.html#ui-application)的规范。

### expandedColor

图标处于展开状态时的颜色。

当主题的 [ThemeData.brightness] 为 [Brightness.light] 时，默认值为 [Colors.black54]；为 [Brightness.dark] 时，默认值为 [Colors.white]。此设定符合 Material Design 关于[图标](https://material.io/design/iconography/system-icons.html#color)和[深色主题](https://material.io/design/color/dark-theme.html#ui-application)的规范。

### highlightColor

定义 IconButton 的高亮颜色。

默认值为 [ThemeData.highlightColor]。

### isExpanded

表示图标是否处于展开状态。

以不同的 [isExpanded] 值重建该组件会触发动画，但不会触发 [onPressed] 回调。

### onPressed

图标被按下、状态在展开和折叠之间切换时触发的回调，会将当前状态的值传入回调。

如果将此值设为 null，按钮将被禁用。

### padding

图标周围的内边距。整个带内边距的图标区域都会响应输入手势。

默认在四周各留 8 的内边距。

### size

图标的大小。

默认值为 24。

### splashColor

定义 IconButton 的水波纹颜色。

如果 [ThemeData.useMaterial3] 为 true，此字段将被忽略，因为 [IconButton.splashColor] 也会被忽略，此时应改用 [highlightColor]。

默认值为 [ThemeData.splashColor]。
