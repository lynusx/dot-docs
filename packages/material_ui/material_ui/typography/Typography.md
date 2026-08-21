---
title: Typography
slug: Typography-class
---

用于 Material 应用的一组颜色与几何属性 [TextTheme]。

整体 [Theme] 提供的文本主题 [ThemeData.textTheme] 基于当前语言环境的 [MaterialLocalizations.scriptCategory]，通过合并一个颜色文本主题（[Brightness.light] 主题使用 [black]，[Brightness.dark] 主题使用 [white]）与一个几何文本主题（根据语言环境从 [englishLike]、[dense] 或 [tall] 中选取）来创建。

要查找本地化的文本主题，请使用 `Theme.of(context).textTheme`。

颜色文本主题包括 [blackMountainView]、[whiteMountainView]、[blackCupertino] 和 [whiteCupertino]。Mountain View 主题的 [TextStyle] 基于 Android 上使用的 Roboto 字体。Cupertino 主题基于苹果在 iOS 上使用的 [San Francisco 字体](https://developer.apple.com/design/human-interface-guidelines/typography/)。

提供了两套几何主题：2014 版和 2018 版。2014 版对应 Material Design 规范的原始版本，是默认使用的版本。2018 版对应该规范的第二次迭代，采用了不同的字体大小、字重和字间距取值。

默认情况下，[ThemeData.typography] 为 `Typography.material2014(platform: platform)`，使用的是 [englishLike2014]、[dense2014] 和 [tall2014]。要使用 2018 版文本主题的几何属性，可以通过 [Typography.material2018] 构造函数指定一个值：

```dart
typography: Typography.material2018(platform: platform)
```

另请参阅：

- <https://material.io/design/typography/>
- <https://m3.material.io/styles/typography>

## 构造函数

### new

```dart
Typography({
  TargetPlatform? platform,
  TextTheme? black,
  TextTheme? white,
  TextTheme? englishLike,
  TextTheme? dense,
  TextTheme? tall,
})
```

创建一个 typography 实例。

此构造函数与 [Typography.material2018] 完全相同。

### material2014

```dart
Typography.material2014({
  TargetPlatform? platform = TargetPlatform.android,
  TextTheme? black,
  TextTheme? white,
  TextTheme? englishLike,
  TextTheme? dense,
  TextTheme? tall,
})
```

使用 Material Design 的 2014 版默认值创建一个 typography 实例。

如果 [platform] 为 [TargetPlatform.iOS] 或 [TargetPlatform.macOS]，则 [black] 和 [white] 的默认值分别为 [blackCupertino] 和 [whiteCupertino]。否则为 [blackMountainView] 和 [whiteMountainView]。如果 [platform] 为 null，则必须同时指定 [black] 和 [white]。

[englishLike]、[dense] 和 [tall] 的默认值分别为 [englishLike2014]、[dense2014] 和 [tall2014]。

### material2018

```dart
Typography.material2018({
  TargetPlatform? platform = TargetPlatform.android,
  TextTheme? black,
  TextTheme? white,
  TextTheme? englishLike,
  TextTheme? dense,
  TextTheme? tall,
})
```

使用 Material Design 的 2018 版默认值创建一个 typography 实例。

如果 [platform] 为 [TargetPlatform.iOS] 或 [TargetPlatform.macOS]，则 [black] 和 [white] 的默认值分别为 [blackCupertino] 和 [whiteCupertino]。否则为 [blackMountainView] 和 [whiteMountainView]。如果 [platform] 为 null，则必须同时指定 [black] 和 [white]。

[englishLike]、[dense] 和 [tall] 的默认值分别为 [englishLike2018]、[dense2018] 和 [tall2018]。

### material2021

```dart
Typography.material2021({
  TargetPlatform? platform = TargetPlatform.android,
  ColorScheme colorScheme = const ColorScheme.light(),
  TextTheme? black,
  TextTheme? white,
  TextTheme? englishLike,
  TextTheme? dense,
  TextTheme? tall,
})
```

使用 Material Design 3 的 2021 版默认值创建一个 typography 实例。

如果 [platform] 为 [TargetPlatform.iOS] 或 [TargetPlatform.macOS]，则 [black] 和 [white] 的默认值分别为 [blackCupertino] 和 [whiteCupertino]。否则为 [blackMountainView] 和 [whiteMountainView]。如果 [platform] 为 null，则必须同时指定 [black] 和 [white]。

[englishLike]、[dense] 和 [tall] 的默认值分别为 [englishLike2021]、[dense2021] 和 [tall2021]。

另请参阅：

- <https://m3.material.io/styles/typography>

## 静态属性

### blackCupertino

一个基于 San Francisco 字体、字形为深色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

此主题使用字体名称的 iOS 版本。

### blackHelsinki

一个基于 Roboto 字体、字形为深色的 Material Design 文本主题，并配有在 Linux 上很可能（但不保证）已安装的后备字体。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

### blackMountainView

一个基于 Roboto 字体、字形为深色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

### blackRedmond

一个基于 Segoe UI 字体、字形为深色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

### blackRedwoodCity

一个基于 San Francisco 字体、字形为深色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

此主题使用字体名称的 macOS 版本。

### dense2014

为紧凑型（dense）脚本（如中文、日文和韩文）定义文本几何属性。

### dense2018

为紧凑型（dense）脚本（如中文、日文和韩文）定义文本几何属性。

此版本中的字体大小、字重和字间距与 2018 版 [Material Design 规范](https://material.io/go/design-typography#typography-styles)一致。

### dense2021

为紧凑型（dense）脚本（如中文、日文和韩文）定义文本几何属性。

Material Design 3 规范中不包含"紧凑型"文本主题，此处仅为与 API 保持一致而提供。

### englishLike2014

为 `ScriptCategory.englishLike` 脚本（如英语、法语、俄语等）定义文本几何属性。

### englishLike2018

为 `ScriptCategory.englishLike` 脚本（如英语、法语、俄语等）定义文本几何属性。

此版本中的字体大小、字重和字间距与 [2018 版 Material Design 规范](https://material.io/go/design-typography#typography-styles)一致。

### englishLike2021

为 `ScriptCategory.englishLike` 脚本（如英语、法语、俄语等）定义文本几何属性。

此版本中的字体大小、字重和字间距与 [2021 版 Material Design 3 规范](https://m3.material.io/styles/typography/overview)一致。

### tall2014

为高型（tall）脚本（如波斯语、印地语和泰语）定义文本几何属性。

### tall2018

为高型（tall）脚本（如波斯语、印地语和泰语）定义文本几何属性。

此版本中的字体大小、字重和字间距与 2018 版 [Material Design 规范](https://material.io/go/design-typography#typography-styles)一致。

### tall2021

为高型（tall）脚本（如波斯语、印地语和泰语）定义文本几何属性。

Material Design 3 规范中不包含"高型"文本主题，此处仅为与 API 保持一致而提供。

### whiteCupertino

一个基于 San Francisco 字体、字形为浅色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

此主题使用字体名称的 iOS 版本。

### whiteHelsinki

一个基于 Roboto 字体、字形为浅色的 Material Design 文本主题，后备字体为 DejaVu Sans、Liberation Sans 和 Arial。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

### whiteMountainView

一个基于 Roboto 字体、字形为浅色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

### whiteRedmond

一个基于 Segoe UI 字体、字形为浅色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

### whiteRedwoodCity

一个基于 San Francisco 字体、字形为浅色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。

此主题使用字体名称的 macOS 版本。

## 静态方法

### lerp

```dart
Typography lerp(Typography a, Typography b, double t)
```

在两个 [Typography] 对象之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### black

一个字形为深色的 Material Design 文本主题。

此 [TextTheme] 应提供颜色，但不提供几何属性（字体大小、字重等）。文本主题的几何属性取决于语言环境。要查找本地化的 [TextTheme]，请使用整体 [Theme]，例如：`Theme.of(context).textTheme`。

[englishLike]、[dense] 和 [tall] 文本主题提供特定语言环境的几何属性。

### dense

为紧凑型（dense）脚本（如中文、日文和韩文）定义文本几何属性。

当当前语言环境的 [MaterialLocalizations.scriptCategory] 为 `ScriptCategory.dense` 时，此文本主题会根据整体 [ThemeData.brightness]，与 [black] 或 [white] 合并。

要查找本地化的 [TextTheme]，请使用整体 [Theme]，例如：`Theme.of(context).textTheme`。

### englishLike

为 `ScriptCategory.englishLike` 脚本（如英语、法语、俄语等）定义文本几何属性。

当当前语言环境的 [MaterialLocalizations.scriptCategory] 为 `ScriptCategory.englishLike` 时，此文本主题会根据整体 [ThemeData.brightness]，与 [black] 或 [white] 合并。

要查找本地化的 [TextTheme]，请使用整体 [Theme]，例如：`Theme.of(context).textTheme`。

### tall

为高型（tall）脚本（如波斯语、印地语和泰语）定义文本几何属性。

当当前语言环境的 [MaterialLocalizations.scriptCategory] 为 `ScriptCategory.tall` 时，此文本主题会根据整体 [ThemeData.brightness]，与 [black] 或 [white] 合并。

要查找本地化的 [TextTheme]，请使用整体 [Theme]，例如：`Theme.of(context).textTheme`。

### white

一个字形为浅色的 Material Design 文本主题。

此 [TextTheme] 提供颜色，但不提供几何属性（字体大小、字重等）。文本主题的几何属性取决于语言环境。要查找本地化的 [TextTheme]，请使用整体 [Theme]，例如：`Theme.of(context).textTheme`。

[englishLike]、[dense] 和 [tall] 文本主题提供特定语言环境的几何属性。

## 实例方法

### copyWith

```dart
Typography copyWith({
  TextTheme? black,
  TextTheme? white,
  TextTheme? englishLike,
  TextTheme? dense,
  TextTheme? tall,
})
```

创建此 [Typography] 的一个副本，并用非空的参数值替换给定字段。

### geometryThemeFor

```dart
TextTheme geometryThemeFor(ScriptCategory category)
```

返回 [englishLike]、[dense] 或 [tall] 之一。
