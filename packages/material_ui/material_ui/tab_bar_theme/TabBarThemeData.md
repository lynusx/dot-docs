---
title: TabBarThemeData
slug: TabBarThemeData-class
---

为后代 [TabBar] 组件定义默认属性值。

后代组件通过 [TabBarTheme.of] 获取当前的 [TabBarThemeData] 对象。可以使用 [TabBarThemeData.copyWith] 定制 [TabBarThemeData] 实例。

通常会通过 [ThemeData.tabBarTheme] 将 [TabBarThemeData] 指定为整体 [Theme] 的一部分。

[TabBarThemeData] 的所有属性默认均为 `null`。为 null 时，如果 [ThemeData] 中存在对应的值，[TabBar] 会使用这些值；否则会提供自己的默认值。详情请参阅各个 [TabBar] 属性。

另请参阅：

- [TabBar]，用于显示一排标签。
- [ThemeData]，描述应用的整体主题信息。

## 构造函数

### new

```dart
const TabBarThemeData({
  Decoration? indicator,
  Color? indicatorColor,
  TabBarIndicatorSize? indicatorSize,
  Color? dividerColor,
  double? dividerHeight,
  Color? labelColor,
  EdgeInsetsGeometry? labelPadding,
  TextStyle? labelStyle,
  Color? unselectedLabelColor,
  TextStyle? unselectedLabelStyle,
  WidgetStateProperty<Color?>? overlayColor,
  InteractiveInkFeatureFactory? splashFactory,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  TabAlignment? tabAlignment,
  TextScaler? textScaler,
  TabIndicatorAnimation? indicatorAnimation,
  BorderRadius? splashBorderRadius,
})
```

创建一个可用于 [ThemeData.tabBarTheme] 的标签栏主题。

## 静态方法

### lerp

```dart
TabBarThemeData lerp(TabBarThemeData a, TabBarThemeData b, double t)
```

在两个标签栏主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### dividerColor

重写 [TabBar.dividerColor] 的默认值。

### dividerHeight

重写 [TabBar.dividerHeight] 的默认值。

### indicator

重写 [TabBar.indicator] 的默认值。

### indicatorAnimation

重写 [TabBar.indicatorAnimation] 的默认值。

### indicatorColor

重写 [TabBar.indicatorColor] 的默认值。

### indicatorSize

重写 [TabBar.indicatorSize] 的默认值。

### labelColor

重写 [TabBar.labelColor] 的默认值。

如果 [labelColor] 是 [WidgetStateColor]，则实际生效的颜色将取决于 [WidgetState.selected] 状态，即该 [Tab] 是否被选中。在未选中状态下，即使 [TabBar.unselectedLabelColor] 或 [unselectedLabelColor] 非空，也会使用此 [WidgetStateColor] 解析出的颜色。

### labelPadding

重写 [TabBar.labelPadding] 的默认值。

如果部分标签同时包含图标和文本，而另一部分标签只有图标或文本，此内边距会在垂直方向上进行调整，以便为所有标签提供统一的内边距。

### labelStyle

重写 [TabBar.labelStyle] 的默认值。

### mouseCursor

{@macro material_ui.tabs.mouseCursor}

如果指定，会重写 [TabBar.mouseCursor] 的默认值。

### overlayColor

重写 [TabBar.overlayColor] 的默认值。

### splashBorderRadius

定义超出标签边界的水波纹的裁剪半径。

### splashFactory

重写 [TabBar.splashFactory] 的默认值。

### tabAlignment

重写 [TabBar.tabAlignment] 的默认值。

### textScaler

重写 [TabBar.textScaler] 的默认值。

### unselectedLabelColor

重写 [TabBar.unselectedLabelColor] 的默认值。

### unselectedLabelStyle

重写 [TabBar.unselectedLabelStyle] 的默认值。

## 实例方法

### copyWith

```dart
TabBarThemeData copyWith({
  Decoration? indicator,
  Color? indicatorColor,
  TabBarIndicatorSize? indicatorSize,
  Color? dividerColor,
  double? dividerHeight,
  Color? labelColor,
  EdgeInsetsGeometry? labelPadding,
  TextStyle? labelStyle,
  Color? unselectedLabelColor,
  TextStyle? unselectedLabelStyle,
  WidgetStateProperty<Color?>? overlayColor,
  InteractiveInkFeatureFactory? splashFactory,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  TabAlignment? tabAlignment,
  TextScaler? textScaler,
  TabIndicatorAnimation? indicatorAnimation,
  BorderRadius? splashBorderRadius,
})
```

创建此对象的一份副本，并用给定字段的新值替换原值。
