---
title: DividerThemeData
slug: DividerThemeData-class
---

定义 [Divider]、[VerticalDivider]、[ListTile] 之间的分隔线以及 [DataTable] 行之间分隔线的视觉属性。

后代组件通过 [DividerTheme.of] 获取当前的 [DividerThemeData] 对象。可以使用 [DividerThemeData.copyWith] 自定义 [DividerThemeData] 实例。

通常，[DividerThemeData] 会作为整体 [Theme] 的一部分，通过 [ThemeData.dividerTheme] 指定。

[DividerThemeData] 的所有属性默认均为 `null`。当属性为 null 时，各组件会提供自己的默认值。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const DividerThemeData({
  Color? color,
  double? space,
  double? thickness,
  double? indent,
  double? endIndent,
  BorderRadiusGeometry? radius,
})
```

创建一个可用于 [DividerTheme] 或 [ThemeData.dividerTheme] 的主题。

## 静态方法

### lerp

```dart
DividerThemeData lerp(
  DividerThemeData? a,
  DividerThemeData? b,
  double t,
)
```

在两个 Divider 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### color

[Divider] 和 [VerticalDivider] 的颜色，也用于 [ListTile] 之间、[DataTable] 行之间等场景的分隔线。

### endIndent

[Divider] 尾部边缘或 [VerticalDivider] 底部边缘的空白区域大小。

### indent

[Divider] 前导边缘或 [VerticalDivider] 顶部边缘的空白区域大小。

### radius

应用于 [Divider] 或 [VerticalDivider] 的边框圆角半径。

如果不为 null，此半径将用于圆化分隔线的角。

### space

[Divider] 的高度或 [VerticalDivider] 的宽度。

表示分隔线所占据的水平或垂直空间大小。

### thickness

分隔线内绘制线条的粗细。

## 实例方法

### copyWith

```dart
DividerThemeData copyWith({
  Color? color,
  double? space,
  double? thickness,
  double? indent,
  double? endIndent,
  BorderRadiusGeometry? radius,
})
```

创建此对象的副本，并将给定字段替换为新值。
