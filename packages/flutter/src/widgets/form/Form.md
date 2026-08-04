---
title: Form
slug: Form-class
---

An optional container for grouping together multiple form field widgets (e.g. [TextField] widgets).

Each individual form field should be wrapped in a [FormField] widget, with the [Form] widget as a common ancestor of all of those. Call methods on [FormState] to save, reset, or validate each [FormField] that is a descendant of this [Form]. To obtain the [FormState], you may use [Form.of] with a context whose ancestor is the [Form], or pass a [GlobalKey] to the [Form] constructor and call [GlobalKey.currentState].

{@tool dartpad}
This example shows a [Form] with one [TextFormField] to enter an email address and an [ElevatedButton] to submit the form. A [GlobalKey] is used here to identify the [Form] and validate input.

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/form.png)

** See code in examples/api/lib/widgets/form/form.0.dart **
{@end-tool}

See also:

- [GlobalKey], a key that is unique across the entire app.
- [FormField], a single form field widget that maintains the current state.
- [TextFormField], a convenience widget that wraps a [TextField] widget in a [FormField].

## 构造函数

### new

```dart
const Form({
  Key? key,
  required Widget child,
  bool? canPop,
  PopInvokedCallback? onPopInvoked,
  PopInvokedWithResultCallback<Object?>? onPopInvokedWithResult,
  WillPopCallback? onWillPop,
  VoidCallback? onChanged,
  AutovalidateMode? autovalidateMode,
})
```

Creates a container for form fields.

## 静态方法

### maybeOf

```dart
FormState? maybeOf(BuildContext context)
```

Returns the [FormState] of the closest [Form] widget which encloses the given context, or null if none is found.

Typical usage is as follows:

```dart
FormState? form = Form.maybeOf(context);
form?.save();
```

Calling this method will create a dependency on the closest [Form] in the [context], if there is one.

See also:

- [Form.of], which is similar to this method, but asserts if no [Form] ancestor is found.

### of

```dart
FormState of(BuildContext context)
```

Returns the [FormState] of the closest [Form] widget which encloses the given context.

Typical usage is as follows:

```dart
FormState form = Form.of(context);
form.save();
```

If no [Form] ancestor is found, this will assert in debug mode, and throw an exception in release mode.

Calling this method will create a dependency on the closest [Form] in the [context].

See also:

- [Form.maybeOf], which is similar to this method, but returns null if no [Form] ancestor is found.

## 实例属性

### autovalidateMode
Used to enable/disable form fields auto validation and update their error text.

{@macro flutter.widgets.FormField.autovalidateMode}

### canPop
{@macro flutter.widgets.PopScope.canPop}

{@tool dartpad}
This sample demonstrates how to use this parameter to show a confirmation dialog when a navigation pop would cause form data to be lost.

** See code in examples/api/lib/widgets/form/form.1.dart **
{@end-tool}

See also:

- [onPopInvokedWithResult], which also comes from [PopScope] and is often used in conjunction with this parameter.
- [PopScope.canPop], which is what [Form] delegates to internally.

### child
The widget below this widget in the tree.

This is the root of the widget hierarchy that contains this form.

{@macro flutter.widgets.ProxyWidget.child}

### onChanged
Called when one of the form fields changes.

In addition to this callback being invoked, all the form fields themselves will rebuild.

### onPopInvoked
{@macro flutter.widgets.navigator.onPopInvokedWithResult}

### onPopInvokedWithResult
{@macro flutter.widgets.navigator.onPopInvokedWithResult}

{@tool dartpad}
This sample demonstrates how to use this parameter to show a confirmation dialog when a navigation pop would cause form data to be lost.

** See code in examples/api/lib/widgets/form/form.1.dart **
{@end-tool}

See also:

- [canPop], which also comes from [PopScope] and is often used in conjunction with this parameter.
- [PopScope.onPopInvokedWithResult], which is what [Form] delegates to internally.

### onWillPop
Enables the form to veto attempts by the user to dismiss the [ModalRoute] that contains the form.

If the callback returns a Future that resolves to false, the form's route will not be popped.

See also:

- [WillPopScope], another widget that provides a way to intercept the back button.

