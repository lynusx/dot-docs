---
title: CupertinoTextFormFieldRow
slug: CupertinoTextFormFieldRow-class
---

Creates a [CupertinoFormRow] containing a [FormField] that wraps a [CupertinoTextField].

A [Form] ancestor is not required. The [Form] allows one to save, reset, or validate multiple fields at once. To use without a [Form], pass a [GlobalKey] to the constructor and use [GlobalKey.currentState] to save or reset the form field.

When a [controller] is specified, its [TextEditingController.text] defines the [initialValue]. If this [FormField] is part of a scrolling container that lazily constructs its children, like a [ListView] or a [CustomScrollView], then a [controller] should be specified. The controller's lifetime should be managed by a stateful widget ancestor of the scrolling container.

The [prefix] parameter is displayed at the start of the row. Standard iOS guidelines encourage passing a [Text] widget to [prefix] to detail the nature of the input.

The [padding] parameter is used to pad the contents of the row. It is directly passed to [CupertinoFormRow]. If the [padding] parameter is null, [CupertinoFormRow] constructs its own default padding (which is the standard form row padding in iOS.) If no edge insets are intended, explicitly pass [EdgeInsets.zero] to [padding].

If a [controller] is not specified, [initialValue] can be used to give the automatically generated controller an initial value.

Consider calling [TextEditingController.dispose] of the [controller], if one is specified, when it is no longer needed. This will ensure we discard any resources used by the object.

For documentation about the various parameters, see the [CupertinoTextField] class and [CupertinoTextField.borderless], the constructor.

<callout-box>

Creates a [CupertinoTextFormFieldRow] with a leading text and validator function.

If the user enters valid text, the CupertinoTextField appears normally without any warnings to the user.

If the user enters invalid text, the error message returned from the validator function is displayed in dark red underneath the input.

```dart
CupertinoTextFormFieldRow(
  prefix: const Text('Username'),
  onSaved: (String? value) {
    // This optional block of code can be used to run
    // code when the user saves the form.
  },
  validator: (String? value) {
    return (value != null && value.contains('@')) ? 'Do not use the @ char.' : null;
  },
)
```

</callout-box>

<callout-box>

This example shows how to move the focus to the next field when the user presses the SPACE key.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/text_form_field_row/cupertino_text_form_field_row.1.dart#body}

</callout-box>

## 构造函数

### new

```dart
CupertinoTextFormFieldRow({
  super.key,
  Widget? prefix,
  EdgeInsetsGeometry? padding,
  TextEditingController? controller,
  String? initialValue,
  FocusNode? focusNode,
  BoxDecoration? decoration,
  TextInputType? keyboardType,
  TextCapitalization textCapitalization = TextCapitalization.none,
  TextInputAction? textInputAction,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextDirection? textDirection,
  TextAlign textAlign = TextAlign.start,
  TextAlignVertical? textAlignVertical,
  bool autofocus = false,
  bool readOnly = false,
  @Deprecated(
    'Use `contextMenuBuilder` instead. '
    'This feature was deprecated after v3.3.0-0.5.pre.',
  )
  ToolbarOptions? toolbarOptions,
  bool? showCursor,
  String obscuringCharacter = '•',
  bool obscureText = false,
  bool autocorrect = true,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
  bool enableSuggestions = true,
  int? maxLines = 1,
  int? minLines,
  bool expands = false,
  int? maxLength,
  ValueChanged<String>? onChanged,
  GestureTapCallback? onTap,
  VoidCallback? onEditingComplete,
  ValueChanged<String>? onFieldSubmitted,
  super.onSaved,
  super.validator,
  List<TextInputFormatter>? inputFormatters,
  bool? enabled,
  double cursorWidth = 2.0,
  double? cursorHeight,
  Color? cursorColor,
  Brightness? keyboardAppearance,
  EdgeInsets scrollPadding = const EdgeInsets.all(20.0),
  bool enableInteractiveSelection = true,
  TextSelectionControls? selectionControls,
  ScrollPhysics? scrollPhysics,
  Iterable<String>? autofillHints,
  AutovalidateMode super.autovalidateMode = AutovalidateMode.disabled,
  String? placeholder,
  TextStyle? placeholderStyle = const TextStyle(
    fontWeight: FontWeight.w400,
    color: CupertinoColors.placeholderText,
  ),
  EditableTextContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  SpellCheckConfiguration? spellCheckConfiguration,
  ui.BoxHeightStyle? selectionHeightStyle,
  ui.BoxWidthStyle? selectionWidthStyle,
  super.restorationId,
})
```

Creates a [CupertinoFormRow] containing a [FormField] that wraps a [CupertinoTextField].

When a [controller] is specified, [initialValue] must be null (the default). If [controller] is null, then a [TextEditingController] will be constructed automatically and its `text` will be initialized to [initialValue] or the empty string.

The [prefix] parameter is displayed at the start of the row. Standard iOS guidelines encourage passing a [Text] widget to [prefix] to detail the nature of the input.

The [padding] parameter is used to pad the contents of the row. It is directly passed to [CupertinoFormRow]. If the [padding] parameter is null, [CupertinoFormRow] constructs its own default padding (which is the standard form row padding in iOS.) If no edge insets are intended, explicitly pass [EdgeInsets.zero] to [padding].

For documentation about the various parameters, see the [CupertinoTextField] class and [CupertinoTextField.borderless], the constructor.

## 实例属性

### controller

Controls the text being edited.

If null, this widget will create its own [TextEditingController] and initialize its [TextEditingController.text] with [initialValue].

### onChanged

{@template cupertino_ui.TextFormField.onChanged}
Called when the user initiates a change to the TextField's value: when they have inserted or deleted text or reset the form.
{@endtemplate}

### padding

Content padding for the row.

The [padding] widget is passed to [CupertinoFormRow]. If the [padding] parameter is null, [CupertinoFormRow] constructs its own default padding, which is the standard form row padding in iOS.

If no edge insets are intended, explicitly pass [EdgeInsets.zero] to [padding].

### prefix

A widget that is displayed at the start of the row.

The [prefix] widget is displayed at the start of the row. Standard iOS guidelines encourage passing a [Text] widget to [prefix] to detail the nature of the input.
