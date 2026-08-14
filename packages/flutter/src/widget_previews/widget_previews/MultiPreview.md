---
title: MultiPreview
slug: MultiPreview-class
---

用于定义自定义"多重预览"注解的基类。

用 [MultiPreview] 实例标记返回组件预览的函数，等价于将 `previews` 字段中的每个 [Preview] 实例都应用到该函数上。

{@tool snippet}
此示例展示了为单个预览函数定义多个预览的两种方式。

第一种方式使用一个 [MultiPreview] 实现，用浅色和深色模式主题创建预览。

第二种方式使用多个 [Preview] 注解来实现相同的效果。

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

// 使用 multi-preview 创建 'Light' 和 'Dark' 预览。
@BrightnessPreview()
WidgetBuilder brightnessPreview() {
  return (BuildContext context) {
    final ThemeData theme = Theme.of(context);
    return Text('Brightness: ${theme.brightness}');
  };
}

// 使用多个 Preview 注解创建 'Light' 和 'Dark' 预览。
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

**重要提示：** 提供给 [MultiPreview] 派生注解的所有值都必须是常量，回调参数也必须是静态且非私有的。这些限制不适用于在运行时创建 [MultiPreview] 实例的情况，包括在 [Preview.transform()] 内部。

另请参阅：

- [Preview]，用于标记返回组件预览的函数的注解。
- 关于组件预览入门的详情，请参阅 [flutter.dev/to/widget-previews](https://flutter.dev/to/widget-previews)。

## 构造函数

### new

```dart
const MultiPreview()
```

创建一个 [MultiPreview] 注解实例。

## 实例属性

### previews

no setter
要为被注解函数创建的一组 [Preview]。

## 实例方法

### transform

```dart
List<Preview> transform()
```

对 [previews] 中的每个 [Preview] 应用一次转换。

重写此方法可以让 [MultiPreview] 实现初始化更复杂的预览，而这些预览由于注解所用的常量构造函数的限制，原本是无法实现的。

另请参阅：

- [PreviewBuilder]，一个用于构建和修改 [Preview] 的工具类。
