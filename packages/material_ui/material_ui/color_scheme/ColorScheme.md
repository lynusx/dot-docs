---
title: ColorScheme
slug: ColorScheme-class
---

{@template material_ui.color_scheme.ColorScheme}
一套基于 [Material 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 的 45 种颜色，可用于配置大多数组件的颜色属性。
{@endtemplate}

### Material 3 中的颜色

{@macro material_ui.colors.colorRoles}

配色方案中主要的强调色组是 [primary]、[secondary] 和 [tertiary]。

- 主色（primary）用于界面中的关键组件，例如 FAB、突出按钮和激活状态。

- 次色（secondary）用于界面中不太突出的组件，例如过滤纸片，同时拓展颜色表达的空间。

- 第三色（tertiary）用于形成对比的强调色，可用于平衡主色和次色，或为某个元素（如输入框）带来更高的关注度。第三色留给设计者自行决定如何使用，旨在支持产品中更广泛的颜色表达。

每个强调色组（primary、secondary 和 tertiary）都包含 “-Fixed” 和 “-Dim” 颜色角色，例如 [primaryFixed] 和 [primaryFixedDim]。Fixed（固定）角色适用于通常使用 Container 角色的场景，但它们在浅色和深色主题之间保持相同的颜色。“-Dim” 角色提供更强、更突出的颜色，同时保留相同的固定特性。

配色方案中其余的颜色由用于背景和表面的中性色组成，以及用于错误、分隔线和阴影的特定颜色。表面色（Surface）用于背景以及屏幕上大面积、低强调度的区域。

Material 3 还引入了基于色调的表面（surface）和表面容器（surface container）。它们取代了旧的、基于不透明度的模型（该模型根据表面高度在其上叠加一层带色调的遮罩）。这些颜色包括：[surfaceBright]、[surfaceDim]、[surfaceContainerLowest]、[surfaceContainerLow]、[surfaceContainer]、[surfaceContainerHigh] 和 [surfaceContainerHighest]。

许多颜色都有对应的 “on” 颜色，用于绘制叠加在对应颜色之上的内容。例如，如果某个元素的背景使用了 [primary]，那么其上的文本和图标就会使用 [onPrimary] 绘制。因此，为了保证可读性，“on” 颜色与对应颜色的对比度应至少为 4.5:1。“-FixedVariant” 角色（如 [onPrimaryFixedVariant]）在深色和浅色主题下同样保持相同的颜色，但与 “-Fixed” 角色（如 [onPrimaryFixed]）相比，它们为文本和图标提供了强调度较低的选项。

<callout-box>

此示例展示了 Material [ColorScheme] 在浅色和深色亮度下的全部颜色角色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/color_scheme/color_scheme.0.dart#body}

</callout-box>

### 在 Flutter 中设置颜色

{@macro material_ui.colors.settingColors}

## 构造函数

### new

```dart
const ColorScheme({
  required Brightness brightness,
  required Color primary,
  required Color onPrimary,
  Color? _primaryContainer,
  Color? _onPrimaryContainer,
  Color? _primaryFixed,
  Color? _primaryFixedDim,
  Color? _onPrimaryFixed,
  Color? _onPrimaryFixedVariant,
  required Color secondary,
  required Color onSecondary,
  Color? _secondaryContainer,
  Color? _onSecondaryContainer,
  Color? _secondaryFixed,
  Color? _secondaryFixedDim,
  Color? _onSecondaryFixed,
  Color? _onSecondaryFixedVariant,
  Color? _tertiary,
  Color? _onTertiary,
  Color? _tertiaryContainer,
  Color? _onTertiaryContainer,
  Color? _tertiaryFixed,
  Color? _tertiaryFixedDim,
  Color? _onTertiaryFixed,
  Color? _onTertiaryFixedVariant,
  required Color error,
  required Color onError,
  Color? _errorContainer,
  Color? _onErrorContainer,
  required Color surface,
  required Color onSurface,
  Color? _surfaceDim,
  Color? _surfaceBright,
  Color? _surfaceContainerLowest,
  Color? _surfaceContainerLow,
  Color? _surfaceContainer,
  Color? _surfaceContainerHigh,
  Color? _surfaceContainerHighest,
  Color? _onSurfaceVariant,
  Color? _outline,
  Color? _outlineVariant,
  Color? _shadow,
  Color? _scrim,
  Color? _inverseSurface,
  Color? _onInverseSurface,
  Color? _inversePrimary,
  Color? _surfaceTint,
  Color? _background,
  Color? _onBackground,
  Color? _surfaceVariant,
})
```

根据给定的颜色创建一个 ColorScheme 实例。

可以使用 [ColorScheme.fromSeed] 这种更简单的方式，从单一种子颜色派生出一套完整的配色方案。

对于可空的颜色参数，仍然建议应用为其提供具体值。它们仅仅因为向后兼容性的考虑才被设置为可空。

如果未提供某个颜色，将使用给定颜色中最接近的备用颜色（例如 [primaryContainer] 默认使用 [primary]）。Material Design 3 会使用这些颜色作为许多组件的默认值，因此为获得最佳效果，应用应为所有参数都提供颜色。确保这一点的简单方法是使用 [ColorScheme.fromSeed] 生成一整套颜色。

在迁移到 Material Design 3 的过程中，如果应用的 [ThemeData.useMaterial3] 为 false，组件的默认值将只会使用以下颜色：

- [primary]
- [onPrimary]
- [secondary]
- [onSecondary]
- [error]
- [onError]
- [surface]
- [onSurface] 已弃用：
- [background]
- [onBackground]

### dark

```dart
const ColorScheme.dark({
  Brightness brightness = Brightness.dark,
  Color primary = const Color(0xffbb86fc),
  Color onPrimary = Colors.black,
  Color? _primaryContainer,
  Color? _onPrimaryContainer,
  Color? _primaryFixed,
  Color? _primaryFixedDim,
  Color? _onPrimaryFixed,
  Color? _onPrimaryFixedVariant,
  Color secondary = const Color(0xff03dac6),
  Color onSecondary = Colors.black,
  Color? _secondaryContainer,
  Color? _onSecondaryContainer,
  Color? _secondaryFixed,
  Color? _secondaryFixedDim,
  Color? _onSecondaryFixed,
  Color? _onSecondaryFixedVariant,
  Color? _tertiary,
  Color? _onTertiary,
  Color? _tertiaryContainer,
  Color? _onTertiaryContainer,
  Color? _tertiaryFixed,
  Color? _tertiaryFixedDim,
  Color? _onTertiaryFixed,
  Color? _onTertiaryFixedVariant,
  Color error = const Color(0xffcf6679),
  Color onError = Colors.black,
  Color? _errorContainer,
  Color? _onErrorContainer,
  Color surface = const Color(0xff121212),
  Color onSurface = Colors.white,
  Color? _surfaceDim,
  Color? _surfaceBright,
  Color? _surfaceContainerLowest,
  Color? _surfaceContainerLow,
  Color? _surfaceContainer,
  Color? _surfaceContainerHigh,
  Color? _surfaceContainerHighest,
  Color? _onSurfaceVariant,
  Color? _outline,
  Color? _outlineVariant,
  Color? _shadow,
  Color? _scrim,
  Color? _inverseSurface,
  Color? _onInverseSurface,
  Color? _inversePrimary,
  Color? _surfaceTint,
  Color? _background = const Color(0xff121212),
  Color? _onBackground = Colors.white,
  Color? _surfaceVariant,
})
```

创建一个与 [Material 2 基线配色方案](https://material.io/design/color/dark-theme.html#ui-application) 匹配的深色配色方案。

不应使用此构造函数来更新 Material 3 配色方案。

对于 Material 3，请使用 [ColorScheme.fromSeed]，基于 Material 3 颜色系统从单一种子颜色创建配色方案。覆盖 [ColorScheme.fromSeed] 的 `brightness` 属性即可创建深色配色方案。

<callout-box>

此示例演示了如何使用 [ColorScheme.fromSeed] 构造函数创建与 [ColorScheme.dark] 类似的配色方案：

```dart
colorScheme: ColorScheme.fromSeed(
  seedColor: const Color(0xffbb86fc),
  brightness: Brightness.dark,
).copyWith(
  primaryContainer: const Color(0xffbb86fc),
  onPrimaryContainer: Colors.black,
  secondaryContainer: const Color(0xff03dac6),
  onSecondaryContainer: Colors.black,
  error: const Color(0xffcf6679),
  onError: Colors.black,
),
```

</callout-box>

### fromSeed

```dart
ColorScheme.fromSeed({
  required Color seedColor,
  Brightness brightness = Brightness.light,
  DynamicSchemeVariant dynamicSchemeVariant = DynamicSchemeVariant.tonalSpot,
  double contrastLevel = 0.0,
  Color? primary,
  Color? onPrimary,
  Color? primaryContainer,
  Color? onPrimaryContainer,
  Color? primaryFixed,
  Color? primaryFixedDim,
  Color? onPrimaryFixed,
  Color? onPrimaryFixedVariant,
  Color? secondary,
  Color? onSecondary,
  Color? secondaryContainer,
  Color? onSecondaryContainer,
  Color? secondaryFixed,
  Color? secondaryFixedDim,
  Color? onSecondaryFixed,
  Color? onSecondaryFixedVariant,
  Color? tertiary,
  Color? onTertiary,
  Color? tertiaryContainer,
  Color? onTertiaryContainer,
  Color? tertiaryFixed,
  Color? tertiaryFixedDim,
  Color? onTertiaryFixed,
  Color? onTertiaryFixedVariant,
  Color? error,
  Color? onError,
  Color? errorContainer,
  Color? onErrorContainer,
  Color? outline,
  Color? outlineVariant,
  Color? surface,
  Color? onSurface,
  Color? surfaceDim,
  Color? surfaceBright,
  Color? surfaceContainerLowest,
  Color? surfaceContainerLow,
  Color? surfaceContainer,
  Color? surfaceContainerHigh,
  Color? surfaceContainerHighest,
  Color? onSurfaceVariant,
  Color? inverseSurface,
  Color? onInverseSurface,
  Color? inversePrimary,
  Color? shadow,
  Color? scrim,
  Color? surfaceTint,
  @Deprecated(
    'Use surface instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? background,
  @Deprecated(
    'Use onSurface instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? onBackground,
  @Deprecated(
    'Use surfaceContainerHighest instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? surfaceVariant,
})
```

根据给定的 `seedColor` 生成一个 [ColorScheme]。

以 `seedColor` 为起点，构建一组色调调色板。默认情况下，这些色调调色板基于 Material 3 颜色系统，并提供 [ColorScheme] 所需的全部颜色。这些颜色经过设计能够良好搭配，并满足无障碍访问的对比度要求。

如果提供了任何非空的可选颜色参数，将使用它们代替生成的颜色，作为最终配色方案中对应字段的值。这使得应用可以根据自身需求覆盖特定颜色。

由于算法本身的特性，`seedColor` 最终可能不会成为 ColorScheme 中的某个颜色。

`dynamicSchemeVariant` 参数用于创建不同类型的 [DynamicScheme]，从而生成不同风格的 [ColorScheme]。默认情况下，`dynamicSchemeVariant` 设置为 `tonalSpot`。由 `dynamicSchemeVariant.tonalSpot` 构建的 [ColorScheme] 拥有柔和的调色板，即使 `seedColor` 的色度很高，也不会显得过于“花哨”。如果生成的配色方案过暗，可以考虑将 `dynamicSchemeVariant` 设置为 [DynamicSchemeVariant.fidelity]，其调色板会与种子颜色相匹配。

`contrastLevel` 参数表示颜色配对（例如 [primary] 和 [onPrimary]）之间的对比度等级。默认值为 0.0（正常）；-1.0 为最低值；1.0 为最高值。根据 Material Design 指南，中、高对比度分别对应 0.5 和 1.0。

<callout-box>

此示例展示了如何使用 [ColorScheme.fromSeed]，配合不同的 [DynamicSchemeVariant] 和不同的对比度等级，创建动态配色方案。

{@macro material_ui.dartpad_guide}

{@example /example/lib/color_scheme/color_scheme.0.dart#body}

</callout-box>

另请参阅：

- <https://m3.material.io/styles/color/the-color-system/color-roles>，Material 3 颜色系统规范。
- <https://pub.dev/packages/material_color_utilities>，用于生成配色方案所需色调调色板的软件包。

### fromSwatch

```dart
ColorScheme.fromSwatch({
  MaterialColor primarySwatch = Colors.blue,
  Color? accentColor,
  Color? cardColor,
  Color? backgroundColor,
  Color? errorColor,
  Brightness brightness = Brightness.light,
})
```

根据 [MaterialColor] 色板创建配色方案。

在 Material 3 中，[ThemeData] 创建默认配色方案时会忽略此构造函数，转而使用 [ColorScheme.fromSeed] 创建默认配色方案。不应使用此构造函数来更新 Material 3 配色方案。它将被逐步淘汰；详情请参阅 https://github.com/flutter/flutter/issues/120064 。

如果 [ThemeData.useMaterial3] 为 false，[ThemeData] 会使用此构造函数创建其默认配色方案。

### highContrastDark

```dart
const ColorScheme.highContrastDark({
  Brightness brightness = Brightness.dark,
  Color primary = const Color(0xffefb7ff),
  Color onPrimary = Colors.black,
  Color? _primaryContainer,
  Color? _onPrimaryContainer,
  Color? _primaryFixed,
  Color? _primaryFixedDim,
  Color? _onPrimaryFixed,
  Color? _onPrimaryFixedVariant,
  Color secondary = const Color(0xff66fff9),
  Color onSecondary = Colors.black,
  Color? _secondaryContainer,
  Color? _onSecondaryContainer,
  Color? _secondaryFixed,
  Color? _secondaryFixedDim,
  Color? _onSecondaryFixed,
  Color? _onSecondaryFixedVariant,
  Color? _tertiary,
  Color? _onTertiary,
  Color? _tertiaryContainer,
  Color? _onTertiaryContainer,
  Color? _tertiaryFixed,
  Color? _tertiaryFixedDim,
  Color? _onTertiaryFixed,
  Color? _onTertiaryFixedVariant,
  Color error = const Color(0xff9b374d),
  Color onError = Colors.black,
  Color? _errorContainer,
  Color? _onErrorContainer,
  Color surface = const Color(0xff121212),
  Color onSurface = Colors.white,
  Color? _surfaceDim,
  Color? _surfaceBright,
  Color? _surfaceContainerLowest,
  Color? _surfaceContainerLow,
  Color? _surfaceContainer,
  Color? _surfaceContainerHigh,
  Color? _surfaceContainerHighest,
  Color? _onSurfaceVariant,
  Color? _outline,
  Color? _outlineVariant,
  Color? _shadow,
  Color? _scrim,
  Color? _inverseSurface,
  Color? _onInverseSurface,
  Color? _inversePrimary,
  Color? _surfaceTint,
  Color? _background = const Color(0xff121212),
  Color? _onBackground = Colors.white,
  Color? _surfaceVariant,
})
```

创建一个基于深色 [Material 2 基线配色方案](https://material.io/design/color/dark-theme.html#ui-application) 的高对比度 ColorScheme。

不应使用此构造函数来更新 Material 3 配色方案。

对于 Material 3，请使用 [ColorScheme.fromSeed]，基于 Material 3 颜色系统从单一种子颜色创建配色方案。覆盖 [ColorScheme.fromSeed] 的 `brightness` 属性即可创建深色配色方案。要创建高对比度配色方案，请将 `contrastLevel` 设置为 1.0。

<callout-box>

此示例演示了如何使用 [ColorScheme.fromSeed] 构造函数创建与 [ColorScheme.highContrastDark] 类似的配色方案：

```dart
colorScheme: ColorScheme.fromSeed(
  seedColor: const Color(0xffefb7ff),
  brightness: Brightness.dark,
).copyWith(
  primaryContainer: const Color(0xffefb7ff),
  onPrimaryContainer: Colors.black,
  secondaryContainer: const Color(0xff66fff9),
  onSecondaryContainer: Colors.black,
  error: const Color(0xff9b374d),
  onError: Colors.white,
),
```

</callout-box>

### highContrastLight

```dart
const ColorScheme.highContrastLight({
  Brightness brightness = Brightness.light,
  Color primary = const Color(0xff0000ba),
  Color onPrimary = Colors.white,
  Color? _primaryContainer,
  Color? _onPrimaryContainer,
  Color? _primaryFixed,
  Color? _primaryFixedDim,
  Color? _onPrimaryFixed,
  Color? _onPrimaryFixedVariant,
  Color secondary = const Color(0xff66fff9),
  Color onSecondary = Colors.black,
  Color? _secondaryContainer,
  Color? _onSecondaryContainer,
  Color? _secondaryFixed,
  Color? _secondaryFixedDim,
  Color? _onSecondaryFixed,
  Color? _onSecondaryFixedVariant,
  Color? _tertiary,
  Color? _onTertiary,
  Color? _tertiaryContainer,
  Color? _onTertiaryContainer,
  Color? _tertiaryFixed,
  Color? _tertiaryFixedDim,
  Color? _onTertiaryFixed,
  Color? _onTertiaryFixedVariant,
  Color error = const Color(0xff790000),
  Color onError = Colors.white,
  Color? _errorContainer,
  Color? _onErrorContainer,
  Color surface = Colors.white,
  Color onSurface = Colors.black,
  Color? _surfaceDim,
  Color? _surfaceBright,
  Color? _surfaceContainerLowest,
  Color? _surfaceContainerLow,
  Color? _surfaceContainer,
  Color? _surfaceContainerHigh,
  Color? _surfaceContainerHighest,
  Color? _onSurfaceVariant,
  Color? _outline,
  Color? _outlineVariant,
  Color? _shadow,
  Color? _scrim,
  Color? _inverseSurface,
  Color? _onInverseSurface,
  Color? _inversePrimary,
  Color? _surfaceTint,
  Color? _background = Colors.white,
  Color? _onBackground = Colors.black,
  Color? _surfaceVariant,
})
```

创建一个基于紫色主色的高对比度 ColorScheme，该主色与 [Material 2 基线配色方案](https://material.io/design/color/the-color-system.html#color-theme-creation) 匹配。

不应使用此构造函数来更新 Material 3 配色方案。

对于 Material 3，请使用 [ColorScheme.fromSeed]，基于 Material 3 颜色系统从单一种子颜色创建配色方案。要创建高对比度配色方案，请将 `contrastLevel` 设置为 1.0。

<callout-box>

此示例演示了如何使用 [ColorScheme.fromSeed] 构造函数创建与 [ColorScheme.highContrastLight] 类似的配色方案：

```dart
colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xff0000ba)).copyWith(
  primaryContainer: const Color(0xff0000ba),
  onPrimaryContainer: Colors.white,
  secondaryContainer: const Color(0xff66fff9),
  onSecondaryContainer: Colors.black,
  error: const Color(0xff790000),
  onError: Colors.white,
),
```

</callout-box>

### light

```dart
const ColorScheme.light({
  Brightness brightness = Brightness.light,
  Color primary = const Color(0xff6200ee),
  Color onPrimary = Colors.white,
  Color? _primaryContainer,
  Color? _onPrimaryContainer,
  Color? _primaryFixed,
  Color? _primaryFixedDim,
  Color? _onPrimaryFixed,
  Color? _onPrimaryFixedVariant,
  Color secondary = const Color(0xff03dac6),
  Color onSecondary = Colors.black,
  Color? _secondaryContainer,
  Color? _onSecondaryContainer,
  Color? _secondaryFixed,
  Color? _secondaryFixedDim,
  Color? _onSecondaryFixed,
  Color? _onSecondaryFixedVariant,
  Color? _tertiary,
  Color? _onTertiary,
  Color? _tertiaryContainer,
  Color? _onTertiaryContainer,
  Color? _tertiaryFixed,
  Color? _tertiaryFixedDim,
  Color? _onTertiaryFixed,
  Color? _onTertiaryFixedVariant,
  Color error = const Color(0xffb00020),
  Color onError = Colors.white,
  Color? _errorContainer,
  Color? _onErrorContainer,
  Color surface = Colors.white,
  Color onSurface = Colors.black,
  Color? _surfaceDim,
  Color? _surfaceBright,
  Color? _surfaceContainerLowest,
  Color? _surfaceContainerLow,
  Color? _surfaceContainer,
  Color? _surfaceContainerHigh,
  Color? _surfaceContainerHighest,
  Color? _onSurfaceVariant,
  Color? _outline,
  Color? _outlineVariant,
  Color? _shadow,
  Color? _scrim,
  Color? _inverseSurface,
  Color? _onInverseSurface,
  Color? _inversePrimary,
  Color? _surfaceTint,
  Color? _background = Colors.white,
  Color? _onBackground = Colors.black,
  Color? _surfaceVariant,
})
```

创建一个基于紫色主色的浅色 ColorScheme，该主色与 [Material 2 基线配色方案](https://material.io/design/color/the-color-system.html#color-theme-creation) 匹配。

不应使用此构造函数来更新 Material 3 配色方案。

对于 Material 3，请使用 [ColorScheme.fromSeed]，基于 Material 3 颜色系统从单一种子颜色创建配色方案。

<callout-box>

此示例演示了如何使用 [ColorScheme.fromSeed] 构造函数创建与 [ColorScheme.light] 类似的配色方案：

```dart
colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xff6200ee)).copyWith(
  primaryContainer: const Color(0xff6200ee),
  onPrimaryContainer: Colors.white,
  secondaryContainer: const Color(0xff03dac6),
  onSecondaryContainer: Colors.black,
  error: const Color(0xffb00020),
  onError: Colors.white,
),
```

</callout-box>

## 静态方法

### fromImageProvider

```dart
Future<ColorScheme> fromImageProvider({
  required ImageProvider provider,
  Brightness brightness = Brightness.light,
  DynamicSchemeVariant dynamicSchemeVariant = DynamicSchemeVariant.tonalSpot,
  double contrastLevel = 0.0,
  Color? primary,
  Color? onPrimary,
  Color? primaryContainer,
  Color? onPrimaryContainer,
  Color? primaryFixed,
  Color? primaryFixedDim,
  Color? onPrimaryFixed,
  Color? onPrimaryFixedVariant,
  Color? secondary,
  Color? onSecondary,
  Color? secondaryContainer,
  Color? onSecondaryContainer,
  Color? secondaryFixed,
  Color? secondaryFixedDim,
  Color? onSecondaryFixed,
  Color? onSecondaryFixedVariant,
  Color? tertiary,
  Color? onTertiary,
  Color? tertiaryContainer,
  Color? onTertiaryContainer,
  Color? tertiaryFixed,
  Color? tertiaryFixedDim,
  Color? onTertiaryFixed,
  Color? onTertiaryFixedVariant,
  Color? error,
  Color? onError,
  Color? errorContainer,
  Color? onErrorContainer,
  Color? outline,
  Color? outlineVariant,
  Color? surface,
  Color? onSurface,
  Color? surfaceDim,
  Color? surfaceBright,
  Color? surfaceContainerLowest,
  Color? surfaceContainerLow,
  Color? surfaceContainer,
  Color? surfaceContainerHigh,
  Color? surfaceContainerHighest,
  Color? onSurfaceVariant,
  Color? inverseSurface,
  Color? onInverseSurface,
  Color? inversePrimary,
  Color? shadow,
  Color? scrim,
  Color? surfaceTint,
  @Deprecated(
    'Use surface instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? background,
  @Deprecated(
    'Use onSurface instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? onBackground,
  @Deprecated(
    'Use surfaceContainerHighest instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? surfaceVariant,
})
```

根据给定的 `imageProvider` 生成一个 [ColorScheme]。

Material Color Utilities 会从提供的 [ImageProvider] 中提取主色调。使用该颜色，可以生成一套协调、且满足无障碍访问对比度要求的 [ColorScheme]。

如果提供了任何非空的可选颜色参数，将使用它们代替生成的颜色，作为最终 [ColorScheme] 中对应字段的值。这使得应用可以根据自身需求覆盖特定颜色。

由于算法本身的特性，`imageProvider` 中最主要的颜色最终可能不会成为 [ColorScheme] 中的某个颜色。

在提取颜色的过程中，所提供的图像会被缩小到最大 112×112 像素。

<callout-box>

此示例展示了如何使用 [ColorScheme.fromImageProvider] 创建基于内容的动态配色方案。

{@macro material_ui.dartpad_guide}

{@example /example/lib/color_scheme/dynamic_content_color.0.dart#body}

</callout-box>

另请参阅：

- [M3 指南：从内容生成动态颜色](https://m3.material.io/styles/color/dynamic-color/user-generated-color#8af550b9-a19e-4e9f-bb0a-7f611fed5d0f)
- <https://pub.dev/packages/dynamic_color>，一个基于平台动态颜色实现来创建 [ColorScheme] 的软件包。
- <https://m3.material.io/styles/color/the-color-system/color-roles>，Material 3 颜色系统规范。
- <https://pub.dev/packages/material_color_utilities>，用于以算法方式确定主色调并生成 [ColorScheme] 的软件包。

### lerp

```dart
ColorScheme lerp(ColorScheme a, ColorScheme b, double t)
```

在两个 [ColorScheme] 对象之间做线性插值。

{@macro dart.ui.shadow.lerp}

### of

```dart
ColorScheme of(BuildContext context)
```

环境 [Theme] 的 [ThemeData.colorScheme]。

等价于 `Theme.of(context).colorScheme`。

## 实例属性

### background

无设置器
通常出现在可滚动内容后方的颜色。

### brightness

此配色方案的整体亮度。

### error

用于输入校验错误的颜色，例如 [InputDecoration.errorText]。

### errorContainer

无设置器
用于强调度低于 [error] 的错误元素的颜色。

### inversePrimary

无设置器
一种强调色，用于在 [inverseSurface] 背景上显示高亮颜色，例如 SnackBar 中的按钮文字。

### inverseSurface

无设置器
一种表面色，用于显示与周围界面相反的效果，例如在 SnackBar 中用来引起对某个提示的注意。

### onBackground

无设置器
绘制在 [background] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [background] 与 [onBackground] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onError

绘制在 [error] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [error] 与 [onError] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onErrorContainer

无设置器
绘制在 [errorContainer] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [errorContainer] 与 [onErrorContainer] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onInverseSurface

无设置器
绘制在 [inverseSurface] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [inverseSurface] 与 [onInverseSurface] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onPrimary

绘制在 [primary] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [primary] 与 [onPrimary] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onPrimaryContainer

无设置器
绘制在 [primaryContainer] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [primaryContainer] 与 [onPrimaryContainer] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onPrimaryFixed

无设置器
用于绘制在具有 [primaryFixed] 颜色的元素之上的文本和图标的颜色。

### onPrimaryFixedVariant

无设置器
一种颜色，相较于 [onPrimaryFixed]，为文本和图标提供强调度较低的选项。

### onSecondary

绘制在 [secondary] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [secondary] 与 [onSecondary] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onSecondaryContainer

无设置器
绘制在 [secondaryContainer] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [secondaryContainer] 与 [onSecondaryContainer] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onSecondaryFixed

无设置器
用于绘制在具有 [secondaryFixed] 颜色的元素之上的文本和图标的颜色。

### onSecondaryFixedVariant

无设置器
一种颜色，相较于 [onSecondaryFixed]，为文本和图标提供强调度较低的选项。

### onSurface

绘制在 [surface] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [surface] 与 [onSurface] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onSurfaceVariant

无设置器
绘制在 [surfaceVariant] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [surfaceVariant] 与 [onSurfaceVariant] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onTertiary

无设置器
绘制在 [tertiary] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [tertiary] 与 [onTertiary] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onTertiaryContainer

无设置器
绘制在 [tertiaryContainer] 上时清晰可辨的颜色。

为确保应用的可访问性，建议 [tertiaryContainer] 与 [onTertiaryContainer] 之间的对比度至少为 4.5:1。参见 <https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html>。

### onTertiaryFixed

无设置器
用于绘制在具有 [tertiaryFixed] 颜色的元素之上的文本和图标的颜色。

### onTertiaryFixedVariant

无设置器
一种颜色，相较于 [onTertiaryFixed]，为文本和图标提供强调度较低的选项。

### outline

无设置器
一种实用色，用于创建边界并提升元素强调度，从而改善可用性。

### outlineVariant

无设置器
一种实用色，用于在不需要 3:1 对比度的场合（例如分隔线或装饰元素）创建边界。

### primary

在应用的屏幕和组件中显示频率最高的颜色。

### primaryContainer

无设置器
用于强调度低于 [primary] 的元素的颜色。

### primaryFixed

无设置器
[primaryContainer] 的替代方案，在深色和浅色主题下颜色相同。

### primaryFixedDim

无设置器
用于强调度高于 [primaryFixed] 的元素的颜色。

### scrim

无设置器
用于绘制模态组件周围遮罩层的颜色。

### secondary

一种强调色，用于界面中不太突出的组件（例如过滤纸片），同时拓展颜色表达的空间。

### secondaryContainer

无设置器
用于强调度低于 [secondary] 的元素的颜色。

### secondaryFixed

无设置器
[secondaryContainer] 的替代方案，在深色和浅色主题下颜色相同。

### secondaryFixedDim

无设置器
用于强调度高于 [secondaryFixed] 的元素的颜色。

### shadow

无设置器
用于绘制高度提升组件投影的颜色。

### surface

[Scaffold] 等组件的背景色。

### surfaceBright

无设置器
在深色或浅色主题下始终最亮的颜色。

### surfaceContainer

无设置器
推荐用于表面（surface）内某个独立区域的颜色角色。

表面容器（surface container）颜色角色独立于高度（elevation）。它们取代了旧的、基于不透明度的模型（该模型根据表面高度在其上叠加一层带色调的遮罩）。

表面容器颜色包括 [surfaceContainerLowest]、[surfaceContainerLow]、[surfaceContainer]、[surfaceContainerHigh] 和 [surfaceContainerHighest]。

### surfaceContainerHigh

无设置器
色调较深的表面容器颜色。用于打造比 [surfaceContainer] 更强、但比 [surfaceContainerHighest] 更弱的强调度。

### surfaceContainerHighest

无设置器
色调最深的表面容器颜色。用于在表面（surface）之上营造最强的强调度。

### surfaceContainerLow

无设置器
色调较浅的表面容器颜色，其强调度低于 [surfaceContainer]，但高于 [surfaceContainerLowest]。

### surfaceContainerLowest

无设置器
色调最浅的表面容器颜色，相对于表面（surface）的强调度最低。

### surfaceDim

无设置器
在深色或浅色主题下始终最暗的颜色。

### surfaceTint

无设置器
用作表面颜色叠加层的颜色，用于表示组件的高度。

### surfaceVariant

无设置器
[surface] 的一种颜色变体，可用于与使用 [surface] 的组件形成区分。

### tertiary

无设置器
一种用作对比强调色的颜色，可用于平衡 [primary] 和 [secondary]，或为某个元素（如输入框）带来更高的关注度。

### tertiaryContainer

无设置器
用于强调度低于 [tertiary] 的元素的颜色。

### tertiaryFixed

无设置器
[tertiaryContainer] 的替代方案，在深色和浅色主题下颜色相同。

### tertiaryFixedDim

无设置器
用于强调度高于 [tertiaryFixed] 的元素的颜色。

## 实例方法

### copyWith

```dart
ColorScheme copyWith({
  Brightness? brightness,
  Color? primary,
  Color? onPrimary,
  Color? primaryContainer,
  Color? onPrimaryContainer,
  Color? primaryFixed,
  Color? primaryFixedDim,
  Color? onPrimaryFixed,
  Color? onPrimaryFixedVariant,
  Color? secondary,
  Color? onSecondary,
  Color? secondaryContainer,
  Color? onSecondaryContainer,
  Color? secondaryFixed,
  Color? secondaryFixedDim,
  Color? onSecondaryFixed,
  Color? onSecondaryFixedVariant,
  Color? tertiary,
  Color? onTertiary,
  Color? tertiaryContainer,
  Color? onTertiaryContainer,
  Color? tertiaryFixed,
  Color? tertiaryFixedDim,
  Color? onTertiaryFixed,
  Color? onTertiaryFixedVariant,
  Color? error,
  Color? onError,
  Color? errorContainer,
  Color? onErrorContainer,
  Color? surface,
  Color? onSurface,
  Color? surfaceDim,
  Color? surfaceBright,
  Color? surfaceContainerLowest,
  Color? surfaceContainerLow,
  Color? surfaceContainer,
  Color? surfaceContainerHigh,
  Color? surfaceContainerHighest,
  Color? onSurfaceVariant,
  Color? outline,
  Color? outlineVariant,
  Color? shadow,
  Color? scrim,
  Color? inverseSurface,
  Color? onInverseSurface,
  Color? inversePrimary,
  Color? surfaceTint,
  @Deprecated(
    'Use surface instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? background,
  @Deprecated(
    'Use onSurface instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? onBackground,
  @Deprecated(
    'Use surfaceContainerHighest instead. '
    'This feature was deprecated after v3.18.0-0.1.pre.',
  )
  Color? surfaceVariant,
})
```

创建此配色方案的一份副本，并用给定的非空参数值替换相应字段。
