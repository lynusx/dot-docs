---
title: TabBarTheme
slug: TabBarTheme-class
---

为后代 [TabBar] 组件定义默认属性值。

后代组件通过 [TabBarTheme.of] 获取当前的 [TabBarThemeData] 对象。可以使用 [TabBarThemeData.copyWith] 定制 [TabBarThemeData] 实例。

通常会通过 [ThemeData.tabBarTheme] 将 [TabBarThemeData] 指定为整体 [Theme] 的一部分。

另请参阅：

- [TabBarThemeData]，描述标签栏主题的实际配置。

## 构造函数

### new

```dart
const TabBarTheme({
  super.key,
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
  TabBarThemeData? data,
  Widget? child,
})
```

创建一个可用于 [ThemeData.tabBarTheme] 的标签栏主题。

## 静态方法

### lerp

```dart
TabBarTheme lerp(TabBarTheme a, TabBarTheme b, double t)
```

在两个标签栏主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

此方法已过时，将在未来版本中弃用：请改用 [TabBarThemeData.lerp]。

### of

```dart
TabBarThemeData of(BuildContext context)
```

返回最近的 [TabBarTheme] 祖先组件的配置 [data]。如果没有祖先组件，则返回 [ThemeData.tabBarTheme]。

典型用法如下：

```dart
TabBarThemeData theme = TabBarTheme.of(context);
```

## 实例属性

### data

no setter
用于所有后代 [TabBar] 组件的属性集合。

### dividerColor

no setter
重写 [TabBar.dividerColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.dividerColor] 属性。

### dividerHeight

no setter
重写 [TabBar.dividerHeight] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.dividerHeight] 属性。

### indicator

no setter
重写 [TabBar.indicator] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.indicator] 属性。

### indicatorAnimation

no setter
重写 [TabBar.indicatorAnimation] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.indicatorAnimation] 属性。

### indicatorColor

no setter
重写 [TabBar.indicatorColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.indicatorColor] 属性。

### indicatorSize

no setter
重写 [TabBar.indicatorSize] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.indicatorSize] 属性。

### labelColor

no setter
重写 [TabBar.labelColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.labelColor] 属性。

### labelPadding

no setter
重写 [TabBar.labelPadding] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.labelPadding] 属性。

### labelStyle

no setter
重写 [TabBar.labelStyle] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.labelStyle] 属性。

### mouseCursor

no setter
重写 [TabBar.mouseCursor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.mouseCursor] 属性。

### overlayColor

no setter
重写 [TabBar.overlayColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.overlayColor] 属性。

### splashFactory

no setter
重写 [TabBar.splashFactory] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.splashFactory] 属性。

### tabAlignment

no setter
重写 [TabBar.tabAlignment] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.tabAlignment] 属性。

### textScaler

no setter
重写 [TabBar.textScaler] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.textScaler] 属性。

### unselectedLabelColor

no setter
重写 [TabBar.unselectedLabelColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.unselectedLabelColor] 属性。

### unselectedLabelStyle

no setter
重写 [TabBar.unselectedLabelStyle] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [TabBarThemeData.unselectedLabelStyle] 属性。

## 实例方法

### copyWith

```dart
TabBarTheme copyWith({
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
})
```

创建此对象的一份副本，并用给定字段的新值替换原值。

此方法已过时，将在未来版本中弃用：请改用 [TabBarThemeData.copyWith] 方法。
