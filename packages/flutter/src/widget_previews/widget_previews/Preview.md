---
title: Preview
slug: Preview-class
---

用于标记返回组件预览的函数的注解。

注意：此接口尚不稳定，**将会发生变化**。

{@tool snippet}

被 `@Preview()` 注解标记的函数必须是公开的，并返回一个 `Widget` 或 `WidgetBuilder`。此注解只能应用于顶层函数、类中定义的静态方法，以及不带必需参数的公开 `Widget` 构造函数和工厂构造函数。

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

**重要提示：** 提供给 `@Preview()` 注解的所有值都必须是常量，回调参数也必须是静态且非私有的。这些限制不适用于在运行时创建 [Preview] 实例的情况，包括在 [Preview.transform()] 内部。

另请参阅：

- [MultiPreview]，一个基类，允许通过单个注解创建多个 [Preview]。
- 关于组件预览入门的详情，请参阅 [flutter.dev/to/widget-previews](https://flutter.dev/to/widget-previews)。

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

用于标记返回组件预览的函数的注解。

## 实例属性

### brightness

{@template widget_preview_brightness}
设置初始主题的明暗模式。

如果未提供，将使用当前系统的默认明暗模式。
{@endtemplate}

### group

{@template widget_preview_group}
预览所属的分组。

具有相同分组名称的预览会在预览器中一起显示。如果未提供，则使用 'Default'。
{@endtemplate}

### localizations

{@template widget_preview_localizations}
一个回调，用于返回要应用于所预览 [Widget] 的本地化配置。
{@endtemplate}

{@macro widget_preview_must_be_static_const}

### name

{@template widget_preview_name}
与预览一起显示的描述文字。

如果未提供，预览将不会关联任何名称。
{@endtemplate}

### size

{@template widget_preview_size}
应用于被预览组件的人为约束。

如果未提供，被预览的组件会尝试自行设置约束。

如果某个维度的值为 `double.infinity`，被预览的组件会尝试在该相应维度上自行设置约束。

如需仅设置单个维度、而让另一个维度自行设置约束，请使用 [Size.fromHeight] 或 [Size.fromWidth]。
{@endtemplate}

### textScaleFactor

{@template widget_preview_text_scale_factor}
对被预览组件内的文本应用字体缩放。

如果未提供，将使用 [MediaQuery] 提供的默认文本缩放系数。
{@endtemplate}

### theme

{@template widget_preview_theme}
一个回调，用于返回要应用于所预览 [Widget] 的 Material 和 Cupertino 主题数据。
{@endtemplate}

{@macro widget_preview_must_be_static_const}

### wrapper

{@template widget_preview_wrapper}
将被预览的 [Widget] 包装进一个 [Widget] 树中。

此函数可用于执行依赖注入，或设置正确渲染预览所需的额外脚手架。
{@endtemplate}

{@template widget_preview_must_be_static_const}
注意：作为注解的参数提供时，此值必须引用一个静态的公开函数，该函数需定义为顶层函数或类中的静态成员。
{@endtemplate}

## 实例方法

### toBuilder

```dart
PreviewBuilder toBuilder()
```

创建一个 [PreviewBuilder]，并使用此预览中设置的值进行初始化。

### transform

```dart
Preview transform()
```

对当前的 [Preview] 应用一次转换。

重写此方法可以让自定义的 [Preview] 实现初始化更复杂的预览，而这些预览由于注解所用的常量构造函数的限制，原本是无法实现的。

另请参阅：

- [PreviewBuilder]，一个用于构建和修改 [Preview] 的工具类。
