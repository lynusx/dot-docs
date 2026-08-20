---
title: ScaffoldMessenger
slug: ScaffoldMessenger-class
---

Manages [SnackBar]s and [MaterialBanner]s for descendant [Scaffold]s.

Learn more about [ScaffoldMessenger] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=lytQi-slT5Y).

This class provides APIs for showing snack bars and material banners at the bottom and top of the screen, respectively.

To display one of these notifications, obtain the [ScaffoldMessengerState] for the current [BuildContext] via [ScaffoldMessenger.of] and use the [ScaffoldMessengerState.showSnackBar] or the [ScaffoldMessengerState.showMaterialBanner] functions.

When the [ScaffoldMessenger] has nested [Scaffold] descendants, the ScaffoldMessenger will only present the notification to the root Scaffold of the subtree of Scaffolds. In order to show notifications for the inner, nested Scaffolds, set a new scope by instantiating a new ScaffoldMessenger in between the levels of nesting.

<callout-box>

Here is an example of showing a [SnackBar] when the user presses a button.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger.0.dart#body}

</callout-box>

See also:

- [SnackBar], which is a temporary notification typically shown near the bottom of the app using the [ScaffoldMessengerState.showSnackBar] method.
- [MaterialBanner], which is a temporary notification typically shown at the top of the app using the [ScaffoldMessengerState.showMaterialBanner] method.
- [debugCheckHasScaffoldMessenger], which asserts that the given context has a [ScaffoldMessenger] ancestor.
- Cookbook: [Display a SnackBar](https://docs.flutter.dev/cookbook/design/snackbars)

## 构造函数

### new

```dart
const ScaffoldMessenger({super.key, required Widget child})
```

Creates a widget that manages [SnackBar]s for [Scaffold] descendants.

## 静态方法

### maybeOf

```dart
ScaffoldMessengerState? maybeOf(BuildContext context)
```

The state from the closest instance of this class that encloses the given context, if any.

Will return null if a [ScaffoldMessenger] is not found in the given context.

See also:

- [of], which is a similar function, except that it will throw an exception if a [ScaffoldMessenger] is not found in the given context.

### of

```dart
ScaffoldMessengerState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

<callout-box>

Typical usage of the [ScaffoldMessenger.of] function is to call it in response to a user gesture or an application state change.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger.of.0.dart#body}

</callout-box>

A less elegant but more expedient solution is to assign a [GlobalKey] to the [ScaffoldMessenger], then use the `key.currentState` property to obtain the [ScaffoldMessengerState] rather than using the [ScaffoldMessenger.of] function. The [MaterialApp.scaffoldMessengerKey] refers to the root ScaffoldMessenger that is provided by default.

<callout-box>

Sometimes [SnackBar]s are produced by code that doesn't have ready access to a valid [BuildContext]. One such example of this is when you show a SnackBar from a method outside of the `build` function. In these cases, you can assign a [GlobalKey] to the [ScaffoldMessenger]. This example shows a key being used to obtain the [ScaffoldMessengerState] provided by the [MaterialApp].

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_messenger.of.1.dart#body}

</callout-box>

If there is no [ScaffoldMessenger] in scope, then this will assert in debug mode, and throw an exception in release mode.

See also:

- [maybeOf], which is a similar function but will return null instead of throwing if there is no [ScaffoldMessenger] ancestor.
- [debugCheckHasScaffoldMessenger], which asserts that the given context has a [ScaffoldMessenger] ancestor.

## 实例属性

### child

The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}
