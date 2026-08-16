---
title: StrutStyle
slug: StrutStyle-class
---

定义支柱（strut），用于设置一行相对于基线的最小高度。

支柱作用于段落中的所有行。支柱是一项允许设置最小行高的特性。其效果就好像在段落每一行的开头都插入了一个零宽度的空格。这个假想的空格会根据本类中定义的属性来"塑形"。Flutter 的支柱基于[排版学中的支柱概念](<https://en.wikipedia.org/wiki/Strut_(typesetting)>)和 CSS 的 [line-height](https://www.w3.org/TR/CSS2/visudet.html#line-height)。

任何一行都不能比支柱短。系统会计算支柱的上升高度（ascent）和下降高度（descent），任何排版文本如果其上升高度或下降高度比支柱的更短，都会采用支柱的上升高度和下降高度。上升高度或下降高度比支柱更大的文本，会按正常方式排版，并超出支柱范围。

支柱的定义独立于任何文本内容或 [TextStyle]。

支柱的垂直组成部分如下：

- 字体定义行距（leading）的一半
- `ascent * height`
- `descent * height`
- 字体定义行距（leading）的一半

这四个值之和就是该行的总高度。

上升高度是字体在基线之上、不含行距的间距，下降高度是基线之下、不含行距的间距。行距会平均分配到顶部和底部。`ascent` 和 `descent` 的值由 [fontFamily] 指定的字体提供。如果未提供 [fontFamily] 或 [fontFamilyFallback]，则会使用平台的默认字体族。许多字体的行距值为零，因此在实践中，行距这一部分通常无关紧要。

当 [height] 被省略或为 null 时，会使用字体定义的上升高度和下降高度。字体组合的上升高度和下降高度可能比 [fontSize] 更大或更小。当提供了 [height] 时，该行的 EM 方框（EM-square）上升高度和下降高度（两者之和为 [fontSize]）会按 [height] 缩放，最终得到 `fontSize * height + fontSize * leading` 逻辑像素的行高。指定 [height] 时，上升高度与下降高度的比例与字体度量定义的上升高度：下降高度比例相同。

![Text height diagram](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_diagram.png)

每一行基线以上的间距，至少等于半行距加上升高度。每一行基线以下的间距，至少等于半行距加下降高度。

另请参阅：

- [StrutStyle](dart-ui/StrutStyle-class.html)，[dart:ui] 库中的类。

### 字段及其默认值

省略或为 null 的属性会采用以下指定的默认值：

- [fontFamily]：计算支柱时使用的字体名称（例如 Roboto）。不会绘制该字体的任何字形，此字体仅用于获取度量信息。

- [fontFamilyFallback]：一个有序的字体族名称列表，当 [fontFamily] 中的字体找不到时，会依次在其中查找。当所有指定的字体族都尝试过仍未找到匹配项时，会使用平台默认字体。

- [fontSize]：以逻辑像素表示的上升高度加下降高度的大小。这也是自定义行距计算的基础。此值不能为负。默认值为 14 逻辑像素。

- [height]：行高应为 [fontSize] 的倍数。如果省略 [height] 或其为 null，行高会采用字体的上升高度和下降高度值。如果提供了此值，EM 方框的上升高度和下降高度（两者之和为 [fontSize]）会按 [height] 缩放。[height] 对基线上下间距的影响，会因字体上升高度与下降高度的比例不同而不同。此属性与行距倍数是相互独立的，行距倍数通过 [leading] 控制。默认值为 null。

- [leading]：以 [fontSize] 的倍数形式应用于支柱的自定义行距。行距是行与行之间的额外间距。行距的一半会加到行高的顶部，另一半加到底部。这与 [height] 不同，因为行距总是在基线上下平均分配。默认值为 null，此时会使用字体指定的行距。

- [fontWeight]：计算支柱时使用的字重（例如加粗）。默认值为 [FontWeight.w400]。

- [fontStyle]：计算支柱时使用的字体样式（例如斜体）。默认值为 [FontStyle.normal]。

- [forceStrutHeight]：为 true 时，所有行都会按支柱的高度排版。所有针对特定行和文本片段的度量都会被忽略/覆盖，转而只使用支柱的度量。此属性可以保证统一的行间距，但相邻行的文本可能会重叠。启用此属性时应格外小心，因为它绕过了垂直排版系统的很大一部分。默认值为 false。

### 示例

{@tool snippet}
在这个简单的例子中，文本会以字号 10 渲染，但由于文本本身比支柱短，每一行的垂直高度会取支柱的高度（字号 30 的 Roboto 乘以 1.5）。

```dart
const Text(
  'Hello, world!\nSecond line!',
  style: TextStyle(
    fontSize: 10,
    fontFamily: 'Raleway',
  ),
  strutStyle: StrutStyle(
    fontFamily: 'Roboto',
    fontSize: 30,
    height: 1.5,
  ),
)
```

{@end-tool}

{@tool snippet}
在这个例子中，支柱用于吸收第二行多出来的行高。支柱的 [height] 被定义为 1.5（默认字号为 14），这使得所有行的排版高度都比没有支柱时更高。这部分额外的空间足以容纳 `Second line!` 更大的字号，而不会只改变第二行的行高。因此，本例中所有行的高度相同（均为 `14 * 1.5`）。

```dart
const Text.rich(
  TextSpan(
    text: 'First line!\n',
    style: TextStyle(
      fontSize: 14,
      fontFamily: 'Roboto'
    ),
    children: <TextSpan>[
      TextSpan(
        text: 'Second line!\n',
        style: TextStyle(
          fontSize: 16,
          fontFamily: 'Roboto',
        ),
      ),
      TextSpan(
        text: 'Third line!\n',
        style: TextStyle(
          fontSize: 14,
          fontFamily: 'Roboto',
        ),
      ),
    ],
  ),
  strutStyle: StrutStyle(
    fontFamily: 'Roboto',
    height: 1.5,
  ),
)
```

{@end-tool}

{@tool snippet}
在这个例子中，支柱用于实现文字重叠等特殊效果。第 2、3 行中的 `M` 可以向上延伸，填满上一行的空白区域。此处启用了 [forceStrutHeight]，它相当于为字形绘制提供了一个"网格"。

![以下示例的运行结果。](https://flutter.github.io/assets-for-api-docs/assets/painting/strut_force_example.png)

```dart
const Text.rich(
  TextSpan(
    text: '---------         ---------\n',
    style: TextStyle(
      fontSize: 14,
      fontFamily: 'Roboto',
    ),
    children: <TextSpan>[
      TextSpan(
        text: '^^^M^^^\n',
        style: TextStyle(
          fontSize: 30,
          fontFamily: 'Roboto',
        ),
      ),
      TextSpan(
        text: 'M------M\n',
        style: TextStyle(
          fontSize: 30,
          fontFamily: 'Roboto',
        ),
      ),
    ],
  ),
  strutStyle: StrutStyle(
    fontFamily: 'Roboto',
    fontSize: 14,
    height: 1,
    forceStrutHeight: true,
  ),
)
```

{@end-tool}

{@tool snippet}
本例使用 forceStrutHeight 为 "The" 中的字母 "T" 制作"首字下沉"效果。通过将行高锁定为 14pt 衬线字体的度量值，我们得以在第二行排布一个 37pt 的大写字母 "T"，让它同时占据第一行和第二行的空间。

![以下示例的运行结果。](https://flutter.github.io/assets-for-api-docs/assets/painting/strut_force_example_2.png)

```dart
const Text.rich(
  TextSpan(
    text: '       he candle flickered\n',
    style: TextStyle(
      fontSize: 14,
      fontFamily: 'Serif'
    ),
    children: <TextSpan>[
      TextSpan(
        text: 'T',
        style: TextStyle(
          fontSize: 37,
          fontFamily: 'Serif'
        ),
      ),
      TextSpan(
        text: 'in the moonlight as\n',
        style: TextStyle(
          fontSize: 14,
          fontFamily: 'Serif'
        ),
      ),
      TextSpan(
        text: 'Dash the bird fluttered\n',
        style: TextStyle(
          fontSize: 14,
          fontFamily: 'Serif'
        ),
      ),
      TextSpan(
        text: 'off into the distance.',
        style: TextStyle(
          fontSize: 14,
          fontFamily: 'Serif'
        ),
      ),
    ],
  ),
  strutStyle: StrutStyle(
    fontFamily: 'Serif',
    fontSize: 14,
    forceStrutHeight: true,
  ),
)
```

{@end-tool}

## 构造函数

### new

```dart
const StrutStyle({
  String? fontFamily,
  List<String>? fontFamilyFallback,
  double? fontSize,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  double? leading,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  bool? forceStrutHeight,
  String? debugLabel,
  String? package,
})
```

创建一个支柱样式。

如果字体族定义在某个 package 中，则 `package` 参数必须非空。它会与 `fontFamily` 参数组合，用于设置 [fontFamily] 属性。

如果提供了 fontSize，其值必须为正且非零；leading 的值必须为零或正数。

### fromTextStyle

```dart
StrutStyle.fromTextStyle(
  TextStyle textStyle, {
  String? fontFamily,
  List<String>? fontFamilyFallback,
  double? fontSize,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  double? leading,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  bool? forceStrutHeight,
  String? debugLabel,
  String? package,
})
```

根据提供的 [textStyle] 中对应属性的值，构建一个 StrutStyle。

命名参数会覆盖 [textStyle] 参数中的属性。由于 TextStyle 不包含 [leading] 或 [forceStrutHeight]，除非另行指定，这两个值将采用默认值（分别为 null 和 false）。

如果提供了 fontSize，其值必须为正且非零；leading 的值必须为零或正数。

当 [textStyle] 本身带有 package，且又指定了新的 [package] 时，应该重新定义整个字体族回退列表，因为 [textStyle] 的 package 信息会以前缀形式附加到字体族名称上而被继承下来。如果希望 [fontFamilyFallback] 为空，应传入一个空列表而不是 null，以避免旧的 package 名称被重复添加前缀。

## 静态属性

### disabled

一个不会对文本排版产生任何影响的 [StrutStyle]。

相当于完全没有支柱。所有行都会按照 [TextStyle] 中定义的属性进行排版。

## 实例属性

### debugLabel

此支柱样式的可读描述。

此属性仅在调试构建中维护。

使用 `==` 或 [compareTo] 比较支柱样式时不会考虑此属性，它也不会影响 [hashCode]。

### fontFamily

计算支柱时使用的字体名称（例如 Roboto）。如果该字体定义在某个 package 中，此名称会被加上 'packages/package_name/' 前缀（例如 'packages/cool_fonts/Roboto'）。当构造函数提供了 `package` 参数时，会自动完成这个加前缀的过程。

[fontFamily] 中提供的值会作为首选字体族被优先查找，随后依次查找 [fontFamilyFallback] 中的字体族。如果所有指定的字体族都尝试过仍未找到匹配项，则会改用平台默认字体族。与 [TextStyle.fontFamilyFallback] 不同的是，这里的字体不需要包含所需字形即可匹配。

### fontFamilyFallback

no setter
当优先级更高的字体族找不到时，用于回退的有序字体族名称列表。

[fontFamily] 中提供的值会作为首选字体族被优先查找，随后依次查找 [fontFamilyFallback] 中的字体族。如果所有指定的字体族都尝试过仍未找到匹配项，则会改用平台默认字体族。与 [TextStyle.fontFamilyFallback] 不同的是，这里的字体不需要包含所需字形即可匹配。

当 [fontFamily] 为 null 或未提供时，[fontFamilyFallback] 中的第一个值会作为首选字体族。如果两者都未提供，则会使用平台默认字体。为此属性提供空列表或 null，效果等同于省略该属性。

如果该字体定义在某个 package 中，列表中的每个字体族名称都会被加上 'packages/package_name/' 前缀（例如 'packages/cool_fonts/Roboto'）。package 名称应通过构造函数中的 `package` 参数提供。

### fontSize

从字体获取度量信息时使用的文本大小（以逻辑像素为单位）。

[fontSize] 用于获取一组基础度量值，再据此计算支柱的度量值。height 和 leading 都以 [fontSize] 的倍数来表示。

fontSize 的默认值为 14 逻辑像素。

### fontStyle

计算支柱时使用的字体样式变体（例如斜体）。

fontStyle 的默认值为 [FontStyle.normal]。

### fontWeight

计算支柱时使用的字体粗细（例如加粗）。

fontWeight 的默认值为 [FontWeight.w400]。

### forceStrutHeight

是否强制使用支柱的高度。

为 true 时，所有行都会按照支柱的高度排版。所有针对特定行和文本片段的度量都会被忽略/覆盖，转而只使用支柱的度量。此属性可以保证统一的行间距，但相邻行的文本可能会重叠。

启用此属性时应格外小心，因为它绕过了垂直排版系统的很大一部分。

这等效于将段落中所有 [TextStyle] 的 [TextStyle.height] 都设为零。由于每一行的高度是取该行各文本片段度量值的最大值计算得出，高度为零的 [TextStyle] 会使支柱定义的最小值始终生效，从而让所有行的高度都等于支柱的高度。

默认值为 false。

### height

支柱的最小高度，以 [fontSize] 的倍数表示。

当省略 [height] 或其为 null 时，支柱的高度会是字体定义的上升高度、字体定义的下降高度与 [leading] 三者之和。字体的上升高度与下降高度之和可能比 [fontSize] 更大或更小。

当提供了 [height] 时，该行 EM 方框的上升高度和下降高度（两者之和为 [fontSize]）会按 [height] 缩放，最终得到 `fontSize * height + fontSize * leading` 逻辑像素的支柱高度。下图展示了字体度量定义的高度与 EM 方框高度之间的差异：

![Text height diagram](https://flutter.github.io/assets-for-api-docs/assets/painting/text_height_diagram.png)

指定 [height] 时，上升高度与下降高度的比例，和 [height] 为 null 或省略时字体度量定义的上升高度与下降高度比例相同。

参见工作方式类似的 [TextStyle.height]。

height 的默认值为 null。

### leading

应用于支柱的额外行距，以 [fontSize] 的倍数表示，独立于 [height] 和 [leadingDistribution]。

行距是行与行之间的额外间距。行距的一半会加到行的顶部，另一半加到底部。这与 [height] 不同，因为无论 [leadingDistribution] 如何设置，这部分间距总是在基线上下平均分配。

leading 的默认值为 null，此时会使用字体指定的行距。

### leadingDistribution

由 [height] 倍数所增加的垂直空间，应该如何分布在支柱的上方和下方。

当指定了非 null 的 [height] 时，在容纳假想的支柱字形之后，剩余的垂直空间（来自分配的 `fontSize * height` 逻辑像素）会根据 [leadingDistribution] 属性分布在支柱的上方和下方。

由 [leading] 属性引入的额外行距，其应用方式与 [leadingDistribution] 无关：无论 [leadingDistribution] 如何设置，它总是在支柱上下平均分布。

默认值为 null，此时会采用段落 `ParagraphStyle.textHeightBehavior` 的 [leadingDistribution]。

## 实例方法

### compareTo

```dart
RenderComparison compareTo(StrutStyle other)
```

描述此样式与另一个样式之间的差异，即这种差异会对渲染造成多大程度的影响。

另请参阅：

- [TextSpan.compareTo]，对整个 [TextSpan] 执行相同的操作。

### debugFillProperties

```dart
void debugFillProperties(
  DiagnosticPropertiesBuilder properties, {
  String prefix = '',
})
```

override
添加所有属性，并使用可选的 `prefix` 为属性名添加前缀。

### inheritFromTextStyle

```dart
StrutStyle inheritFromTextStyle(TextStyle? other)
```

返回一个新的支柱样式，其 null 值会从 [other] [TextStyle] 中对应的属性继承。

此支柱样式中"缺失"的属性，会由提供的 [TextStyle] 的属性来_填充_。这之所以可行，是因为 [StrutStyle] 与 [TextStyle] 共享许多相同的基础属性。

如果给定的文本样式为 null，则返回此支柱样式。

### merge

```dart
StrutStyle merge(StrutStyle? other)
```

返回一个新的支柱样式，它是此样式与给定的 [other] 样式的组合。

给定样式中所有 null 值都会被此样式中的对应成员替换。

如果给定的支柱样式为 null，则返回此支柱样式。
