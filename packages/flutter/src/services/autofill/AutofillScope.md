---
title: AutofillScope
slug: AutofillScope-class
---

An ordered group within which [AutofillClient]s are logically connected.

{@template flutter.services.AutofillScope}
[AutofillClient]s within the same [AutofillScope] are isolated from other input fields during autofill. That is, when an autofillable [TextInputClient] gains focus, only the [AutofillClient]s within the same [AutofillScope] will be visible to the autofill service, in the same order as they appear in [AutofillScope.autofillClients].

[AutofillScope] also allows [TextInput] to redirect autofill values from the platform to the [AutofillClient] with the given identifier, by calling [AutofillScope.getAutofillClient].

An [AutofillClient] that's not tied to any [AutofillScope] will only participate in autofill if the autofill is directly triggered by its own [TextInputClient].
{@endtemplate}

## 实例属性

### autofillClients
no setter
The collection of [AutofillClient]s currently tied to this [AutofillScope].

Every [AutofillClient] in this list must have autofill enabled (i.e. its [AutofillClient.textInputConfiguration] must have a non-null [AutofillConfiguration].)

## 实例方法

### attach

```dart
TextInputConnection attach(
  TextInputClient trigger,
  TextInputConfiguration configuration,
)
```

Allows a [TextInputClient] to attach to this scope. This method should be called in lieu of [TextInput.attach], when the [TextInputClient] wishes to participate in autofill.

### getAutofillClient

```dart
AutofillClient? getAutofillClient(String autofillId)
```

Gets the [AutofillScope] associated with the given [autofillId], in this [AutofillScope].

Returns null if there's no matching [AutofillClient].

