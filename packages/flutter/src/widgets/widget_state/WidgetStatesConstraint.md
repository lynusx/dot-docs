---
title: WidgetStatesConstraint
slug: WidgetStatesConstraint-mixin
---

This mixin allows [WidgetState] enum values to be combined using the `&`, `|`, and `~` operators.

A [Map] with [WidgetStatesConstraint] objects as keys can be used in the [WidgetStateProperty.fromMap] constructor to resolve to one of its values, based on the first key that [isSatisfiedBy] the current set of states.

{@macro flutter.widgets.WidgetStateMap}

## 实例方法

### isSatisfiedBy

```dart
bool isSatisfiedBy(Set<WidgetState> states)
```

Whether the provided [states] satisfy this object's criteria.

If the constraint is a single [WidgetState] object, it's satisfied by the set if the set contains the object.

The constraint can also be created using one or more operators, for example:

{@template flutter.widgets.WidgetStatesConstraint.isSatisfiedBy}
```dart
final WidgetStatesConstraint constraint = WidgetState.focused | WidgetState.hovered;
```

In the above case, `constraint.isSatisfiedBy(states)` is equivalent to:

```dart
states.contains(WidgetState.focused) || states.contains(WidgetState.hovered);
```
{@endtemplate}

## 操作符

### &

```dart
WidgetStatesConstraint operator &(WidgetStatesConstraint other)
```

Combines two [WidgetStatesConstraint] values using logical "and".

### |

```dart
WidgetStatesConstraint operator |(WidgetStatesConstraint other)
```

Combines two [WidgetStatesConstraint] values using logical "or".

### ~

```dart
WidgetStatesConstraint operator ~()
```

Takes a [WidgetStatesConstraint] and applies the logical "not".

