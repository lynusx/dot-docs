---
title: WidgetStateBorderSide
slug: WidgetStateBorderSide-class
---

Defines a [BorderSide] whose value depends on a set of [WidgetState]s which represent the interactive state of a component.

This class enables existing widget implementations with [BorderSide] properties to be extended to also effectively support `WidgetStateProperty<BorderSide>` property values. It should only be used for parameters that document support for [WidgetStateBorderSide] objects.

A [WidgetStateBorderSide] can be created in one of the following ways: 1. Create a subclass of [WidgetStateBorderSide] and implement the abstract `resolve` method. 2. Use [WidgetStateBorderSide.resolveWith] and pass in a callback that will be used to resolve the color in the given states. 3. Use [WidgetStateBorderSide.fromMap] to assign a value using a [WidgetStateMap].

{@tool dartpad}
This example defines a [WidgetStateBorderSide] which resolves to different border colors depending on how the user interacts with it.

** See code in examples/api/lib/widgets/widget_state/widget_state_border_side.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const WidgetStateBorderSide()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### fromMap

```dart
const WidgetStateBorderSide.fromMap(WidgetStateMap<BorderSide?> map)
```

Creates a [WidgetStateBorderSide] from a [WidgetStateMap].

{@macro flutter.widgets.WidgetStateProperty.fromMap}
It should only be used with widgets that document support for [WidgetStateBorderSide] objects (throws an error if used as a regular [BorderSide].)

Example:

```dart
const Chip(
  label: Text('Transceiver'),
  side: WidgetStateBorderSide.fromMap(<WidgetStatesConstraint, BorderSide?>{
    WidgetState.selected: BorderSide(color: Colors.red),
    // returns null if not selected, deferring to default theme/widget value.
  }),
),
```

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
const WidgetStateBorderSide.resolveWith(
  WidgetPropertyResolver<BorderSide?> callback,
)
```

Creates a [WidgetStateBorderSide] from a [WidgetPropertyResolver<BorderSide?>] callback function.

If used as a regular [BorderSide], its behavior matches an empty `BorderSide()` constructor.

Usage:

```dart
ChipTheme(
  data: Theme.of(context).chipTheme.copyWith(
    side: WidgetStateBorderSide.resolveWith((Set<WidgetState> states) {
      if (states.contains(WidgetState.selected)) {
        return const BorderSide(color: Colors.red);
      }
      return null;  // Defer to default value on the theme or widget.
    }),
  ),
  child: const Chip(
    label: Text('Transceiver'),
  ),
),
```

Alternatively:

```dart
Chip(
  label: const Text('Transceiver'),
  side: WidgetStateBorderSide.resolveWith((Set<WidgetState> states) {
    if (states.contains(WidgetState.selected)) {
      return const BorderSide(color: Colors.red);
    }
    return null;  // Defer to default value on the theme or widget.
  }),
),
```

## 静态方法

### lerp

```dart
WidgetStateProperty<BorderSide?>? lerp(
  WidgetStateProperty<BorderSide?>? a,
  WidgetStateProperty<BorderSide?>? b,
  double t,
)
```

Linearly interpolate between two [WidgetStateProperty]s of [BorderSide].

## 实例方法

### resolve

```dart
BorderSide? resolve(Set<WidgetState> states)
```

override
Returns a [BorderSide] that's to be used when a Widget is in the specified state. Return null to defer to the default value of the widget or theme.

