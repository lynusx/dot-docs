---
title: WidgetStateTextStyle
slug: WidgetStateTextStyle-class
---

Defines a [TextStyle] that is also a [WidgetStateProperty].

This class exists to enable widgets with [TextStyle] valued properties to also accept [WidgetStateProperty<TextStyle>] values. A widget state text style property represents a text style which depends on a widget's "interactive state". This state is represented as a [Set] of [WidgetState]s, like [WidgetState.pressed], [WidgetState.focused] and [WidgetState.hovered].

[WidgetStateTextStyle] should only be used with widgets that document their support, like [InputDecoration.labelStyle].

A [WidgetStateTextStyle] can be created in one of the following ways: 1. Create a subclass of [WidgetStateTextStyle] and implement the abstract `resolve` method. 2. Use [WidgetStateTextStyle.resolveWith] and pass in a callback that will be used to resolve the text style in the given states. 3. Use [WidgetStateTextStyle.fromMap] to assign a style using a [WidgetStateMap].

## 构造函数

### new

```dart
const WidgetStateTextStyle()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### fromMap

```dart
const WidgetStateTextStyle.fromMap(WidgetStateMap<TextStyle> map)
```

Creates a [WidgetStateTextStyle] from a [WidgetStateMap].

{@macro flutter.widgets.WidgetStateProperty.fromMap}
It should only be used with widgets that document support for [WidgetStateTextStyle] objects (throws an error if used as a regular [TextStyle]).

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
const WidgetStateTextStyle.resolveWith(
  WidgetPropertyResolver<TextStyle> callback,
)
```

Creates a [WidgetStateTextStyle] from a [WidgetPropertyResolver<TextStyle>] callback function.

Behaves like an empty `TextStyle()` constructor if used as a regular [TextStyle].

The given callback parameter must return a non-null text style in the default state.

## 实例方法

### resolve

```dart
TextStyle resolve(Set<WidgetState> states)
```

override
Returns a [TextStyle] that's to be used when a component is in the specified state.

