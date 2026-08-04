---
title: WidgetStateColor
slug: WidgetStateColor-class
---

Defines a [Color] that is also a [WidgetStateProperty].

This class exists to enable widgets with [Color] valued properties to also accept [WidgetStateProperty<Color>] values. A widget state color property represents a color which depends on a widget's "interactive state". This state is represented as a [Set] of [WidgetState]s, like [WidgetState.pressed], [WidgetState.focused] and [WidgetState.hovered].

[WidgetStateColor] should only be used with widgets that document their support, like [TimePickerThemeData.dayPeriodColor].

A [WidgetStateColor] can be created in one of the following ways: 1. Create a subclass of [WidgetStateColor] and implement the abstract `resolve` method. 2. Use [WidgetStateColor.resolveWith] and pass in a callback that will be used to resolve the color in the given states. 3. Use [WidgetStateColor.fromMap] to assign a value using a [WidgetStateMap].

{@tool snippet}

This example defines a [WidgetStateColor] with a const constructor.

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

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### fromMap

```dart
const WidgetStateColor.fromMap(WidgetStateMap<Color> map)
```

Creates a [WidgetStateColor] from a [WidgetStateMap<Color>].

{@macro flutter.widgets.WidgetStateProperty.fromMap}
It should only be used with widgets that document support for [WidgetStateColor] (throws an error if used as a normal [Color]).

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
WidgetStateColor.resolveWith(WidgetPropertyResolver<Color> callback)
```

Creates a [WidgetStateColor] from a [WidgetPropertyResolver<Color>] callback function.

If used as a regular color, the color resolved in the default state (the empty set of states) will be used.

The given callback parameter must return a non-null color in the default state.

## 静态属性

### transparent
A constant whose value is transparent for all states.

## 实例方法

### resolve

```dart
Color resolve(Set<WidgetState> states)
```

override
Returns a [Color] that's to be used when a component is in the specified state.

