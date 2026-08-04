---
title: MultiPreview
slug: MultiPreview-class
---

The base class used to define a custom 'multi-preview' annotation.

Marking functions that return a widget preview with an instance of [MultiPreview] is the equivalent of applying each [Preview] instance in the `previews` field to the function.

{@tool snippet}
This sample shows two ways to define multiple previews for a single preview function.

The first approach uses a [MultiPreview] implementation that creates previews using light and dark mode themes.

The second approach uses multiple [Preview] annotations to achieve the same result.

```dart
final class BrightnessPreview extends MultiPreview {
  const BrightnessPreview();

  @override
  // ignore: avoid_field_initializers_in_const_classes
  final List<Preview> previews = const <Preview>[
    Preview(name: 'Light', brightness: Brightness.light),
    Preview(name: 'Dark', brightness: Brightness.dark),
  ];
}

// Using a multi-preview to create 'Light' and 'Dark' previews.
@BrightnessPreview()
WidgetBuilder brightnessPreview() {
  return (BuildContext context) {
    final ThemeData theme = Theme.of(context);
    return Text('Brightness: ${theme.brightness}');
  };
}

// Using multiple Preview annotations to create 'Light' and 'Dark' previews.
@Preview(name: 'Light', brightness: Brightness.light)
@Preview(name: 'Dark', brightness: Brightness.dark)
WidgetBuilder brightnessPreviewManual() {
  return (BuildContext context) {
    final ThemeData theme = Theme.of(context);
    return Text('Brightness: ${theme.brightness}');
  };
}
```
{@end-tool}

**Important Note:** all values provided to [MultiPreview] derived annotations must be constant, and callback parameters must also be static and non-private. These restrictions do not apply when creating instances of [MultiPreview] at runtime, including within [Preview.transform()].

See also:
- [Preview], the annotation used to mark functions that return a widget preview.
- [flutter.dev/to/widget-previews](https://flutter.dev/to/widget-previews) for details on getting started with widget previews.

## 构造函数

### new

```dart
const MultiPreview()
```

Creates a [MultiPreview] annotation instance.

## 实例属性

### previews
no setter
The set of [Preview]s to be created for the annotated function.

## 实例方法

### transform

```dart
List<Preview> transform()
```

Applies a transformation to each [Preview] in [previews].

Overriding this method allows for [MultiPreview] implementations to initialize more complicated previews that would not otherwise be possible due to restrictions around constant constructors used for annotations.

See also:
- [PreviewBuilder], a utility for building and modifying [Preview]s.

