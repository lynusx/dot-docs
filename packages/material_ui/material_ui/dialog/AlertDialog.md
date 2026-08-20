---
title: AlertDialog
slug: AlertDialog-class
---

A Material Design alert dialog.

An alert dialog (also known as a basic dialog) informs the user about situations that require acknowledgment. An alert dialog has an optional title and an optional list of actions. The title is displayed above the content and the actions are displayed below the content.

Learn more about [AlertDialog] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=75CsnyRXf5I).

For dialogs that offer the user a choice between several options, consider using a [SimpleDialog].

Typically passed as the child widget to [showDialog], which displays the dialog.

{@animation 350 622 https://flutter.github.io/assets-for-api-docs/assets/material/alert_dialog.mp4}

<callout-box>

This snippet shows a method in a [State] which, when called, displays a dialog box and returns a [Future] that completes when the dialog is dismissed.

```dart
Future<void> _showMyDialog() async {
  return showDialog<void>(
    context: context,
    barrierDismissible: false, // user must tap button!
    builder: (BuildContext context) {
      return AlertDialog(
        title: const Text('AlertDialog Title'),
        content: const SingleChildScrollView(
          child: ListBody(
            children: <Widget>[
              Text('This is a demo alert dialog.'),
              Text('Would you like to approve of this message?'),
            ],
          ),
        ),
        actions: <Widget>[
          TextButton(
            child: const Text('Approve'),
            onPressed: () {
              Navigator.of(context).pop();
            },
          ),
        ],
      );
    },
  );
}
```

</callout-box>

<callout-box>

This demo shows a [TextButton] which when pressed, calls [showDialog]. When called, this method displays a Material dialog above the current contents of the app and returns a [Future] that completes when the dialog is dismissed.

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/alert_dialog.0.dart#body}

</callout-box>

<callout-box>

This sample shows the creation of [AlertDialog], as described in: https://m3.material.io/components/dialogs/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/alert_dialog.1.dart#body}

</callout-box>

## Alert dialogs and scrolling

By default, alert dialogs size themselves to contain their children.

If the content is too large to fit on the screen vertically, the dialog will display the title and actions, and let the _[content]_ overflow. This is rarely desired. Consider using a scrolling widget for [content], such as [SingleChildScrollView], to avoid overflow.

Because the dialog attempts to size itself to the contents, the [content] must support reporting its intrinsic dimensions. In particular, this means that lazily-rendered widgets such as [ListView], [GridView], and [CustomScrollView], will not work in an [AlertDialog] unless they are wrapped in a widget that forces a particular size (e.g. a [SizedBox]).

For finer-grained control over the sizing of a dialog, consider using [Dialog] directly.

See also:

- [SimpleDialog], which handles the scrolling of the contents but has no [actions].
- [Dialog], on which [AlertDialog] and [SimpleDialog] are based.
- [CupertinoAlertDialog], an iOS-styled alert dialog.
- [showDialog], which actually displays the dialog and returns its result.
- <https://material.io/design/components/dialogs.html#alert-dialog>
- <https://m3.material.io/components/dialogs>

## 构造函数

### new

```dart
const AlertDialog({
  super.key,
  Widget? icon,
  EdgeInsetsGeometry? iconPadding,
  Color? iconColor,
  Widget? title,
  EdgeInsetsGeometry? titlePadding,
  TextStyle? titleTextStyle,
  Widget? content,
  EdgeInsetsGeometry? contentPadding,
  TextStyle? contentTextStyle,
  List<Widget>? actions,
  EdgeInsetsGeometry? actionsPadding,
  MainAxisAlignment? actionsAlignment,
  OverflowBarAlignment? actionsOverflowAlignment,
  VerticalDirection? actionsOverflowDirection,
  double? actionsOverflowButtonSpacing,
  EdgeInsetsGeometry? buttonPadding,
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
  bool scrollable = false,
})
```

Creates an alert dialog.

Typically used in conjunction with [showDialog].

The [titlePadding] and [contentPadding] default to null, which implies a default that depends on the values of the other properties. See the documentation of [titlePadding] and [contentPadding] for details.

### adaptive

```dart
const AlertDialog.adaptive({
  Key? key,
  Widget? icon,
  EdgeInsetsGeometry? iconPadding,
  Color? iconColor,
  Widget? title,
  EdgeInsetsGeometry? titlePadding,
  TextStyle? titleTextStyle,
  Widget? content,
  EdgeInsetsGeometry? contentPadding,
  TextStyle? contentTextStyle,
  List<Widget>? actions,
  EdgeInsetsGeometry? actionsPadding,
  MainAxisAlignment? actionsAlignment,
  OverflowBarAlignment? actionsOverflowAlignment,
  VerticalDirection? actionsOverflowDirection,
  double? actionsOverflowButtonSpacing,
  EdgeInsetsGeometry? buttonPadding,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  String? semanticLabel,
  EdgeInsets insetPadding,
  Clip? clipBehavior,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  BoxConstraints? constraints,
  bool scrollable,
  ScrollController? scrollController,
  ScrollController? actionScrollController,
  Duration insetAnimationDuration,
  Curve insetAnimationCurve,
})
```

Creates an adaptive [AlertDialog] based on whether the target platform is iOS or macOS, following Material design's [Cross-platform guidelines](https://material.io/design/platform-guidance/cross-platform-adaptation.html).

On iOS and macOS, this constructor creates a [CupertinoAlertDialog]. On other platforms, this creates a Material design [AlertDialog].

Typically passed as a child of [showAdaptiveDialog], which will display the alert differently based on platform.

If a [CupertinoAlertDialog] is created only these parameters are used: [title], [content], [actions], [scrollController], [actionScrollController], [insetAnimationDuration], and [insetAnimationCurve]. If a material [AlertDialog] is created, [scrollController], [actionScrollController], [insetAnimationDuration], and [insetAnimationCurve] are ignored.

The target platform is based on the current [Theme]: [ThemeData.platform].

<callout-box>

This demo shows a [TextButton] which when pressed, calls [showAdaptiveDialog]. When called, this method displays an adaptive dialog above the current contents of the app, with different behaviors depending on target platform.

[CupertinoDialogAction] is conditionally used as the child to show more platform specific design.

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/adaptive_alert_dialog.0.dart#body}

</callout-box>

## 实例属性

### actions

The (optional) set of actions that are displayed at the bottom of the dialog with an [OverflowBar].

Typically this is a list of [TextButton] widgets. It is recommended to set the [Text.textAlign] to [TextAlign.end] for the [Text] within the [TextButton], so that buttons whose labels wrap to an extra line align with the overall [OverflowBar]'s alignment within the dialog.

If the [title] is not null but the [content] _is_ null, then an extra 20 pixels of padding is added above the [OverflowBar] to separate the [title] from the [actions].

### actionsAlignment

Defines the horizontal layout of the [actions] according to the same rules as for [Row.mainAxisAlignment].

This parameter is passed along to the dialog's [OverflowBar].

If this parameter is null (the default) then [MainAxisAlignment.end] is used.

### actionsOverflowAlignment

The horizontal alignment of [actions] within the vertical "overflow" layout.

If the dialog's [actions] do not fit into a single row, then they are arranged in a column. This parameter controls the horizontal alignment of widgets in the case of an overflow.

If this parameter is null (the default) then [OverflowBarAlignment.end] is used.

See also:

- [OverflowBar], which [actions] configures to lay itself out.

### actionsOverflowButtonSpacing

The spacing between [actions] when the [OverflowBar] switches to a column layout because the actions don't fit horizontally.

If the widgets in [actions] do not fit into a single row, they are arranged into a column. This parameter provides additional vertical space between buttons when it does overflow.

The button spacing may appear to be more than the value provided. This is because most buttons adhere to the [MaterialTapTargetSize] of 48px. So, even though a button might visually be 36px in height, it might still take up to 48px vertically.

If null then no spacing will be added in between buttons in an overflow state.

### actionsOverflowDirection

The vertical direction of [actions] if the children overflow horizontally.

If the dialog's [actions] do not fit into a single row, then they are arranged in a column. The first action is at the top of the column if this property is set to [VerticalDirection.down], since it "starts" at the top and "ends" at the bottom. On the other hand, the first action will be at the bottom of the column if this property is set to [VerticalDirection.up], since it "starts" at the bottom and "ends" at the top.

See also:

- [OverflowBar], which [actions] configures to lay itself out.

### actionsPadding

Padding around the set of [actions] at the bottom of the dialog.

Typically used to provide padding to the button bar between the button bar and the edges of the dialog.

The [buttonPadding] may contribute to the padding on the edges of [actions] as well.

If there are no [actions], then no padding will be included.

<callout-box>

This is an example of a set of actions aligned with the content widget.

```dart
AlertDialog(
  title: const Text('Title'),
  content: Container(width: 200, height: 200, color: Colors.green),
  actions: <Widget>[
    ElevatedButton(onPressed: () {}, child: const Text('Button 1')),
    ElevatedButton(onPressed: () {}, child: const Text('Button 2')),
  ],
  actionsPadding: const EdgeInsets.symmetric(horizontal: 8.0),
)
```

</callout-box>

See also:

- [OverflowBar], which [actions] configures to lay itself out.

### alignment

{@macro material_ui.dialog.alignment}

### backgroundColor

{@macro material_ui.dialog.backgroundColor}

### buttonPadding

The padding that surrounds each button in [actions].

This is different from [actionsPadding], which defines the padding between the entire button bar and the edges of the dialog.

If this property is null, then it will default to 8.0 logical pixels on the left and right.

### clipBehavior

{@macro material_ui.dialog.clipBehavior}

### constraints

{@macro material_ui.dialog.constraints}

### content

The (optional) content of the dialog is displayed in the center of the dialog in a lighter font.

Typically this is a [SingleChildScrollView] that contains the dialog's message. As noted in the [AlertDialog] documentation, it's important to use a [SingleChildScrollView] if there's any risk that the content will not fit, as the contents will otherwise overflow the dialog.

The [content] must support reporting its intrinsic dimensions. In particular, [ListView], [GridView], and [CustomScrollView] cannot be used here unless they are first wrapped in a widget that itself can report intrinsic dimensions, such as a [SizedBox].

### contentPadding

Padding around the content.

If there is no [content], no padding will be provided. Otherwise, this padding is used.

This property defaults to providing a padding of 20 pixels above the [content] to separate the [content] from the [title], and 24 pixels on the left, right, and bottom to separate the [content] from the other edges of the dialog.

If [ThemeData.useMaterial3] is true, the top padding separating the content from the title defaults to 16 pixels instead of 20 pixels.

### contentTextStyle

Style for the text in the [content] of this [AlertDialog].

If null, [DialogThemeData.contentTextStyle] is used. If that's null, defaults to [TextTheme.bodyMedium] of [ThemeData.textTheme] if [ThemeData.useMaterial3] is true, [TextTheme.titleMedium] otherwise.

### elevation

{@macro material_ui.dialog.elevation}

### icon

An optional icon to display at the top of the dialog.

Typically, an [Icon] widget. Providing an icon centers the [title]'s text.

### iconColor

Color for the [Icon] in the [icon] of this [AlertDialog].

If null, [DialogThemeData.iconColor] is used. If that is null, defaults to color scheme's [ColorScheme.secondary] if [ThemeData.useMaterial3] is true, black otherwise.

### iconPadding

Padding around the [icon].

If there is no [icon], no padding will be provided. Otherwise, this padding is used.

This property defaults to providing 24 pixels on the top, left, and right of the [icon]. If [title] is _not_ null, 16 pixels of bottom padding is added to separate the [icon] from the [title]. If the [title] is null and [content] is _not_ null, then no bottom padding is provided (but see [contentPadding]). In any other case 24 pixels of bottom padding is added.

### insetPadding

{@macro material_ui.dialog.insetPadding}

### scrollable

Determines whether the [title] and [content] widgets are wrapped in a scrollable.

This configuration is used when the [title] and [content] are expected to overflow. Both [title] and [content] are wrapped in a scroll view, allowing all overflowed content to be visible while still showing the button bar.

### semanticLabel

The semantic label of the dialog used by accessibility frameworks to announce screen transitions when the dialog is opened and closed.

In iOS, if this label is not provided, a semantic label will be inferred from the [title] if it is not null.

In Android, if this label is not provided, the dialog will use the [MaterialLocalizations.alertDialogLabel] as its label.

See also:

- [SemanticsConfiguration.namesRoute], for a description of how this value is used.

### shadowColor

{@macro material_ui.dialog.shadowColor}

### shape

{@macro material_ui.dialog.shape}

### surfaceTintColor

{@macro material_ui.dialog.surfaceTintColor}

### title

The (optional) title of the dialog is displayed in a large font at the top of the dialog, below the (optional) [icon].

Typically a [Text] widget.

### titlePadding

Padding around the title.

If there is no title, no padding will be provided. Otherwise, this padding is used.

This property defaults to providing 24 pixels on the top, left, and right of the title. If the [content] is not null, then no bottom padding is provided (but see [contentPadding]). If it _is_ null, then an extra 20 pixels of bottom padding is added to separate the [title] from the [actions].

### titleTextStyle

Style for the text in the [title] of this [AlertDialog].

If null, [DialogThemeData.titleTextStyle] is used. If that's null, defaults to [TextTheme.headlineSmall] of [ThemeData.textTheme] if [ThemeData.useMaterial3] is true, [TextTheme.titleLarge] otherwise.
