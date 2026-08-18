---
title: SimpleDialog
slug: SimpleDialog-class
---

A simple Material Design dialog.

A simple dialog offers the user a choice between several options. A simple dialog has an optional title that is displayed above the choices.

Choices are normally represented using [SimpleDialogOption] widgets. If other widgets are used, see [contentPadding] for notes regarding the conventions for obtaining the spacing expected by Material Design.

For dialogs that inform the user about a situation, consider using an [AlertDialog].

Typically passed as the child widget to [showDialog], which displays the dialog.

{@animation 350 622 https://flutter.github.io/assets-for-api-docs/assets/material/simple_dialog.mp4}

{@tool snippet}

In this example, the user is asked to select between two options. These options are represented as an enum. The [showDialog] method here returns a [Future] that completes to a value of that enum. If the user cancels the dialog (e.g. by hitting the back button on Android, or tapping on the mask behind the dialog) then the future completes with the null value.

The return value in this example is used as the index for a switch statement. One advantage of using an enum as the return value and then using that to drive a switch statement is that the analyzer will flag any switch statement that doesn't mention every value in the enum.

```dart
Future<void> _askedToLead() async {
  switch (await showDialog<Department>(
    context: context,
    builder: (BuildContext context) {
      return SimpleDialog(
        title: const Text('Select assignment'),
        children: <Widget>[
          SimpleDialogOption(
            onPressed: () { Navigator.pop(context, Department.treasury); },
            child: const Text('Treasury department'),
          ),
          SimpleDialogOption(
            onPressed: () { Navigator.pop(context, Department.state); },
            child: const Text('State department'),
          ),
        ],
      );
    }
  )) {
    case Department.treasury:
      // Let's go.
      // ...
    break;
    case Department.state:
      // ...
    break;
    case null:
      // dialog dismissed
    break;
  }
}
```

{@end-tool}

See also:

- [SimpleDialogOption], which are options used in this type of dialog.
- [AlertDialog], for dialogs that have a row of buttons below the body.
- [Dialog], on which [SimpleDialog] and [AlertDialog] are based.
- [showDialog], which actually displays the dialog and returns its result.
- <https://material.io/design/components/dialogs.html#simple-dialog>

## 构造函数

### new

```dart
const SimpleDialog({
  Key? key,
  Widget? title,
  EdgeInsetsGeometry titlePadding = const EdgeInsets.fromLTRB(
    24.0,
    24.0,
    24.0,
    0.0,
  ),
  TextStyle? titleTextStyle,
  List<Widget>? children,
  EdgeInsetsGeometry contentPadding = const EdgeInsets.fromLTRB(
    0.0,
    12.0,
    0.0,
    16.0,
  ),
  TextStyle? contentTextStyle,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  String? semanticLabel,
  EdgeInsets? insetPadding,
  Clip? clipBehavior,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  BoxConstraints? constraints,
})
```

Creates a simple dialog.

Typically used in conjunction with [showDialog].

## 实例属性

### alignment

{@macro flutter.material.dialog.shape}

### backgroundColor

{@macro flutter.material.dialog.backgroundColor}

### children

The (optional) content of the dialog is displayed in a [SingleChildScrollView] underneath the title.

Typically a list of [SimpleDialogOption]s.

### clipBehavior

{@macro flutter.material.dialog.clipBehavior}

### constraints

{@macro flutter.material.dialog.constraints}

### contentPadding

Padding around the content.

By default, this is 12 pixels on the top and 16 pixels on the bottom. This is intended to be combined with children that have 24 pixels of padding on the left and right, and 8 pixels of padding on the top and bottom, so that the content ends up being indented 20 pixels from the title, 24 pixels from the bottom, and 24 pixels from the sides.

The [SimpleDialogOption] widget uses such padding.

If there is no [title], the [contentPadding] should be adjusted so that the top padding ends up being 24 pixels.

### contentTextStyle

Style for the text in the [children] of this [SimpleDialog].

If null, [DialogThemeData.contentTextStyle] is used. If that is also null, defaults to [TextTheme.titleMedium] for Material 2, or [TextTheme.bodyMedium] for Material 3.

### elevation

{@macro flutter.material.dialog.elevation}

### insetPadding

{@macro flutter.material.dialog.insetPadding}

### semanticLabel

The semantic label of the dialog used by accessibility frameworks to announce screen transitions when the dialog is opened and closed.

If this label is not provided, a semantic label will be inferred from the [title] if it is not null. If there is no title, the label will be taken from [MaterialLocalizations.dialogLabel].

See also:

- [SemanticsConfiguration.namesRoute], for a description of how this value is used.

### shadowColor

{@macro flutter.material.dialog.shadowColor}

### shape

{@macro flutter.material.dialog.shape}

### surfaceTintColor

{@macro flutter.material.dialog.surfaceTintColor}

### title

The (optional) title of the dialog is displayed in a large font at the top of the dialog.

Typically a [Text] widget.

### titlePadding

Padding around the title.

If there is no title, no padding will be provided.

By default, this provides the recommend Material Design padding of 24 pixels around the left, top, and right edges of the title.

See [contentPadding] for the conventions regarding padding between the [title] and the [children].

### titleTextStyle

Style for the text in the [title] of this [SimpleDialog].

If null, [DialogThemeData.titleTextStyle] is used. If that's null, defaults to [TextTheme.titleLarge] of [ThemeData.textTheme].
