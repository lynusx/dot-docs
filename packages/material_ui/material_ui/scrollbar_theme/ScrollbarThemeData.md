---
title: ScrollbarThemeData
slug: ScrollbarThemeData-class
---

为后代 [Scrollbar] 组件定义默认属性值。

后代组件通过 `ScrollbarTheme.of(context)` 获取当前的 [ScrollbarThemeData] 对象。可以使用 [ScrollbarThemeData.copyWith] 自定义 [ScrollbarThemeData] 实例。

通常，[ScrollbarTheme] 的 [ScrollbarThemeData] 会通过 [ThemeData.scrollbarTheme] 指定为整体 [Theme] 的一部分。

[ScrollbarThemeData] 的所有属性默认都为 `null`。为 null 时，[Scrollbar] 会计算自己的默认值，通常基于整体主题的 [ThemeData.colorScheme]。

另请参阅：

- [ThemeData]，描述应用整体主题信息的类。

## 构造函数

### new

```dart
const ScrollbarThemeData({
  WidgetStateProperty<bool?>? thumbVisibility,
  WidgetStateProperty<double?>? thickness,
  WidgetStateProperty<bool?>? trackVisibility,
  Radius? radius,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackBorderColor,
  double? crossAxisMargin,
  double? mainAxisMargin,
  double? minThumbLength,
  bool? interactive,
})
```

创建一个可用于 [ThemeData.scrollbarTheme] 的主题。

## 静态方法

### lerp

```dart
ScrollbarThemeData lerp(
  ScrollbarThemeData? a,
  ScrollbarThemeData? b,
  double t,
)
```

在两个 Scrollbar 主题之间线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### crossAxisMargin

覆盖所有后代 [Scrollbar] 组件中 [ScrollbarPainter.crossAxisMargin] 属性的默认值。

另请参阅：

- [ScrollbarPainter.crossAxisMargin]，设置滚动条侧边到最近边缘的距离（以逻辑像素为单位）。

### interactive

覆盖所有后代 [Scrollbar] 组件中 [Scrollbar.interactive] 的默认值。

### mainAxisMargin

覆盖所有后代 [Scrollbar] 组件中 [ScrollbarPainter.mainAxisMargin] 属性的默认值。

另请参阅：

- [ScrollbarPainter.mainAxisMargin]，设置滚动条起点和终点到视口边缘的距离（以逻辑像素为单位）。

### minThumbLength

覆盖所有后代 [Scrollbar] 组件中 [ScrollbarPainter.minLength] 属性的默认值。

另请参阅：

- [ScrollbarPainter.minLength]，设置当可滚动的总范围很大、当前可见视口很小、且视口未发生过度滚动时，滚动条滑块可以收缩到的首选最小尺寸。

### radius

覆盖所有后代组件中 [Scrollbar.radius] 的默认值。

### thickness

覆盖所有后代 [Scrollbar] 组件中 [Scrollbar.thickness] 的默认值。

会在以下状态下解析：

- 在 Web 和桌面平台上的 [WidgetState.hovered]。

### thumbColor

覆盖所有后代 [Scrollbar] 组件中 [Scrollbar] 滑块的默认 [Color]。

会在以下状态下解析：

- [WidgetState.dragged]。
- 在 Web 和桌面平台上的 [WidgetState.hovered]。

### thumbVisibility

覆盖所有后代 [Scrollbar] 组件中 [Scrollbar.thumbVisibility] 的默认值。

### trackBorderColor

在 [trackVisibility] 为 true 时，覆盖所有后代 [Scrollbar] 组件中 [Scrollbar] 轨道边框的默认 [Color]。

会在以下状态下解析：

- 在 Web 和桌面平台上的 [WidgetState.hovered]。

### trackColor

在 [trackVisibility] 为 true 时，覆盖所有后代 [Scrollbar] 组件中 [Scrollbar] 轨道的默认 [Color]。

会在以下状态下解析：

- 在 Web 和桌面平台上的 [WidgetState.hovered]。

### trackVisibility

覆盖所有后代 [Scrollbar] 组件中 [Scrollbar.trackVisibility] 的默认值。

## 实例方法

### copyWith

```dart
ScrollbarThemeData copyWith({
  WidgetStateProperty<bool?>? thumbVisibility,
  WidgetStateProperty<double?>? thickness,
  WidgetStateProperty<bool?>? trackVisibility,
  bool? interactive,
  Radius? radius,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackBorderColor,
  double? crossAxisMargin,
  double? mainAxisMargin,
  double? minThumbLength,
})
```

创建此对象的副本，并用给定的字段替换原有值。
