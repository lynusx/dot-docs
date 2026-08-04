---
title: Preview
slug: Preview-class
---

Annotation used to mark functions that return a widget preview.

NOTE: this interface is not stable and **will change**.

{@tool snippet}

Functions annotated with `@Preview()` must return a `Widget` or `WidgetBuilder` and be public. This annotation can only be applied to top-level functions, static methods defined within a class, and public `Widget` constructors and factories with no required arguments.

```dart
@Preview(name: 'Top-level preview')
Widget preview() => const Text('Foo');

@Preview(name: 'Builder preview')
WidgetBuilder builderPreview() {
  return (BuildContext context) {
    return const Text('Builder');
  };
}

class MyWidget extends StatelessWidget {
  @Preview(name: 'Constructor preview')
  const MyWidget.preview({super.key});

  @Preview(name: 'Factory constructor preview')
  factory MyWidget.factoryPreview() => const MyWidget.preview();

  @Preview(name: 'Static preview')
  static Widget previewStatic() => const Text('Static');

  @override
  Widget build(BuildContext context) {
    return const Text('MyWidget');
  }
}
```
{@end-tool}

**Important Note:** all values provided to the `@Preview()` annotation must be constant, and callback parameters must also be static and non-private. These restrictions do not apply when creating instances of [Preview] at runtime, including within [Preview.transform()].

See also:
- [MultiPreview], a base class which allows for creating multiple [Preview]s with a single annotation.
- [flutter.dev/to/widget-previews](https://flutter.dev/to/widget-previews) for details on getting started with widget previews.

## 构造函数

### new

```dart
const Preview({
  String group = 'Default',
  String? name,
  Size? size,
  double? textScaleFactor,
  WidgetWrapper? wrapper,
  PreviewTheme? theme,
  Brightness? brightness,
  PreviewLocalizations? localizations,
})
```

Annotation used to mark functions that return widget previews.

## 实例属性

### brightness
{@template widget_preview_brightness}
Sets the initial theme brightness.

If not provided, the current system default brightness will be used.
{@endtemplate}

### group
{@template widget_preview_group}
The group the preview belongs to.

Previews with the same group name will be displayed together in the previewer. If not provided, 'Default' is used.
{@endtemplate}

### localizations
{@template widget_preview_localizations}
A callback to return a localization configuration to be applied to the previewed [Widget].
{@endtemplate}

{@macro widget_preview_must_be_static_const}

### name
{@template widget_preview_name}
A description to be displayed alongside the preview.

If not provided, no name will be associated with the preview.
{@endtemplate}

### size
{@template widget_preview_size}
Artificial constraints to be applied to the previewed widget.

If not provided, the previewed widget will attempt to set its own constraints.

If a dimension has a value of `double.infinity`, the previewed widget will attempt to set its own constraints in the relevant dimension.

To set a single dimension and allow the other to set its own constraints, use [Size.fromHeight] or [Size.fromWidth].
{@endtemplate}

### textScaleFactor
{@template widget_preview_text_scale_factor}
Applies font scaling to text within the previewed widget.

If not provided, the default text scaling factor provided by [MediaQuery] will be used.
{@endtemplate}

### theme
{@template widget_preview_theme}
A callback to return Material and Cupertino theming data to be applied to the previewed [Widget].
{@endtemplate}

{@macro widget_preview_must_be_static_const}

### wrapper
{@template widget_preview_wrapper}
Wraps the previewed [Widget] in a [Widget] tree.

This function can be used to perform dependency injection or setup additional scaffolding needed to correctly render the preview.
{@endtemplate}

{@template widget_preview_must_be_static_const}
Note: when provided as an argument to an annotation, this must be a reference to a static, public function defined as either a top-level function or static member in a class.
{@endtemplate}

## 实例方法

### toBuilder

```dart
PreviewBuilder toBuilder()
```

Creates a [PreviewBuilder] initialized with the values set in this preview.

### transform

```dart
Preview transform()
```

Applies a transformation to the current [Preview].

Overriding this method allows for custom [Preview] implementations to initialize more complicated previews that would not otherwise be possible due to restrictions around constant constructors used for annotations.

See also:
- [PreviewBuilder], a utility for building and modifying [Preview]s.

