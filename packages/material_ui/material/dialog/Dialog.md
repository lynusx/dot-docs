---
title: Dialog
slug: Dialog-class
---

A Material Design dialog.

This dialog widget does not have any opinion about the contents of the dialog. Rather than using this widget directly, consider using [AlertDialog] or [SimpleDialog], which implement specific kinds of Material Design dialogs.

{@tool dartpad}
This sample shows the creation of [Dialog] and [Dialog.fullscreen] widgets.

** See code in examples/api/lib/material/dialog/dialog.0.dart **
{@end-tool}

## Contraints

The Material 3 guideline recommends that a dialog should have a maximal width of 560dp. For historical reasons, Flutter's [Dialog] widget does not come with this constraint by default. For applications targeting large screens such as desktop or Web, it is recommended to set the [constraints] property.

{@tool snippet}
This sample shows a [Dialog] using [BoxConstraints] defined by the Material 3 specification.

```dart
const Dialog(constraints: BoxConstraints(maxWidth: 560, minHeight: 280));
```

{@end-tool}

See also:

- [AlertDialog], for dialogs that have a message and some buttons.
- [SimpleDialog], for dialogs that offer a variety of options.
- [showDialog], which actually displays the dialog and returns its result.
- <https://material.io/design/components/dialogs.html>

## 构造函数

### new

```dart
const Dialog({
  Key? key,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Duration insetAnimationDuration = const Duration(milliseconds: 100),
  Curve insetAnimationCurve = Curves.decelerate,
  EdgeInsets? insetPadding,
  Clip? clipBehavior,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  Widget? child,
  SemanticsRole semanticsRole = SemanticsRole.dialog,
  BoxConstraints? constraints,
})
```

Creates a dialog.

Typically used in conjunction with [showDialog].

### fullscreen

```dart
const Dialog.fullscreen({
  Key? key,
  Color? backgroundColor,
  Duration insetAnimationDuration = Duration.zero,
  Curve insetAnimationCurve = Curves.decelerate,
  Widget? child,
  SemanticsRole semanticsRole = SemanticsRole.dialog,
})
```

Creates a fullscreen dialog.

Typically used in conjunction with [showDialog].

## 实例属性

### alignment

{@template flutter.material.dialog.alignment}
How to align the [Dialog].

If null, then [DialogThemeData.alignment] is used. If that is also null, the default is [Alignment.center].
{@endtemplate}

### backgroundColor

{@template flutter.material.dialog.backgroundColor}
The background color of the surface of this [Dialog].

This sets the [Material.color] on this [Dialog]'s [Material].

If null, then the [DialogThemeData.backgroundColor] is used. If that is also null, defaults to [ColorScheme.surfaceContainerHigh]. If [ThemeData.useMaterial3] is false, defaults to [Colors.grey] with a shade of 800 in dark theme and [Colors.white] in light theme.

If [Dialog.fullscreen] is used, defaults to [ColorScheme.surface].
{@endtemplate}

### child

The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@template flutter.material.dialog.clipBehavior}
Controls how the contents of the dialog are clipped (or not) to the given [shape].

See the enum [Clip] for details of all possible options and their common use cases.

If null, then [DialogThemeData.clipBehavior] is used. If that is also null, defaults to [Clip.none].
{@endtemplate}

### constraints

{@template flutter.material.dialog.constraints}
Constrains the size of the dialog.

If null, then [DialogThemeData.constraints] is used. If that is also null, the default is `const BoxConstraints(minWidth: 280.0)`.
{@endtemplate}

### elevation

{@template flutter.material.dialog.elevation}
The z-coordinate of this [Dialog].

Controls how far above the parent the dialog will appear. Elevation is represented by a drop shadow if [shadowColor] is non null, and a surface tint overlay on the background color if [surfaceTintColor] is non null.

If null then [DialogThemeData.elevation] is used, and if that is null then the elevation will match the Material Design specification for Dialogs.

See also:

- [Material.elevation], which describes how [elevation] effects the drop shadow or surface tint overlay.
- [shadowColor], color of the drop shadow used to indicate the elevation.
- [surfaceTintColor], color of an overlay on top of the background color used to indicate the elevation.
- <https://m3.material.io/components/dialogs/overview>, the Material Design specification for dialogs.
  {@endtemplate}

### insetAnimationCurve

{@template flutter.material.dialog.insetAnimationCurve}
The curve to use for the animation shown when the system keyboard intrudes into the space that the dialog is placed in.

Defaults to [Curves.decelerate].
{@endtemplate}

### insetAnimationDuration

{@template flutter.material.dialog.insetAnimationDuration}
The duration of the animation to show when the system keyboard intrudes into the space that the dialog is placed in.

Defaults to 100 milliseconds when [Dialog] is used, and [Duration.zero] when [Dialog.fullscreen] is used.
{@endtemplate}

### insetPadding

{@template flutter.material.dialog.insetPadding}
The amount of padding added to [MediaQueryData.viewInsets] on the outside of the dialog. This defines the minimum space between the screen's edges and the dialog.

Defaults to `EdgeInsets.symmetric(horizontal: 40.0, vertical: 24.0)`.
{@endtemplate}

### semanticsRole

The role this dialog represent in assist technologies.

Defaults to [SemanticsRole.dialog].

### shadowColor

{@template flutter.material.dialog.shadowColor}
The color used to paint a drop shadow under the dialog's [Material], which reflects the dialog's [elevation].

If null and [ThemeData.useMaterial3] is true then no drop shadow will be rendered.

If null and [ThemeData.useMaterial3] is false then it will default to [ThemeData.shadowColor].

See also:

- [Material.shadowColor], which describes how the drop shadow is painted.
- [elevation], which affects how the drop shadow is painted.
- [surfaceTintColor], which can be used to indicate elevation through tinting the background color.
  {@endtemplate}

### shape

{@template flutter.material.dialog.shape}
The shape of this dialog's border.

Defines the dialog's [Material.shape].

The default shape is a [RoundedRectangleBorder] with a radius of 4.0
{@endtemplate}

### surfaceTintColor

{@template flutter.material.dialog.surfaceTintColor}
The color used as a surface tint overlay on the dialog's background color, which reflects the dialog's [elevation].

If [ThemeData.useMaterial3] is false property has no effect.

This is not recommended for use. [Material 3 spec](https://m3.material.io/styles/color/the-color-system/color-roles) introduced a set of tone-based surfaces and surface containers in its [ColorScheme], which provide more flexibility. The intention is to eventually remove surface tint color from the framework.

defaults to [Colors.transparent].

To disable this feature, set [surfaceTintColor] to [Colors.transparent].

See also:

- [Material.surfaceTintColor], which describes how the surface tint will be applied to the background color of the dialog.
- [elevation], which affects the opacity of the surface tint.
- [shadowColor], which can be used to indicate elevation through a drop shadow.
  {@endtemplate}
