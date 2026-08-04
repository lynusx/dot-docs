---
title: AutofillGroup
slug: AutofillGroup-class
---

An [AutofillScope] widget that groups [AutofillClient]s together.

[AutofillClient]s that share the same closest [AutofillGroup] ancestor must be built together, and they will be autofilled together.

{@macro flutter.services.AutofillScope}

The [AutofillGroup] widget only knows about [AutofillClient]s registered to it using the [AutofillGroupState.register] API. Typically, [AutofillGroup] will not pick up [AutofillClient]s that are not mounted, for example, an [AutofillClient] within a [Scrollable] that has never been scrolled into the viewport. To workaround this problem, ensure clients in the same [AutofillGroup] are built together.

The topmost [AutofillGroup] widgets (the ones that are closest to the root widget) can be used to clean up the current autofill context when the current autofill context is no longer relevant.

{@macro flutter.services.TextInput.finishAutofillContext}

By default, [onDisposeAction] is set to [AutofillContextAction.commit], in which case when any of the topmost [AutofillGroup]s is being disposed, the platform will be informed to save the user input from the current autofill context, then the current autofill context will be destroyed, to free resources. You can, for example, wrap a route that contains a [Form] full of autofillable input fields in an [AutofillGroup], so the user input of the [Form] can be saved for future autofill by the platform.

{@tool dartpad}
An example form with autofillable fields grouped into different [AutofillGroup]s.

** See code in examples/api/lib/widgets/autofill/autofill_group.0.dart **
{@end-tool}

See also:

- [AutofillContextAction], an enum that contains predefined autofill context clean up actions to be run when a topmost [AutofillGroup] is disposed.

## 构造函数

### new

```dart
const AutofillGroup({
  Key? key,
  required Widget child,
  AutofillContextAction onDisposeAction = AutofillContextAction.commit,
})
```

Creates a scope for autofillable input fields.

## 静态方法

### maybeOf

```dart
AutofillGroupState? maybeOf(BuildContext context)
```

Returns the [AutofillGroupState] of the closest [AutofillGroup] widget which encloses the given context, or null if one cannot be found.

Calling this method will create a dependency on the closest [AutofillGroup] in the [context], if there is one.

{@macro flutter.widgets.AutofillGroupState}

See also:

- [AutofillGroup.of], which is similar to this method, but asserts if an [AutofillGroup] cannot be found.
- [EditableTextState], where this method is used to retrieve the closest [AutofillGroupState].

### of

```dart
AutofillGroupState of(BuildContext context)
```

Returns the [AutofillGroupState] of the closest [AutofillGroup] widget which encloses the given context.

If no instance is found, this method will assert in debug mode and throw an exception in release mode.

Calling this method will create a dependency on the closest [AutofillGroup] in the [context].

{@macro flutter.widgets.AutofillGroupState}

See also:

- [AutofillGroup.maybeOf], which is similar to this method, but returns null if an [AutofillGroup] cannot be found.
- [EditableTextState], where this method is used to retrieve the closest [AutofillGroupState].

## 实例属性

### child
{@macro flutter.widgets.ProxyWidget.child}

### onDisposeAction
The [AutofillContextAction] to be run when this [AutofillGroup] is the topmost [AutofillGroup] and it's being disposed, in order to clean up the current autofill context.

{@macro flutter.services.TextInput.finishAutofillContext}

Defaults to [AutofillContextAction.commit], which prompts the platform to save the user input and destroy the current autofill context.

