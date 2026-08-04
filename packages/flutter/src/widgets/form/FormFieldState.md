---
title: FormFieldState
slug: FormFieldState-class
---

The current state of a [FormField]. Passed to the [FormFieldBuilder] method for use in constructing the form field's widget.

## 实例属性

### errorText
no setter
The current validation error returned by the [FormField.validator] callback, or the manually provided error message using the [FormField.forceErrorText] property.

This property is automatically updated when [validate] is called and the [FormField.validator] callback is invoked, or If [FormField.forceErrorText] is set directly to a non-null value.

### hasError
no setter
True if this field has any validation errors.

### hasInteractedByUser
no setter
Returns true if the user has modified the value of this field.

This only updates to true once [didChange] has been called and resets to false when [reset] is called.

### isValid
no setter
True if the current value is valid.

This will not set [errorText] or [hasError] and it will not update error display.

See also:

- [validate], which may update [errorText] and [hasError].

- [FormField.forceErrorText], which also may update [errorText] and [hasError].

### value
no setter
The current value of the form field.

## 实例方法

### clearError

```dart
void clearError()
```

Clears any visible validation error for this field without resetting the field's value.

This sets [errorText] to null and [hasInteractedByUser] to false.

If [AutovalidateMode.always] is used, the error may reappear immediately because the field will trigger a new validation cycle during the next build. See also:

- [FormState.clearError], which clears errors across all fields in the form.

### didChange

```dart
void didChange(T? value)
```

Updates this field's state to the new value. Useful for responding to child widget changes, e.g. [Slider]'s [Slider.onChanged] argument.

Triggers the [Form.onChanged] callback and, if [Form.autovalidateMode] is [AutovalidateMode.always] or [AutovalidateMode.onUserInteraction], revalidates all the fields of the form.

### reset

```dart
void reset()
```

Resets the field to its initial value.

### save

```dart
void save()
```

Calls the [FormField]'s onSaved method with the current value.

### setValue

```dart
void setValue(T? value)
```

Sets the value associated with this form field.

This method should only be called by subclasses that need to update the form field value due to state changes identified during the widget build phase, when calling `setState` is prohibited. In all other cases, the value should be set by a call to [didChange], which ensures that `setState` is called.

### validate

```dart
bool validate()
```

Calls [FormField.validator] to set the [errorText] only if [FormField.forceErrorText] is null. When [FormField.forceErrorText] is not null, [FormField.validator] will not be called.

Returns true if there were no errors. See also:

- [isValid], which passively gets the validity without setting [errorText] or [hasError].

