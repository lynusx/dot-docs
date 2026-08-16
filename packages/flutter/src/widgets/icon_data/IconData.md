---
title: IconData
slug: IconData-class
---

对一个由字体字形实现的图标的描述。

请参阅 [Icons]，其中包含大量可用于 Material Design 应用的预定义图标。

在发布构建中，Flutter 工具会对捆绑字体进行 tree shaking，移除 Dart 应用代码中未引用到的码点（即 [IconData] 实例）。更多细节请参阅 [staticIconProvider] 注解。

## 构造函数

### new

```dart
const IconData(
  int codePoint, {
  String? fontFamily,
  String? fontPackage,
  bool matchTextDirection = false,
  List<String>? fontFamilyFallback,
})
```

创建图标数据。

很少直接使用。建议改用像 [Icons] 集合这样的预定义图标。

使用自定义图标时，通常需要提供 [fontFamily] 参数。

例如，当使用来自 `CustomIcons` 字体的 [codePoint] 时：

```yaml
fonts:
  - family: CustomIcons
    fonts:
      - asset: assets/fonts/CustomIcons.ttf
```

此时 `IconData` 的用法应指定 `fontFamily: 'CustomIcons'`。

使用包含在某个包中的字体家族时，[fontPackage] 参数必须非空。该参数用于选择正确的字体。

在你的应用中实例化此类的非 const 实例，意味着应用将无法在启用图标 tree-shaking 的发布模式下构建（需要在构建时显式选择退出）。更多背景请参阅 [staticIconProvider]。

## 实例属性

### codePoint

该图标在图标字体中存储所使用的 Unicode 码点。

### fontFamily

用于选取 [codePoint] 对应字形的字体家族。

### fontFamilyFallback

当在优先级更高的字体家族中找不到字形时，按顺序回退使用的字体家族列表。

更多细节请参阅 [TextStyle] 的文档。

### fontPackage

包含该字体家族的包名称。

[Icon] 组件在配置 [TextStyle] 时会使用该名称，以便从正确的资源中获取指定的 [fontFamily]。

另请参阅：

- [TextStyle]，其中描述了如何使用来自其他包的字体。

### matchTextDirection

在从右到左的环境中，该图标是否应被自动镜像。

当 [Directionality] 为 [TextDirection.rtl] 时，[Icon] 组件会通过镜像图标来遵循该值。
