---
title: ExpansibleController
slug: ExpansibleController-class
---

A controller for managing the expansion state of an [Expansible].

This class is a [ChangeNotifier] that notifies its listeners if the value of [isExpanded] changes.

This controller provides methods to programmatically expand or collapse the widget, and it allows external components to query the current expansion state.

The controller's [expand] and [collapse] methods cause the [Expansible] to rebuild, so they may not be called from a build method.

Remember to [dispose] of the [ExpansibleController] when it is no longer needed. This will ensure all resources used by the object are discarded.

## 构造函数

### new

```dart
ExpansibleController()
```

Creates a controller to be used with [Expansible.controller].

## 静态方法

### maybeOf

```dart
ExpansibleController? maybeOf(BuildContext context)
```

Finds the [Expansible] from the closest instance of this class that encloses the given context and returns its [ExpansibleController].

If no [Expansible] encloses the given context then return null. To throw an exception instead, use [of] instead of this function.

See also:

- [of], a similar function to this one that throws if no [Expansible] encloses the given context.

### of

```dart
ExpansibleController of(BuildContext context)
```

Finds the [ExpansibleController] for the closest [Expansible] instance that encloses the given context.

If no [Expansible] encloses the given context, calling this method will cause an assert in debug mode, and throw an exception in release mode.

To return null if there is no [Expansible] use [maybeOf] instead.

Typical usage of the [ExpansibleController.of] function is to call it from within the `build` method of a descendant of an [Expansible].

## 实例属性

### isExpanded
no setter
Whether the expansible widget built with this controller is in expanded state.

This property doesn't take the animation into account. It reports `true` even if the expansion animation is not completed.

To be notified when this property changes, add a listener to the controller using [ExpansibleController.addListener].

See also:

- [expand], which expands the expansible widget.
- [collapse], which collapses the expansible widget.

## 实例方法

### collapse

```dart
void collapse()
```

Collapses the [Expansible] that was built with this controller.

If the widget is already in the collapsed state (see [isExpanded]), calling this method has no effect.

Calling this method may cause the [Expansible] to rebuild, so it may not be called from a build method.

Calling this method will notify registered listeners of this controller that the expansion state has changed.

See also:

- [expand], which expands the [Expansible].
- [isExpanded] to check whether the [Expansible] is expanded.

### expand

```dart
void expand()
```

Expands the [Expansible] that was built with this controller.

If the widget is already in the expanded state (see [isExpanded]), calling this method has no effect.

Calling this method may cause the [Expansible] to rebuild, so it may not be called from a build method.

Calling this method will notify registered listeners of this controller that the expansion state has changed.

See also:

- [collapse], which collapses the expansible widget.
- [isExpanded] to check whether the expansible widget is expanded.

### toggle

```dart
void toggle()
```

Convenience method for toggling the current [isExpanded] status.

Calling this method may cause the [Expansible] to rebuild, so it may not be called from a build method.

Calling this method will notify registered listeners of this controller that the expansion state has changed.

See also:

- [expand], which expands the [Expansible].
- [collapse], which collapses the [Expansible].
- [isExpanded] to check whether the [Expansible] is expanded.

