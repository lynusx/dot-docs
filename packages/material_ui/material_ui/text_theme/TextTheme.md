---
title: TextTheme
slug: TextTheme-class
---

Material Design 文本主题。

定义了 Material Design 中各种排版样式（例如 labelLarge、bodySmall）。与其直接创建 [TextTheme]，不如通过 [Typography.black] 或 [Typography.white] 获取实例。

要获取当前的文本主题，请使用当前的 [BuildContext] 调用 [TextTheme.of]，这等价于调用 [Theme.of] 并读取 [ThemeData.textTheme] 属性。

TextTheme 各属性的名称与 [Material Design 规范](https://m3.material.io/styles/typography/tokens) 中的下表一致。

![](https://lh3.googleusercontent.com/Yvngs5mQSjXa_9T4X3JDucO62c5hdZHPDa7qeRH6DsJQvGr_q7EBrTkhkPiQd9OeR1v_Uk38Cjd9nUpP3nevDyHpKWuXSfQ1Gq78bOnBN7sr=s0)

Material Design 排版方案在当前（2021 年）版本的规范（[https://m3.material.io/styles/typography/tokens](https://m3.material.io/styles/typography/tokens)）中发生了重大变化。

**2021** 版规范包含 15 种文本样式：

| NAME | SIZE | HEIGHT | WEIGHT | SPACING | | |----------------|------|---------|---------|----------|-------------| | displayLarge | 57.0 | 64.0 | regular | -0.25 | | | displayMedium | 45.0 | 52.0 | regular | 0.0 | | | displaySmall | 36.0 | 44.0 | regular | 0.0 | | | headlineLarge | 32.0 | 40.0 | regular | 0.0 | | | headlineMedium | 28.0 | 36.0 | regular | 0.0 | | | headlineSmall | 24.0 | 32.0 | regular | 0.0 | | | titleLarge | 22.0 | 28.0 | regular | 0.0 | | | titleMedium | 16.0 | 24.0 | medium | 0.15 | | | titleSmall | 14.0 | 20.0 | medium | 0.1 | | | bodyLarge | 16.0 | 24.0 | regular | 0.5 | | | bodyMedium | 14.0 | 20.0 | regular | 0.25 | | | bodySmall | 12.0 | 16.0 | regular | 0.4 | | | labelLarge | 14.0 | 20.0 | medium | 0.1 | | | labelMedium | 12.0 | 16.0 | medium | 0.5 | | | labelSmall | 11.0 | 16.0 | medium | 0.5 | |

……其中"regular"是 `FontWeight.w400`，"medium"是 `FontWeight.w500`。

2018 版 TextTheme 各属性的名称与 [Material Design 规范](https://material.io/design/typography/the-type-system.html#type-scale) 中的下表基本一致，只有少数例外：规范中称为 H1-H6 的样式，在 API 图表中对应 displayLarge-titleLarge；body1、body2 对应 bodyLarge 和 bodyMedium；caption 现在是 bodySmall；button 是 labelLarge；overline 现在是 labelSmall。

**2018** 版规范包含 13 种文本样式：

| NAME | SIZE | WEIGHT | SPACING | | |----------------|------|---------|----------|-------------| | displayLarge | 96.0 | light | -1.5 | | | displayMedium | 60.0 | light | -0.5 | | | displaySmall | 48.0 | regular | 0.0 | | | headlineMedium | 34.0 | regular | 0.25 | | | headlineSmall | 24.0 | regular | 0.0 | | | titleLarge | 20.0 | medium | 0.15 | | | titleMedium | 16.0 | regular | 0.15 | | | titleSmall | 14.0 | medium | 0.1 | | | bodyLarge | 16.0 | regular | 0.5 | | | bodyMedium | 14.0 | regular | 0.25 | | | bodySmall | 12.0 | regular | 0.4 | | | labelLarge | 14.0 | medium | 1.25 | | | labelSmall | 10.0 | regular | 1.5 | |

……其中"light"是 `FontWeight.w300`，"regular"是 `FontWeight.w400`，"medium"是 `FontWeight.w500`。

默认情况下，文本样式会按照上面列出的 2018 版 Material Design 规范进行初始化。为提供向后兼容性，也可以使用 2014 版规范。

要为 [Theme] 显式配置 2018 版的尺寸、字重和字间距，可以使用 [Typography.material2018] 初始化其 [ThemeData.typography] 值；[Typography] 构造函数默认使用此配置。要为 [Theme] 配置 2014 版的尺寸、字重和字间距，可以使用 [Typography.material2014] 初始化其 [ThemeData.typography] 值。

另请参阅：

- [Typography]，生成适合特定平台的 [TextTheme] 的类。
- [Theme]，Material Design 应用中可全局调整的其他方面，例如配色方案。
- <https://material.io/design/typography/>

## 构造函数

### new

```dart
const TextTheme({
  TextStyle? displayLarge,
  TextStyle? displayMedium,
  TextStyle? displaySmall,
  TextStyle? headlineLarge,
  TextStyle? headlineMedium,
  TextStyle? headlineSmall,
  TextStyle? titleLarge,
  TextStyle? titleMedium,
  TextStyle? titleSmall,
  TextStyle? bodyLarge,
  TextStyle? bodyMedium,
  TextStyle? bodySmall,
  TextStyle? labelLarge,
  TextStyle? labelMedium,
  TextStyle? labelSmall,
})
```

使用给定的值创建一个文本主题。

与其创建新的文本主题，不如考虑使用实现了 Material Design 规范中排版样式的 [Typography.black] 或 [Typography.white]：

<https://material.io/design/typography/#type-scale>

如果确实要创建自己的文本主题，可以考虑以这些预定义主题之一作为 [copyWith] 或 [apply] 的起点。

2018 版样式不能与 2021 版样式混用，此构造函数中只能使用其中一种。2018 版样式已被弃用，最终将被移除。

## 静态方法

### lerp

```dart
TextTheme lerp(TextTheme? a, TextTheme? b, double t)
```

在两个文本主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

### of

```dart
TextTheme of(BuildContext context)
```

环境 [Theme] 的 [ThemeData.textTheme] 属性。

等价于 `Theme.of(context).textTheme`。

另请参阅：

- [TextTheme.primaryOf]，改为返回环境 [Theme] 的 [ThemeData.primaryTextTheme] 属性。

### primaryOf

```dart
TextTheme primaryOf(BuildContext context)
```

环境 [Theme] 的 [ThemeData.primaryTextTheme] 属性。

等价于 `Theme.of(context).primaryTextTheme`。

另请参阅：

- [TextTheme.of]，改为返回环境 [Theme] 的 [ThemeData.textTheme] 属性。

## 实例属性

### bodyLarge

正文样式中最大的一档。

正文样式用于较长的文本段落。

### bodyMedium

正文样式中的中间一档。

正文样式用于较长的文本段落。

[Material] 的默认文本样式。

### bodySmall

正文样式中最小的一档。

正文样式用于较长的文本段落。

### displayLarge

展示样式中最大的一档。

作为屏幕上最大的文本，展示样式仅用于简短、重要的文本或数字，最适合在大屏幕上使用。

### displayMedium

展示样式中的中间一档。

作为屏幕上最大的文本，展示样式仅用于简短、重要的文本或数字，最适合在大屏幕上使用。

### displaySmall

展示样式中最小的一档。

作为屏幕上最大的文本，展示样式仅用于简短、重要的文本或数字，最适合在大屏幕上使用。

### headlineLarge

标题样式中最大的一档。

标题样式比展示样式小，最适合在较小屏幕上用于简短、高强调度的文本。

### headlineMedium

标题样式中的中间一档。

标题样式比展示样式小，最适合在较小屏幕上用于简短、高强调度的文本。

### headlineSmall

标题样式中最小的一档。

标题样式比展示样式小，最适合在较小屏幕上用于简短、高强调度的文本。

### labelLarge

标签样式中最大的一档。

标签样式更小、更偏功能性，用于界面中的组件内文本，或正文内容中非常小的辅助文本，例如说明文字。

用于 [ElevatedButton]、[TextButton] 和 [OutlinedButton] 上的文本。

### labelMedium

标签样式中的中间一档。

标签样式更小、更偏功能性，用于界面中的组件内文本，或正文内容中非常小的辅助文本，例如说明文字。

### labelSmall

标签样式中最小的一档。

标签样式更小、更偏功能性，用于界面中的组件内文本，或正文内容中非常小的辅助文本，例如说明文字。

### titleLarge

标题（title）样式中最大的一档。

标题（title）样式比 headline 样式小，应用于较短、中等强调度的文本。

### titleMedium

标题（title）样式中的中间一档。

标题（title）样式比 headline 样式小，应用于较短、中等强调度的文本。

### titleSmall

标题（title）样式中最小的一档。

标题（title）样式比 headline 样式小，应用于较短、中等强调度的文本。

## 实例方法

### apply

```dart
TextTheme apply({
  String? fontFamily,
  List<String>? fontFamilyFallback,
  String? package,
  double fontSizeFactor = 1.0,
  double fontSizeDelta = 0.0,
  double letterSpacingFactor = 1.0,
  double letterSpacingDelta = 0.0,
  double wordSpacingFactor = 1.0,
  double wordSpacingDelta = 0.0,
  double heightFactor = 1.0,
  double heightDelta = 0.0,
  Color? displayColor,
  Color? bodyColor,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
})
```

创建此文本主题的副本，并在每个独立的文本样式中替换给定字段。

`displayColor` 应用于 [displayLarge]、[displayMedium]、[displaySmall]、[headlineLarge]、[headlineMedium] 和 [bodySmall]。`bodyColor` 应用于其余的文本样式。

可以考虑以实现了 Material Design 规范中排版样式的 [Typography.black] 或 [Typography.white] 作为起点。

### copyWith

```dart
TextTheme copyWith({
  TextStyle? displayLarge,
  TextStyle? displayMedium,
  TextStyle? displaySmall,
  TextStyle? headlineLarge,
  TextStyle? headlineMedium,
  TextStyle? headlineSmall,
  TextStyle? titleLarge,
  TextStyle? titleMedium,
  TextStyle? titleSmall,
  TextStyle? bodyLarge,
  TextStyle? bodyMedium,
  TextStyle? bodySmall,
  TextStyle? labelLarge,
  TextStyle? labelMedium,
  TextStyle? labelSmall,
})
```

创建此文本主题的副本，并将给定字段替换为新值。

可以考虑以实现了 Material Design 规范中排版样式的 [Typography.black] 或 [Typography.white] 作为起点。

<callout-box>

```dart
/// 一个组件，为其后代设置环境主题的标题文本颜色，
/// 同时保留环境主题的其他属性不变。
class TitleColorThemeCopy extends StatelessWidget {
  const TitleColorThemeCopy({super.key, required this.titleColor, required this.child});

  final Color titleColor;
  final Widget child;

  @override
  Widget build(BuildContext context) {
    final ThemeData theme = Theme.of(context);
    return Theme(
      data: theme.copyWith(
        textTheme: theme.textTheme.copyWith(
          titleLarge: theme.textTheme.titleLarge!.copyWith(
            color: titleColor,
          ),
        ),
      ),
      child: child,
    );
  }
}
```

</callout-box>

另请参阅：

- 当想要合并 TextTheme 的所有字段而不是单个字段时，请使用 [merge] 而不是 [copyWith]。

### merge

```dart
TextTheme merge(TextTheme? other)
```

创建一个新的 [TextTheme]，其中此对象的每个文本样式都与 `other` 对象中匹配的文本样式合并。

合并操作通过对本主题与 [other] 主题中每一对对应的文本样式调用 [TextStyle.merge] 完成，并受 [TextStyle.inherit] 标志的值影响。更多细节请参阅 [TextStyle.merge] 和 [TextStyle.inherit] 的文档。

如果此主题或 `other` 主题中存在为 null 的成员，则使用非 null 的那一个（如果有）。如果 `other` 主题本身为 null，则原样返回此 [TextTheme]。如果两者都设置了值，则使用 [TextStyle.merge] 合并这些值。

当一个 [TextTheme] 定义了一组属性，而另一个定义了不同的一组属性时，例如一个文本主题中定义了颜色、另一个中定义了字号，或者当一个 [TextTheme] 只定义了部分字段，而你想通过与默认主题合并来定义其余字段时，此方法特别有用。

<callout-box>

```dart
/// 一个组件，为其后代设置环境主题的标题文本颜色，
/// 同时保留环境主题的其他属性不变。
class TitleColorTheme extends StatelessWidget {
  const TitleColorTheme({super.key, required this.child, required this.titleColor});

  final Color titleColor;
  final Widget child;

  @override
  Widget build(BuildContext context) {
    ThemeData theme = Theme.of(context);
    // 这个 partialTheme 是不完整的：只定义了标题样式。
    // 如果直接用 partialTheme 替换 theme.textTheme，
    // 虽然能设置标题，但其他一切都会变为 null，这没有太大用处，
    // 因此将其与现有主题合并，以保留其他样式原有的定义。
    final TextTheme partialTheme = TextTheme(titleLarge: TextStyle(color: titleColor));
    theme = theme.copyWith(textTheme: theme.textTheme.merge(partialTheme));
    return Theme(data: theme, child: child);
  }
}
```

</callout-box>

另请参阅：

- 当希望覆盖 [TextTheme] 中的单个字段，而不是合并两个 [TextTheme] 的所有字段时，请使用 [copyWith] 而不是 [merge]。
