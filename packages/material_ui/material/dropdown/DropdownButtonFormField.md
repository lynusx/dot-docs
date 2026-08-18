---
title: DropdownButtonFormField
slug: DropdownButtonFormField-class
---

A [FormField] that contains a [DropdownButton].

This is a convenience widget that wraps a [DropdownButton] widget in a [FormField].

A [Form] ancestor is not required. The [Form] allows one to save, reset, or validate multiple fields at once. To use without a [Form], pass a [GlobalKey] to the constructor and use [GlobalKey.currentState] to save or reset the form field.

The `value` parameter maps to [FormField.initialValue].

See also:

- [DropdownButton], which is the underlying text field without the [Form] integration.

## 构造函数

### new

```dart
DropdownButtonFormField({
  Key? key,
  required List<DropdownMenuItem<T>>? items,
  DropdownButtonBuilder? selectedItemBuilder,
  @Deprecated(
    'Use initialValue instead. '
    'This will set the initial value for the form field. '
    'This feature was deprecated after v3.33.0-1.0.pre.',
  )
  T? value,
  T? initialValue,
  Widget? hint,
  Widget? disabledHint,
  required ValueChanged<T?>? onChanged,
  VoidCallback? onTap,
  int elevation = 8,
  TextStyle? style,
  Widget? icon,
  Color? iconDisabledColor,
  Color? iconEnabledColor,
  double iconSize = 24.0,
  bool isDense = true,
  bool isExpanded = false,
  double? itemHeight,
  Color? focusColor,
  FocusNode? focusNode,
  bool autofocus = false,
  Color? dropdownColor,
  InputDecoration? decoration,
  FormFieldSetter<T>? onSaved,
  FormFieldValidator<T>? validator,
  FormFieldErrorBuilder? errorBuilder,
  String? forceErrorText,
  AutovalidateMode? autovalidateMode,
  double? menuMaxHeight,
  bool? enableFeedback,
  AlignmentGeometry alignment = AlignmentDirectional.centerStart,
  BorderRadius? borderRadius,
  EdgeInsetsGeometry? padding,
  bool barrierDismissible = true,
  MouseCursor? mouseCursor,
  MouseCursor? dropdownMenuItemMouseCursor,
})
```

Creates a [DropdownButton] widget that is a [FormField], wrapped in an [InputDecorator].

For a description of the `onSaved`, `validator`, or `autovalidateMode` parameters, see [FormField]. For the rest (other than [decoration]), see [DropdownButton].

## 实例属性

### barrierDismissible

Determines whether tapping outside the dropdown will close it.

Defaults to `true`.

### decoration

The decoration to show around the dropdown button form field.

By default, draws a horizontal line under the dropdown button field but can be configured to show an icon, label, hint text, and error text.

If not specified, an [InputDecorator] with the `focusColor` set to the supplied `focusColor` (if any) will be used.

### dropdownMenuItemMouseCursor

The cursor for a mouse pointer when it enters or is hovering over the this button's [DropdownMenuItem]s.

{@macro flutter.material.InkWell.mouseCursor}

If this property is null, [WidgetStateMouseCursor.adaptiveClickable] will be used.

### mouseCursor

The cursor for a mouse pointer when it enters or is hovering over the dropdown button and its [DropdownMenuItem]s.

{@macro flutter.material.InkWell.mouseCursor}

If this property is null, [WidgetStateMouseCursor.adaptiveClickable] will be used.

### onChanged

{@macro flutter.material.dropdownButton.onChanged}

This callback is invoked after the parent [Form]'s [Form.onChanged] callback. The field's updated value is available in the [Form.onChanged] callback via [FormFieldState.value].
