---
title: WidgetStateOutlinedBorder
slug: WidgetStateOutlinedBorder-class
---

Defines an [OutlinedBorder] whose value depends on a set of [WidgetState]s which represent the interactive state of a component.

A [WidgetStateOutlinedBorder] can be created in one of the following ways: 1. Create a subclass of [WidgetStateOutlinedBorder] and implement the abstract `resolve` method. 2. Use [WidgetStateOutlinedBorder.resolveWith] and pass in a callback that will be used to resolve the color in the given states. 3. Use [WidgetStateOutlinedBorder.fromMap] to assign a value using a [WidgetStateMap].

{@tool dartpad}
This example defines a subclass of [RoundedRectangleBorder] and an implementation of [WidgetStateOutlinedBorder], that resolves to [RoundedRectangleBorder] when its widget is selected.

** See code in examples/api/lib/widgets/widget_state/widget_state_outlined_border.0.dart **
{@end-tool}

This class should only be used for parameters which are documented to take [WidgetStateOutlinedBorder], otherwise only the default state will be used.

See also:

- [ShapeBorder] the base class for shape outlines.

## 构造函数

### new

```dart
const WidgetStateOutlinedBorder()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### fromMap

```dart
const WidgetStateOutlinedBorder.fromMap(WidgetStateMap<OutlinedBorder?> map)
```

Creates a [WidgetStateOutlinedBorder] from a [WidgetStateMap].

{@macro flutter.widgets.WidgetStateProperty.fromMap}
It should only be used with widgets that support [WidgetStateOutlinedBorder], such as [ChipThemeData.shape] (throws an error if used as a regular [OutlinedBorder]).

Resolves to `null` if no keys match, deferring to the default value of the widget or theme.

### resolveWith

```dart
const WidgetStateOutlinedBorder.resolveWith(
  WidgetPropertyResolver<OutlinedBorder?> callback,
)
```

Creates a [WidgetStateOutlinedBorder] using a [WidgetPropertyResolver] callback.

This constructor should only be used with widgets that support [WidgetStateOutlinedBorder], such as [ChipThemeData.shape] (if used as a regular [OutlinedBorder], it acts the same as an empty `RoundedRectangleBorder()` constructor).

## 实例方法

### resolve

```dart
OutlinedBorder? resolve(Set<WidgetState> states)
```

override
Returns an [OutlinedBorder] that's to be used when a component is in the specified state. Return null to defer to the default value of the widget or theme.

