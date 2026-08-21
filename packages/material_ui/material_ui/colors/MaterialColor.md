---
title: MaterialColor
slug: MaterialColor-class
---

定义单一颜色，以及该颜色的十种深浅色调组成的色板。

颜色的深浅色调通过索引来标识，索引越大颜色越深。共有 10 个有效索引：50、100、200、……、900。此颜色的值应与索引 500 的值以及 [shade500] 相同。

## 迁移到 [ColorScheme]

对于已配置为 Material 3 的应用（参见 [ThemeData.useMaterial3]），推荐使用 [ColorScheme] 来表示颜色。有关 Material 3 中颜色的更多信息，请参阅 <https://m3.material.io/styles/color/the-color-system> 上的规范。

{@template material_ui.colors.colorRoles}
在 Material 3 中，颜色通过颜色角色（color role）及对应的令牌来表示。[ColorScheme] 类中的每个属性都对应上述规范中定义的一种颜色角色。
{@endtemplate}

### Flutter 中的 Material 3 颜色

{@template material_ui.colors.settingColors}
Flutter 的 Material 组件可以在组件层级通过组件属性设置颜色，也可以在应用层级通过主题类设置颜色。

例如，可以通过将 [AppBar.backgroundColor] 设为具体的 [Color] 值来设置 [AppBar] 的背景色。

要为整个应用全局设置 AppBar 的背景色，可以使用 [ThemeData] 类为 [MaterialApp] 设置 [ThemeData.appBarTheme] 属性。也可以在某个组件子树的根节点放置 [AppBarTheme]，以覆盖该子树内所有 [AppBar] 的默认外观。

此外，还可以将 [ThemeData.colorScheme] 属性设为自定义的 [ColorScheme]。这样会创建一个统一的 [ColorScheme]，供整个应用使用。[AppBar.backgroundColor] 默认使用 [ColorScheme.surface]。
{@endtemplate}

### 从 [MaterialColor] 迁移到 [ColorScheme]

在大多数情况下，Flutter 组件中新增的属性接受的是 [ColorScheme]，而不是 [MaterialColor]。

例如，此前你可能通过 primarySwatch 构造 [ThemeData]：

```dart
ThemeData(
  primarySwatch: Colors.amber,
)
```

在 Material 3 中，可以使用 [ColorScheme] 类的 [ColorScheme.fromSeed] 构造函数，用相同的调色板构造 [ThemeData]：

```dart
ThemeData(
 colorScheme: ColorScheme.fromSeed(seedColor: Colors.amber),
)
```

[ColorScheme.fromSeed] 构造函数会生成一组色调调色板（tonal palette），用于创建配色方案。

此外，也可以使用 [ColorScheme.fromSwatch] 构造函数：

```dart
ThemeData(
 colorScheme: ColorScheme.fromSwatch(primarySwatch: Colors.amber),
)
```

[ColorScheme.fromSwatch] 构造函数会直接使用 [MaterialColor] 中的具体颜色值来创建配色方案。

另请参阅：

- [Colors]，定义了所有标准的 material 颜色。

## 构造函数

### new

```dart
const MaterialColor(super.primary, super.swatch)
```

创建一个包含多种深浅色调的色板。

`primary` 参数应为色板中某个值的 32 位 ARGB 值，与传给该颜色对应的 [Color.new] 构造函数的值相同，也就是 [value] 所暴露的值（这与该颜色在色板中的具体索引不同）。

## 实例属性

### shade100

no setter
第二浅的色调。

### shade200

no setter
第三浅的色调。

### shade300

no setter
第四浅的色调。

### shade400

no setter
第五浅的色调。

### shade50

no setter
最浅的色调。

### shade500

no setter
默认色调。

### shade600

no setter
第四深的色调。

### shade700

no setter
第三深的色调。

### shade800

no setter
第二深的色调。

### shade900

no setter
最深的色调。
