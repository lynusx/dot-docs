---
title: SegmentedButtonThemeData
slug: SegmentedButtonThemeData-class
---

覆盖后代 [SegmentedButton] 组件视觉属性的默认值。

后代组件通过 [SegmentedButtonTheme.of] 获取当前的 [SegmentedButtonThemeData] 对象。可以使用 [SegmentedButtonThemeData.copyWith] 自定义 [SegmentedButtonThemeData] 实例。

通常，[SegmentedButtonThemeData] 会通过 [ThemeData.segmentedButtonTheme] 作为整体 [Theme] 的一部分来指定。

所有 [SegmentedButtonThemeData] 属性默认均为 null。当为 null 时，[SegmentedButton] 会计算自己的默认值，通常基于整体主题的 [ThemeData.colorScheme]、[ThemeData.textTheme] 和 [ThemeData.iconTheme]。

## 构造函数

### new

```dart
const SegmentedButtonThemeData({ButtonStyle? style, Widget? selectedIcon})
```

创建一个 [SegmentedButtonThemeData]，可用于覆盖 [SegmentedButtonTheme] 组件中的默认属性。

## 静态方法

### lerp

```dart
SegmentedButtonThemeData lerp(
  SegmentedButtonThemeData? a,
  SegmentedButtonThemeData? b,
  double t,
)
```

在两个分段按钮主题之间进行线性插值。

## 实例属性

### selectedIcon

覆盖 [SegmentedButton.selectedIcon] 属性。

如果非 null，则使用 [selectedIcon] 而不是 [SegmentedButton.selectedIcon] 的默认值。

### style

覆盖 [SegmentedButton] 的默认样式。

非 null 的属性，或解析后非 null 的 [WidgetStateProperty] 值，会覆盖 [SegmentedButton] 使用的默认值。

如果 [style] 为 null，则此主题不会覆盖任何内容。

如果提供了 [ButtonStyle.side]，则会使用 [WidgetStateProperty.resolve] 处理以下 [WidgetState]：

- [WidgetState.focused]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。
- [WidgetState.selected]。

## 实例方法

### copyWith

```dart
SegmentedButtonThemeData copyWith({
  ButtonStyle? style,
  Widget? selectedIcon,
})
```

创建此对象的副本，并将给定字段替换为新值。
