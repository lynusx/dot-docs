---
title: WidgetStateColor
slug: WidgetStateColor-class
---

定义一个同时也是 [WidgetStateProperty] 的 [Color]。

该类使得带有 [Color] 类型属性的组件也能接受 [WidgetStateProperty<Color>] 值。widget state 颜色属性表示一种取决于组件"交互状态"的颜色，这种状态用 [WidgetState] 的 [Set] 表示，例如 [WidgetState.pressed]、[WidgetState.focused] 和 [WidgetState.hovered]。

[WidgetStateColor] 仅应在文档中明确支持的组件上使用，例如 [TimePickerThemeData.dayPeriodColor]。

创建 [WidgetStateColor] 有以下几种方式：1. 创建 [WidgetStateColor] 的子类并实现抽象方法 `resolve`。2. 使用 [WidgetStateColor.resolveWith]，传入一个回调函数，用于在给定状态下解析颜色。3. 使用 [WidgetStateColor.fromMap]，通过 [WidgetStateMap] 来赋值。

{@tool snippet}

本示例通过 const 构造函数定义了一个 [WidgetStateColor]。

```dart
class MyColor extends WidgetStateColor {
  const MyColor() : super(_defaultColor);

  static const int _defaultColor = 0xcafefeed;
  static const int _pressedColor = 0xdeadbeef;

  @override
  Color resolve(Set<WidgetState> states) {
    if (states.contains(WidgetState.pressed)) {
      return const Color(_pressedColor);
    }
    return const Color(_defaultColor);
  }
}
```

{@end-tool}

## 构造函数

### new

```dart
const WidgetStateColor(super.defaultValue)
```

抽象 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromMap

```dart
const WidgetStateColor.fromMap(WidgetStateMap<Color> map)
```

通过 [WidgetStateMap<Color>] 创建一个 [WidgetStateColor]。

{@macro flutter.widgets.WidgetStateProperty.fromMap}
仅应在文档中明确支持 [WidgetStateColor] 的组件上使用（若将其作为普通 [Color] 使用则会抛出错误）。

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
WidgetStateColor.resolveWith(WidgetPropertyResolver<Color> callback)
```

通过 [WidgetPropertyResolver<Color>] 回调函数创建一个 [WidgetStateColor]。

若将其作为普通颜色使用，则会使用在默认状态（空状态集合）下解析出的颜色。

给定的回调参数必须在默认状态下返回一个非空颜色。

## 静态属性

### transparent

一个在所有状态下都为透明色的常量。

## 实例方法

### resolve

```dart
Color resolve(Set<WidgetState> states)
```

override
返回组件处于指定状态时应使用的 [Color]。
