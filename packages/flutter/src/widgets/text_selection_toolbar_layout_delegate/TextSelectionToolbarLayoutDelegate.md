---
title: TextSelectionToolbarLayoutDelegate
slug: TextSelectionToolbarLayoutDelegate-class
---

一个供 [CustomSingleChildLayout] 使用的 [SingleChildLayoutDelegate]，如果空间足够，会将其子组件定位在 [anchorAbove] 上方，否则定位在 [anchorBelow] 下方。

主要用于工具栏或上下文菜单。

另请参阅：

- [TextSelectionToolbar]，它使用此类为自身定位。
- [CupertinoTextSelectionToolbar]，它同样使用此类为自身定位。

## 构造函数

### new

```dart
TextSelectionToolbarLayoutDelegate({
  required Offset anchorAbove,
  required Offset anchorBelow,
  bool? fitsAbove,
})
```

创建一个 TextSelectionToolbarLayoutDelegate 实例。

[fitsAbove] 参数是可选的；如果省略，则会自动计算。

## 静态方法

### centerOn

```dart
double centerOn(double position, double width, double max)
```

返回从零开始的一个距离，该距离使 `width` 尽可能靠近 `position`（从零起算）居中，同时保持在零与 `max` 之间。

## 实例属性

### anchorAbove

{@macro flutter.material.TextSelectionToolbar.anchorAbove}

应以本地坐标提供。

### anchorBelow

{@macro flutter.material.TextSelectionToolbar.anchorAbove}

应以本地坐标提供。

### fitsAbove

是否应将子组件视为能容纳在 anchorAbove 上方。

通常用于强制将子组件绘制在 anchorAbove 处，即使它放不下，例如当 Material 的 [TextSelectionToolbar] 绘制一个展开的溢出菜单时。

如果未提供，则会自动计算。
