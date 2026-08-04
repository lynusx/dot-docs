---
title: FormState
slug: FormState-class
---

State associated with a [Form] widget.

A [FormState] object can be used to [save], [reset], and [validate] every [FormField] that is a descendant of the associated [Form].

Typically obtained via [Form.of].

## 实例属性

### fields
no setter
The [FormFieldState] objects that are currently registered with this [Form].

## 实例方法

### clearError

```dart
void clearError()
```

Clears the validation errors for all [FormField]s in this [Form] without resetting their values.

See also:

- [FormFieldState.clearError], which clears the error for a single form field.

### reset

```dart
void reset()
```

Resets every [FormField] that is a descendant of this [Form] back to its [FormField.initialValue].

The [Form.onChanged] callback will be called.

If the form's [Form.autovalidateMode] property is [AutovalidateMode.always], the fields will all be revalidated after being reset.

### save

```dart
void save()
```

Saves every [FormField] that is a descendant of this [Form].

### validate

```dart
bool validate()
```

Validates every [FormField] that is a descendant of this [Form], and returns true if there are no errors.

The form will rebuild to report the results.

See also:
- [validateGranularly], which also validates descendant [FormField]s, but instead returns a [Set] of fields with errors.

### validateGranularly

```dart
Set<FormFieldState<Object?>> validateGranularly()
```

Validates every [FormField] that is a descendant of this [Form], and returns a [Set] of [FormFieldState] of the invalid field(s) only, if any.

This method can be useful to highlight field(s) with errors.

The form will rebuild to report the results.

See also:
- [validate], which also validates descendant [FormField]s, and return true if there are no errors.

