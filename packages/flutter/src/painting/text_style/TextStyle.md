---
title: TextStyle
slug: TextStyle-class
---

一个不可变的样式，用于描述如何格式化和绘制文本。

{@youtube 560 315 https://www.youtube.com/watch?v=1z6YP7YmvwA}

### 加粗

{@tool snippet}
此处，[Text] 组件中的一行文本被赋予了一个特定的样式覆盖。该样式会由 [Text] 组件与周围环境的 [DefaultTextStyle] 混合。

![以这种方式应用样式会生成加粗文本。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_style_bold.png)

```dart
const Text(
  'No, we need bold strokes. We need this plan.',
  style: TextStyle(fontWeight: FontWeight.bold),
)
```

{@end-tool}

### 斜体

{@tool snippet}
与前一个示例类似，[Text] 组件被赋予了一个特定的样式覆盖，该样式会隐式地与周围环境的 [DefaultTextStyle] 混合。

![这会生成斜体文本。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_style_italics.png)

```dart
const Text(
  "Welcome to the present, we're running a real nation.",
  style: TextStyle(fontStyle: FontStyle.italic),
)
```

{@end-tool}

### 不透明度与颜色

此处每一行文本的不透明度依次递增。基础颜色为 [Colors.black]，并使用 [Color.withOpacity] 创建具有所需不透明度的派生颜色。由于 [RichText] 不会自动使用周围环境的 [DefaultTextStyle]，因此此 [RichText] 组件的根 [TextSpan] 被显式赋予了该样式。内部的 [TextStyle] 对象会隐式地与父级 [TextSpan] 的 [TextSpan.style] 混合。

如果指定了 [color]，则 [foreground] 必须为 null，反之亦然。[color] 会被当作 `Paint()..color = color` 的简写形式处理。

如果指定了 [backgroundColor]，则 [background] 必须为 null，反之亦然。[backgroundColor] 会被当作 `background: Paint()..color = backgroundColor` 的简写形式处理。

![这会生成三行颜色由浅到深的文本。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_style_opacity_and_color.png)

```dart
RichText(
  text: TextSpan(
    style: DefaultTextStyle.of(context).style,
    children: <TextSpan>[
      TextSpan(
        text: "You don't have the votes.\n",
        style: TextStyle(color: Colors.black.withValues(alpha: 0.6)),
      ),
      TextSpan(
        text: "You don't have the votes!\n",
        style: TextStyle(color: Colors.black.withValues(alpha: 0.8)),
      ),
      TextSpan(
        text: "You're gonna need congressional approval and you don't have the votes!\n",
        style: TextStyle(color: Colors.black.withValues(alpha: 1.0)),
      ),
    ],
  ),
)
```

### 大小

{@tool snippet}
在此示例中，周围环境的 [DefaultTextStyle] 被显式操作，以获得一个将默认字体大小加倍的 [TextStyle]。

![这会生成比正常字体大两倍的文本。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_style_size.png)

```dart
Text(
  "These are wise words, enterprising men quote 'em.",
  style: DefaultTextStyle.of(context).style.apply(fontSizeFactor: 2.0),
)
```

{@end-tool}

### 行高

默认情况下，文本会按照字体定义的行高进行布局。由字体度量定义的行高可能比字体大小更高或更矮。[height] 属性允许以 [fontSize] 的倍数手动调整行高。对于大多数字体来说，将 [height] 设置为 1.0 与省略此属性或将其设为 null 并不相同。下图说明了字体度量定义的行高与 `height: 1.0` 所产生的行高（也称为 EM 方块）之间的区别：

![使用字体度量定义的行高时，行与行之间会留有适合该字体的空间；而 EM 方块只是容纳大多数字符所需的高度。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_diagram.png)

{@tool snippet}
[height] 属性可用于更改行高。此处将行高设置为字体大小的 5 倍，使文本间距非常宽松。由于 `fontSize` 设置为 10，该行的最终高度为 50 像素。

```dart
const Text(
  'Ladies and gentlemen, you coulda been anywhere in the world tonight, but you’re here with us in New York City.',
  style: TextStyle(height: 5, fontSize: 10),
)
```

{@end-tool}

以下是 `TextStyle.height` 不同取值所产生行高的示例：

![由于显式行高是作为字体度量定义的行高的比例因子应用的，随着高度增大，文本上方的间距会比下方的间距增长得更快。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_comparison_diagram.png)

要在段落层级进一步控制行高，请参阅 [StrutStyle]。

### 行距的分配与裁剪

[行距（Leading）](https://en.wikipedia.org/wiki/Leading) 是相邻行字形之间的垂直空间。从数值上讲，它等于行高（见上一节）减去字体的上行高度和下行高度。如果 [height] 足够小，行距甚至可能为负值。

当 [height] 乘数为 null 时，`leading`（行距）及其分配方式取决于字体的[度量信息](https://en.wikipedia.org/wiki/Typeface#Font_metrics)。当指定了 [height] 乘数时，可以通过 [leadingDistribution] 和 [TextPainter.textHeightBehavior] 配置具体行为。

![在配置 1 中，行高按字体的上行高度和下行高度的比例，由字母基线进行分割；在配置 3 中，字形大致在行高范围内居中；配置 2 与配置 1 类似，只是文本顶部参考线与字体的上行高度处于同一行](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_breakdown.png)

上图对比展示了不同 [leadingDistribution] 和 [TextPainter.textHeightBehavior] 组合的效果。

- 配置 1：默认配置。[leadingDistribution] 设置为 [TextLeadingDistribution.proportional]。
- 配置 2：与配置 1 相同，只是 [TextHeightBehavior.applyHeightToFirstAscent] 设置为 false。
- 配置 3：[leadingDistribution] 设置为 [TextLeadingDistribution.even]。
- 配置 4：与配置 3 相同，只是 [TextHeightBehavior.applyHeightToLastDescent] 设置为 false。

[leadingDistribution] 属性控制行距在文本上方和下方如何分配。使用 [TextLeadingDistribution.proportional]（配置 1）时，`Top Leading : Bottom Leading = Font Ascent : Font Descent`，这也意味着字母基线会按字体上行高度与下行高度的比例，将行高分为两部分。使用 [TextLeadingDistribution.even]（配置 3）时，`Top Leading` 等于 `Bottom Leading`，字形会大致在分配到的行高范围内居中。

[TextPainter.textHeightBehavior] 是一个在段落层级控制行距的属性。`applyHeightToFirstAscent` 属性会在 [height] 和 [leadingDistribution] **之后**应用。将其设置为 false 会在文本框位于首行时，将其 "Top Leading"（顶部行距）裁剪至与字体的上行高度一致（见配置 2）。类似地，将 `applyHeightToLastDescent` 设置为 false，会将文本末行的 "Bottom Leading"（底部行距）缩减为 0（配置 4）。

### 波浪红色下划线配黑色文本

{@tool snippet}
样式可以组合使用。在此示例中，拼写错误的单词以黑色文本绘制，并用波浪形红色下划线标注，以指示拼写错误。（其余部分按 Flutter 默认文本样式绘制，而非周围环境的 [DefaultTextStyle]，因为没有给出显式样式，且 [RichText] 不会自动使用周围环境的 [DefaultTextStyle]。）

![](https://flutter.github.io/assets-for-api-docs/assets/painting/text_style_wavy_red_underline.png)

```dart
RichText(
  text: const TextSpan(
    text: "Don't tax the South ",
    children: <TextSpan>[
      TextSpan(
        text: 'cuz',
        style: TextStyle(
          color: Colors.black,
          decoration: TextDecoration.underline,
          decorationColor: Colors.red,
          decorationStyle: TextDecorationStyle.wavy,
        ),
      ),
      TextSpan(
        text: ' we got it made in the shade',
      ),
    ],
  ),
)
```

{@end-tool}

### 边框与描边（前景）

{@tool snippet}
要创建带边框的文本，应提供一个 [Paint.style] 设置为 [PaintingStyle.stroke] 的 [Paint] 作为 [foreground] 颜料。以下示例使用 [Stack] 生成描边加填充的效果。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/text_border.png)

```dart
Stack(
  children: <Widget>[
    // 用描边文本作为边框。
    Text(
      'Greetings, planet!',
      style: TextStyle(
        fontSize: 40,
        foreground: Paint()
          ..style = PaintingStyle.stroke
          ..strokeWidth = 6
          ..color = Colors.blue[700]!,
      ),
    ),
    // 用纯色文本作为填充。
    Text(
      'Greetings, planet!',
      style: TextStyle(
        fontSize: 40,
        color: Colors.grey[300],
      ),
    ),
  ],
)
```

{@end-tool}

### 渐变（前景）

{@tool snippet}
[foreground] 属性还允许将渐变等效果应用于文本。此处我们提供了一个带有 [Gradient] 着色器的 [Paint]。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/text_gradient.png)

```dart
Text(
  'Greetings, planet!',
  style: TextStyle(
    fontSize: 40,
    foreground: Paint()
      ..shader = ui.Gradient.linear(
        const Offset(0, 20),
        const Offset(150, 20),
        <Color>[
          Colors.red,
          Colors.yellow,
        ],
      )
  ),
)
```

{@end-tool}

### 自定义字体

自定义字体可以在 `pubspec.yaml` 文件中声明，如下所示：

```yaml
flutter:
  fonts:
    - family: Raleway
      fonts:
        - asset: fonts/Raleway-Regular.ttf
        - asset: fonts/Raleway-Medium.ttf
          weight: 500
        - asset: assets/fonts/Raleway-SemiBold.ttf
          weight: 600
     - family: Schyler
       fonts:
         - asset: fonts/Schyler-Regular.ttf
         - asset: fonts/Schyler-Italic.ttf
           style: italic
```

`family` 属性用于确定字体名称，可在 [fontFamily] 参数中使用。`asset` 属性是字体文件的路径，相对于 `pubspec.yaml` 文件。`weight` 属性以介于 100 到 900 之间、100 的整数倍表示文件中字形轮廓的粗细，对应 [FontWeight] 类，可在 [fontWeight] 参数中使用。`style` 属性指定文件中的轮廓是 `italic`（斜体）还是 `normal`（正常），对应 [FontStyle] 类，可在 [fontStyle] 参数中使用。

要选择自定义字体，请使用 [fontFamily] 参数创建 [TextStyle]，如下例所示：

{@tool snippet}
![](https://flutter.github.io/assets-for-api-docs/assets/painting/text_style_custom_fonts.png)

```dart
const TextStyle(fontFamily: 'Raleway')
```

{@end-tool}

要使用某个包中定义的字体族，必须提供 `package` 参数。例如，假设上述字体声明位于应用所依赖的名为 `my_package` 的包的 `pubspec.yaml` 中，则创建 TextStyle 的方式如下：

```dart
const TextStyle(fontFamily: 'Raleway', package: 'my_package')
```

如果该包内部也使用了它自己定义的字体，在创建文本样式时仍应像上例一样指定 `package` 参数。

包也可以在不在其 `pubspec.yaml` 中声明字体的情况下提供字体文件，此时这些文件应放在包的 `lib/` 文件夹中。这些字体文件不会自动打包进应用，应用可以在声明字体时选择性地使用它们。假设名为 `my_package` 的包中有：

lib/fonts/Raleway-Medium.ttf

那么应用可以像下例这样声明字体：

```yaml
flutter:
  fonts:
    - family: Raleway
      fonts:
        - asset: assets/fonts/Raleway-Regular.ttf
        - asset: packages/my_package/fonts/Raleway-Medium.ttf
          weight: 500
```

这里的 `lib/` 是隐含的，因此不应包含在资源路径中。

在这种情况下，由于应用本地定义了字体，创建 TextStyle 时无需 `package` 参数：

{@tool snippet}

```dart
const TextStyle(fontFamily: 'Raleway')
```

{@end-tool}

#### 支持的字体格式

Flutter 目前支持的字体格式：

- `.ttc`
- `.ttf`
- `.otf`

Flutter 并非在所有平台上都支持 `.woff` 和 `.woff2` 字体。

### 自定义字体回退

可以提供一个自定义的 [fontFamilyFallback] 列表。该列表应是按尝试顺序排列的字体族名称字符串有序列表。

只有当所请求的字形不存在于 [fontFamily] 中时，才会使用 [fontFamilyFallback] 中的字体。

回退顺序为：

- [fontFamily]
- [fontFamilyFallback] 中从第一个到最后一个的顺序。
- 系统回退字体，具体因平台而异。

最终使用的字形始终是按回退顺序找到的第一个匹配版本。

[fontFamilyFallback] 属性常用于为多语言文本片段指定不同的字体族，以及为表情符号等字形指定单独的字体。

{@tool snippet}
在以下示例中，任何在 `Raleway` 字体中不存在的字形，会先尝试用 `Noto Sans CJK SC` 解析，然后再尝试用 `Noto Color Emoji`：

```dart
const TextStyle(
  fontFamily: 'Raleway',
  fontFamilyFallback: <String>[
    'Noto Sans CJK SC',
    'Noto Color Emoji',
  ],
)
```

{@end-tool}

如果所有自定义回退字体族都已尝试完毕仍未找到匹配项，或者没有提供自定义回退，则会使用平台字体回退。

### 平台字体不一致的问题

默认情况下，字体会因平台而异。

- `Android`、`Fuchsia` 和 `Linux` 的默认字体族为 `Roboto`。
- `iOS` 的默认字体族为 `SF Pro Display`/`SF Pro Text`。
- `MacOS` 的默认字体族为 `.AppleSystemUIFont`。
- `Windows` 的默认字体族为 `Segoe UI`。

由于 Flutter 对默认字体的发现依赖于设备上存在的字体，因此不能保证所有默认字体在各设备上都可用或保持一致。

一个已知的例子是，三星设备内置的 CJK 字体行间距比 Android 默认字体更小。这导致在未指定自定义字体的情况下，三星设备上显示的文本行间距会比其他 Android 设备更紧凑。

为避免这种情况，如果应用需要绝对一致的字体表现，应指定自定义字体。

另请参阅：

- [Text]，用于以单一样式显示文本的组件。
- [DefaultTextStyle]，用于为 [Text] 组件指定默认文本样式的组件，通过 [TextStyle] 进行配置。
- [RichText]，用于显示混合样式段落文本的组件。
- [TextSpan]，用于包装 [TextStyle] 以便将其传给 [RichText] 的类。
- [TextStyle](https://api.flutter.dev/flutter/dart-ui/TextStyle-class.html)，[dart:ui] 库中的类。
- Cookbook（速查手册）：[使用自定义字体](https://docs.flutter.dev/cookbook/design/fonts)
- Cookbook（速查手册）：[使用主题共享颜色和字体样式](https://docs.flutter.dev/cookbook/design/themes)

## 构造函数

### new

```dart
const TextStyle({
  bool inherit = true,
  Color? color,
  Color? backgroundColor,
  double? fontSize,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  double? letterSpacing,
  double? wordSpacing,
  TextBaseline? textBaseline,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  Locale? locale,
  Paint? foreground,
  Paint? background,
  List<Shadow>? shadows,
  List<FontFeature>? fontFeatures,
  List<FontVariation>? fontVariations,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
  double? decorationThickness,
  String? debugLabel,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  String? package,
  TextOverflow? overflow,
})
```

创建一个文本样式。

如果字体族定义在某个包中，`package` 参数必须非空。它会与 `fontFamily` 参数结合，用于设置 [fontFamily] 属性。

在 Apple 设备上，字符串 'CupertinoSystemText' 和 'CupertinoSystemDisplay' 会在 [fontFamily] 中被用作 Apple 系统字体的代理。它们目前分别重定向到 SF Pro Text 和 SF Pro Display 的等价字体。'CupertinoSystemText' 适用于 20 磅以下的字体，而 'CupertinoSystemDisplay' 推荐用于 20 磅及以上的字体。在非 Apple 平台上使用时，这些字符串将改为返回常规回退字体族。

## 静态方法

### lerp

```dart
TextStyle? lerp(TextStyle? a, TextStyle? b, double t)
```

在两个文本样式之间进行插值，用于动画过渡效果。

如果两个样式没有指定相同的字段，插值效果就不会理想。此时，为了保持插值过渡的平滑，对于颜色等可插值字段，实现会在整个过渡过程中使用非空值（例如，如果一个 [TextStyle] 指定了 `fontSize` 而另一个没有，返回的 [TextStyle] 会使用指定了该值的那个 [TextStyle] 的 `fontSize`，无论 `t` 取何值）。

如果给定的两个 [TextStyle] 的 [inherit] 值不同，且某个可插值字段在两个 [TextStyle] 中都缺失，此方法会抛出异常，因为这可能导致过渡效果跳变。

{@macro dart.ui.shadow.lerp}

如果 `a` 或 `b` 中任意一个指定了 [foreground]，两者都会被视为具有 [foreground] 颜料（必要时会基于 [color] 属性创建一个新的 [Paint]）。

如果 `a` 或 `b` 中任意一个指定了 [background]，两者都会被视为具有 [background] 颜料（必要时会基于 [backgroundColor] 属性创建一个新的 [Paint]）。

## 实例属性

### background

绘制为文本背景的颜料。

如果多个文本样式使用相同的颜料设置创建，理想情况下应对该值进行缓存并复用，否则每次都会看起来像样式发生了变化，从而导致框架中出现不必要的更新。

如果指定了 [backgroundColor]，此值必须为 null。[backgroundColor] 属性是 `background: Paint()..color = backgroundColor` 的简写形式。

在 [merge]、[apply] 和 [lerp] 中，[backgroundColor] 与 [background] 的设置发生冲突时，以 [background] 为准——即如果一处指定了 [background]，它会优先于另一处的 [backgroundColor]。

### backgroundColor

用作文本背景的颜色。

如果指定了 [background]，此值必须为 null。[backgroundColor] 属性是 `background: Paint()..color = backgroundColor` 的简写形式。

在 [merge]、[apply] 和 [lerp] 中，[backgroundColor] 与 [background] 的设置发生冲突时，以 [background] 为准——即如果一处指定了 [background]，它会优先于另一处的 [color]。

### color

绘制文本时使用的颜色。

如果指定了 [foreground]，此值必须为 null。[color] 属性是 `Paint()..color = color` 的简写形式。

在 [merge]、[apply] 和 [lerp] 中，[color] 与 [foreground] 的设置发生冲突时，以 [foreground] 为准——即如果一处指定了 [foreground]，它会优先于另一处的 [color]。

### debugLabel

此文本样式的可读描述。

此属性仅在调试构建中保留。

在合并（[merge]）、复制（[copyWith]）、使用 [apply] 修改或插值（[lerp]）时，结果样式的标签会带有原始样式的调试标签标记，有助于追溯特定文本样式的来源。

使用 `==` 或 [compareTo] 比较文本样式时不会考虑此属性，且此属性不影响 [hashCode]。

### decoration

在文本附近绘制的装饰（例如下划线）。

可使用 [TextDecoration.combine] 应用多种装饰。

### decorationColor

绘制文本装饰时使用的颜色。

### decorationStyle

绘制文本装饰时使用的样式（例如虚线）。

### decorationThickness

装饰描边的粗细，以字体定义粗细的倍数表示。

字体为 [decoration] 提供了一个基础描边宽度，该宽度会随 [fontSize] 缩放。此属性可用于在不改变 [fontSize] 的情况下，获得更细或更粗的装饰描边。例如，[decorationThickness] 为 2.0 会绘制出粗细是字体定义装饰粗细两倍的装饰线。

{@tool snippet}
要实现加粗的删除线效果，可以为装饰应用更粗的描边。

```dart
const Text(
  'This has a very BOLD strike through!',
  style: TextStyle(
    decoration: TextDecoration.lineThrough,
    decorationThickness: 2.85,
  ),
)
```

{@end-tool}

{@tool snippet}
通过使用小于 1.0 的 [decorationThickness]，可以应用一种非常细微的波浪形下划线（也许适用于拼写错误的单词）。

```dart
const Text(
  'oopsIforgottousespaces!',
  style: TextStyle(
    decoration: TextDecoration.underline,
    decorationStyle: TextDecorationStyle.wavy,
    decorationColor: Colors.red,
    decorationThickness: 0.5,
  ),
)
```

{@end-tool}

默认的 [decorationThickness] 为 1.0，此时会使用字体的基础描边粗细/宽度。

### fontFamily

绘制文本时使用的字体名称（例如 Roboto）。

如果该字体定义在某个包中，此值会带有 'packages/package_name/' 前缀（例如 'packages/cool_fonts/Roboto'）。当提供了 `package` 参数时，构造函数会自动添加此前缀。

[fontFamily] 中提供的值会作为查找字形时优先使用/首选的字体族，随后依次是 [fontFamilyFallback] 中的字体族。当 [fontFamily] 为 null 或未提供时，[fontFamilyFallback] 中的第一个值会作为优先使用/首选的字体族。当两者都未提供时，则使用默认的平台字体。

在 Apple 设备上运行时，字符串 'CupertinoSystemText' 和 'CupertinoSystemDisplay' 会被用作 Apple 系统字体的代理。它们目前分别重定向到 SF Pro Text 和 SF Pro Display 的等价字体。'CupertinoSystemText' 适用于 20 磅以下的字体，而 'CupertinoSystemDisplay' 推荐用于 20 磅及以上的字体。在非 Apple 平台上使用时，这些字符串将改为返回常规回退字体族。

### fontFamilyFallback

无 setter
当某个字形在优先级更高的字体族中找不到时，用于回退的字体族有序列表。

[fontFamily] 中提供的值会作为查找字形时优先使用/首选的字体族，随后依次是 [fontFamilyFallback] 中的字体族。如果所有字体族都已尝试完毕仍未找到匹配项，则会改用默认的平台字体族。

当 [fontFamily] 为 null 或未提供时，[fontFamilyFallback] 中的第一个值会作为优先使用/首选的字体族。当两者都未提供时，则使用默认的平台字体。为此属性提供空列表或 null 等同于省略此属性。

例如，如果某个字形在 [fontFamily] 中找不到，就会依次在 [fontFamilyFallback] 中的每个字体族中搜索，直到找到为止。如果仍未找到，则会在该位置绘制一个方框。

如果该字体定义在某个包中，列表中每个字体族都会带有 'packages/package_name/' 前缀（例如 'packages/cool_fonts/Roboto'）。包名应通过构造函数中的 `package` 参数提供。

### fontFeatures

一个 [FontFeature] 列表，影响字体选择字形的方式。

有些字体支持同一字符的多种渲染变体。例如，某个字体可能同时提供比例数字和表格数字，或者提供带斜线和不带斜线的数字零。[FontFeature] 可用于选择渲染时使用哪个变体。

字体特性不会被 [lerp] 插值。

另请参阅：

- [fontVariations]，用于具有连续参数的字体特性。

### fontSize

绘制文本时使用的字体大小（以逻辑像素为单位）。

指定的值与底层字体的 [EM 方块](https://fonts.google.com/knowledge/glossary/em) 尺寸相匹配，但通常并不精确等于该字体中字形的高度或宽度。

绘制过程中，[fontSize] 会乘以当前的 `textScaleFactor`，以便用户通过增大字号来提升文本的可读性。

如果 [fontSize] 设置为 null，[getParagraphStyle] 方法默认使用 14 逻辑像素。

### fontStyle

绘制字母时使用的字体变体（例如斜体）。

### fontVariations

一个 [FontVariation] 列表，影响可变字体的渲染方式。

有些字体是可变字体，可以根据可自定义属性的取值生成多种字形。例如，某个可变字体可能有一个字重轴，可设置为 1 到 1000 之间的值。[FontVariation] 可用于选择这些设计轴的取值。

例如，要控制 Roboto Slab 可变字体（https://fonts.google.com/specimen/Roboto+Slab）的字重轴：

```dart
const TextStyle(
  fontFamily: 'RobotoSlab',
  fontVariations: <FontVariation>[FontVariation('wght', 900.0)]
)
```

字体变体可以通过 [lerp] 进行插值。当两个 [TextStyle] 对象以相同顺序指定了相同的字体变体轴时，插值速度最快。请参阅 [lerpFontVariations]。

另请参阅：

- [fontFeatures]，用于具有离散取值的字体变体。

### fontWeight

绘制文本时使用的字体粗细（例如加粗）。

### foreground

绘制为文本前景的颜料。

如果多个文本样式使用相同的颜料设置创建，理想情况下应对该值进行缓存并复用，否则每次都会看起来像样式发生了变化，从而导致框架中出现不必要的更新。

如果指定了 [color]，此值必须为 null。[color] 属性是 `Paint()..color = color` 的简写形式。

在 [merge]、[apply] 和 [lerp] 中，[color] 与 [foreground] 的设置发生冲突时，以 [foreground] 为准——即如果一处指定了 [foreground]，它会优先于另一处的 [color]。

### height

此文本片段的高度，以字体大小的倍数表示。

当 [height] 为 [kTextHeightNone] 时，行高将直接由字体的度量信息决定，可能与 fontSize 不同。否则，该文本片段的行高会是 [fontSize] 的倍数，精确为 `fontSize * height` 逻辑像素高。

对于大多数字体来说，将 [height] 设置为 1.0 与将其设置为 [kTextHeightNone] 并不相同，因为 [fontSize] 设置的是 EM 方块的高度，这与字体提供的行高度量并不相同。下图说明了字体度量定义的行高与 `height: 1.0` 所产生的行高（即构成 EM 方块的上下边界）之间的区别：

![使用字体度量定义的行高时，行与行之间会留有适合该字体的空间；而 EM 方块只是容纳大多数字符所需的高度。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_diagram.png)

以下是 `TextStyle.height` 不同取值所产生行高的示例：

![由于显式行高是作为字体度量定义的行高的比例因子应用的，随着高度增大，文本上方的间距会比下方的间距增长得更快。](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_comparison_diagram.png)

要在段落层级进一步控制行高，请参阅 [StrutStyle] 和 [TextHeightBehavior]。

### inherit

此 [TextStyle] 中的 null 值是否可以通过 [merge] 被另一个 [TextStyle] 中的对应值替换。

[merge] 操作不满足交换律：方法参数的 [inherit] 值决定了两个 [TextStyle] 能否被组合在一起。如果该值为 false，方法会直接返回参数中的 [TextStyle]；否则允许进行组合，返回的 [TextStyle] 会继承方法接收者的 [inherit] 值。

此属性不影响 [InlineSpan] 树中的文本样式继承：无论其 [inherit] 值为何，一个 [InlineSpan] 中未指定的字段都会与其祖先 [InlineSpan] 的对应字段合并。

没有显式值、也没有其他默认值可回退的属性将恢复为默认值：白色、14 像素字号、无衬线字体。

另请参阅：

- [TextStyle.merge]，可用于组合两个 [TextStyle] 的属性。

### leadingDistribution

[height] 乘数所增加的垂直空间应如何分配在文本上方和下方。

当指定了非空的 [height] 时，在容纳文本字形之后，分配到的行高中剩余的垂直空间会根据 [leadingDistribution] 属性分配到文本上方和下方。示例请参阅 [TextStyle] 类的文档。

当 [height] 为 null 时，[leadingDistribution] 不会影响文本布局。

默认值为 null，此时会遵循段落 `ParagraphStyle.textHeightBehavior` 的 [leadingDistribution] 设置。

### letterSpacing

每个字母之间添加的间距量（以逻辑像素为单位）。可使用负值使字母更靠近。

### locale

用于选择特定地区字形的区域设置。

此属性很少被设置。通常，用于选择特定地区字形的 locale 是由文本组件的 [BuildContext] 通过 `Localizations.localeOf(context)` 定义的，例如 [RichText] 就是这样定义其 locale 的。不过，富文本组件的各个 [TextSpan] 也可以指定带有不同显式 locale 的文本样式，以便为每个文本片段选择不同地区的字形。

### overflow

视觉文本溢出应如何处理。

### shadows

一个将绘制在文本下方的 [Shadow] 列表。

支持多个阴影，以模拟来自多个光源的光照效果。

阴影的顺序会产生不同的透明度效果，因此顺序必须一致，[TextStyle] 才会被视为等价。

### textBaseline

此文本片段应与其父文本片段对齐的公共基线；对于根文本片段，则是与行框对齐的基线。

### wordSpacing

在每个空白字符序列处（即每个单词之间）添加的间距量（以逻辑像素为单位）。可使用负值使单词更靠近。

## 实例方法

### apply

```dart
TextStyle apply({
  Color? color,
  Color? backgroundColor,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
  double decorationThicknessFactor = 1.0,
  double decorationThicknessDelta = 0.0,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  double fontSizeFactor = 1.0,
  double fontSizeDelta = 0.0,
  int fontWeightDelta = 0,
  FontStyle? fontStyle,
  double letterSpacingFactor = 1.0,
  double letterSpacingDelta = 0.0,
  double wordSpacingFactor = 1.0,
  double wordSpacingDelta = 0.0,
  double heightFactor = 1.0,
  double heightDelta = 0.0,
  TextBaseline? textBaseline,
  TextLeadingDistribution? leadingDistribution,
  Locale? locale,
  List<Shadow>? shadows,
  List<FontFeature>? fontFeatures,
  List<FontVariation>? fontVariations,
  String? package,
  TextOverflow? overflow,
})
```

创建此文本样式的副本，替换或更改指定的属性。

非数值属性 [color]、[fontFamily]、[decoration]、[decorationColor] 和 [decorationStyle] 会被替换为新值。

如果 [foreground] 非空，则优先于 [color]；如果 [background] 非空，则优先于 [backgroundColor]。

数值属性会先乘以给定的因子，然后再加上给定的增量。

例如，`style.apply(fontSizeFactor: 2.0, fontSizeDelta: 1.0)` 会返回一个 [fontSize] 为 `style.fontSize * 2.0 + 1.0` 的 [TextStyle]。

对于 [fontWeight]，增量会应用于 [FontWeight] 枚举的索引值，因此例如对 [fontWeight] 为 [FontWeight.w500] 的 `style` 应用 `style.apply(fontWeightDelta: -2)`，会返回一个 [FontWeight] 为 [FontWeight.w300] 的 [TextStyle]。

如果底层值为 null，则不得指定对应的因子和/或增量。此外，如果 [height] 为 [kTextHeightNone]，此方法不会修改它。

如果此对象上指定了 [foreground]，那么在此处应用 [color] 不会产生任何效果；同样，如果此对象上指定了 [background]，在此处应用 [backgroundColor] 也不会产生任何效果。

### compareTo

```dart
RenderComparison compareTo(TextStyle other)
```

按对渲染造成的影响程度，描述此样式与另一个样式之间的差异。

另请参阅：

- [TextSpan.compareTo]，对整个 [TextSpan] 执行相同的操作。

### copyWith

```dart
TextStyle copyWith({
  bool? inherit,
  Color? color,
  Color? backgroundColor,
  double? fontSize,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  double? letterSpacing,
  double? wordSpacing,
  TextBaseline? textBaseline,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  Locale? locale,
  Paint? foreground,
  Paint? background,
  List<Shadow>? shadows,
  List<FontFeature>? fontFeatures,
  List<FontVariation>? fontVariations,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
  double? decorationThickness,
  String? debugLabel,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  String? package,
  TextOverflow? overflow,
})
```

创建此文本样式的副本，但将给定字段替换为新值。

[color] 和 [foreground] 中必须有一个为 null；如果此对象指定了 [foreground]，它会优先于任何 color 参数。

[backgroundColor] 和 [background] 中必须有一个为 null；如果此对象指定了 [background]，它会优先于任何 backgroundColor 参数。

### debugFillProperties

```dart
void debugFillProperties(
  DiagnosticPropertiesBuilder properties, {
  String prefix = '',
})
```

override
添加所有属性，并为属性名称加上可选的 `prefix` 前缀。

### getParagraphStyle

```dart
ui.ParagraphStyle getParagraphStyle({
  TextAlign? textAlign,
  TextDirection? textDirection,
  TextScaler textScaler = TextScaler.noScaling,
  String? ellipsis,
  int? maxLines,
  TextHeightBehavior? textHeightBehavior,
  Locale? locale,
  String? fontFamily,
  double? fontSize,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  double? height,
  StrutStyle? strutStyle,
})
```

段落的样式信息，编码为 `dart:ui` 可用的形式。

如果省略 `textScaleFactor` 参数，默认为 1。其他参数可以为 null。`maxLines` 参数如果指定且非空，则必须大于 0。

如果此样式上未设置字体大小，将默认使用 14 逻辑像素。

### getTextStyle

```dart
ui.TextStyle getTextStyle({
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = TextScaler.noScaling,
})
```

文本行的样式信息，编码为 `dart:ui` 可用的形式。

### merge

```dart
TextStyle merge(TextStyle? other)
```

返回一个新的文本样式，它是此样式与给定的 [other] 样式的组合。

如果给定的 [other] 文本样式将其 [TextStyle.inherit] 设置为 true，其 null 属性会被此文本样式的非空属性替换。[other] 样式会*继承*此样式的属性。换个角度理解，就是 [other] 样式中"缺失"的属性会被此样式的属性*填补*。

如果给定的 [other] 文本样式将其 [TextStyle.inherit] 设置为 false，则原样返回给定的 [other] 样式，此时 [other] 样式不会继承此样式的属性。

如果给定的文本样式为 null，则返回此文本样式。

[color] 和 [foreground] 中必须有一个为 null；如果此对象或 `other` 指定了 [foreground]，它会优先于任何 color 参数。

同样，[backgroundColor] 和 [background] 中必须有一个为 null；如果此对象或 `other` 指定了 [background]，它会优先于任何 backgroundColor 参数。
