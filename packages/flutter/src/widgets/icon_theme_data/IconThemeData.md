---
title: IconThemeData
slug: IconThemeData-class
---

定义图标的尺寸、字体变体、颜色、不透明度和阴影。

[IconTheme] 使用该类来控制部件子树中的这些属性。

要获取当前的图标主题，请使用 [IconTheme.of]。要将某个图标主题转换为字段全部填充完整的版本，请使用 [IconThemeData.fallback]。

## 构造函数

### new

```dart
const IconThemeData({
  double? size,
  double? fill,
  double? weight,
  double? grade,
  double? opticalSize,
  Color? color,
  double? opacity,
  List<Shadow>? shadows,
  bool? applyTextScaling,
})
```

创建图标主题数据。

不透明度同时适用于显式指定的图标颜色和默认图标颜色。该值会被限制在 0.0 到 1.0 之间。

### fallback

```dart
const IconThemeData.fallback()
```

创建一个具有一些合理默认值的图标主题。

[size] 为 24.0，[fill] 为 0.0，[weight] 为 400.0，[grade] 为 0.0，opticalSize 为 48.0，[color] 为黑色，[opacity] 为 1.0。

## 静态方法

### lerp

```dart
IconThemeData lerp(IconThemeData? a, IconThemeData? b, double t)
```

在两个图标主题数据对象之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### applyTextScaling

[Icon.applyTextScaling] 的默认值。

### color

[Icon.color] 的默认值。

在 Material 应用中，如果存在一个未指定任何 [IconTheme] 的 [Theme]，那么当 [ThemeData.brightness] 为深色时图标颜色默认为白色，为浅色时默认为黑色。

否则，回退为黑色。

### fill

[Icon.fill] 的默认值。

回退为 0.0。

### grade

[Icon.grade] 的默认值。

回退为 0.0。

### isConcrete

无 setter
该对象的所有属性（shadows 除外）是否均非空。

### opacity

无 setter
同时应用于显式指定的图标颜色和默认图标颜色的不透明度。

回退为 1.0。

### opticalSize

[Icon.opticalSize] 的默认值。

回退为 48.0。

### shadows

[Icon.shadows] 的默认值。

### size

[Icon.size] 的默认值。

回退为 24.0。

### weight

[Icon.weight] 的默认值。

回退为 400.0。

## 实例方法

### copyWith

```dart
IconThemeData copyWith({
  double? size,
  double? fill,
  double? weight,
  double? grade,
  double? opticalSize,
  Color? color,
  double? opacity,
  List<Shadow>? shadows,
  bool? applyTextScaling,
})
```

创建此图标主题的一个副本，但将给定字段替换为新值。

### merge

```dart
IconThemeData merge(IconThemeData? other)
```

返回一个新的图标主题，它与此图标主题一致，但其中部分值会被给定图标主题中非空的参数所替换。如果给定的图标主题为 null，则返回此图标主题本身。

### resolve

```dart
IconThemeData resolve(BuildContext context)
```

由 [IconTheme.of] 调用，用于将此实例转换为适合给定 [BuildContext] 的 [IconThemeData]。

该方法让环境 [IconThemeData] 有机会在被 [IconTheme.of] 获取之后、作为最终结果返回之前对自身进行更新。例如，[CupertinoIconThemeData] 重写了此方法来解析 [color]，以应对 [color] 是 [CupertinoDynamicColor] 的情况——此时需要先针对给定的 [BuildContext] 进行解析，才能作为普通的 [Color] 使用。

默认实现会原样返回此 [IconThemeData]。

另请参阅：

- [CupertinoIconThemeData.resolve]，这是一个在返回前会解析 [CupertinoIconThemeData] 颜色的实现。
