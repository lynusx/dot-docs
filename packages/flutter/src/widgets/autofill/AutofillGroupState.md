---
title: AutofillGroupState
slug: AutofillGroupState-class
---

State associated with an [AutofillGroup] widget.

{@template flutter.widgets.AutofillGroupState}
An [AutofillGroupState] can be used to register an [AutofillClient] when it enters this [AutofillGroup] (for example, when an [EditableText] is mounted or reparented onto the [AutofillGroup]'s subtree), and unregister an [AutofillClient] when it exits (for example, when an [EditableText] gets unmounted or reparented out of the [AutofillGroup]'s subtree).

The [AutofillGroupState] class also provides an [AutofillGroupState.attach] method that can be called by [TextInputClient]s that support autofill, instead of [TextInput.attach], to create a [TextInputConnection] to interact with the platform's text input system.
{@endtemplate}

Typically obtained using [AutofillGroup.of].

## 实例方法

### register

```dart
void register(AutofillClient client)
```

Adds the [AutofillClient] to this [AutofillGroup].

Typically, this is called by [TextInputClient]s that support autofill (for example, [EditableTextState]) in [State.didChangeDependencies], when the input field should be registered to a new [AutofillGroup].

See also:

- [EditableTextState.didChangeDependencies], where this method is called to update the current [AutofillScope] when needed.

### unregister

```dart
void unregister(String autofillId)
```

Removes an [AutofillClient] with the given `autofillId` from this [AutofillGroup].

Typically, this should be called by a text field when it's being disposed, or before it's registered with a different [AutofillGroup].

See also:

- [EditableTextState.didChangeDependencies], where this method is called to unregister from the previous [AutofillScope].
- [EditableTextState.dispose], where this method is called to unregister from the current [AutofillScope] when the widget is about to be removed from the tree.

