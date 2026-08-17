---
title: FontFeature
slug: FontFeature-class
---

影响字体中字形选择的一个特性标签和值。

不同字体支持不同的特性，可以考虑使用类似 <https://wakamaifondue.com/> 这样的工具检查字体，以确定有哪些可用的特性。

{@tool sample}
此示例展示了几种 OpenType 字体特性的用法，包括小型大写字母（通过 "smcp" 代码手动选择）、旧式数字、分数连字，以及风格集。

** See code in examples/api/lib/ui/text/font_feature.0.dart **
{@end-tool}

一些字体还支持连续的字体变体，参阅 [FontVariation] 类。

另请参阅：

- <https://en.wikipedia.org/wiki/List_of_typographic_features>，维基百科对这些排版特性的说明。

- <https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags>，微软维护的这些特性的注册表。

## 构造函数

### new

```dart
const FontFeature(String feature, [int value = 1])
```

创建一个 [FontFeature] 对象，可添加到 [TextStyle] 中，以改变引擎在渲染文本时选择字形的方式。

`feature` 是标识该特性的四字符标签，这些标签由 OpenType 等字体格式规定。

`value` 是要为该特性设置的值，其具体行为取决于特性本身。许多特性是标志位，取值可以是 1（启用时）或 0（禁用时）。

参阅 <https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags>

### alternative

```dart
const FontFeature.alternative(int value)
```

访问替代字形。（`aalt`）

此特性为该文本片段中的字形选择给定的字形变体。

{@tool sample}
Raleway 字体支持多种替代字形。以下代码展示了如何选择特定的字形。`aalt` 设为默认值零时，使用正常字形；设为非零值时，Raleway 会用小型大写字母替代小写字母。当值为 2 时，小写 "a" 会变为无竖笔的 "a"，小写 "t" 则会变为一条竖线而不是带曲线的样式。通过在文本中定位特定字母（使用 [widgets.Text.rich]），可以为每个字形实现所需的渲染效果。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_aalt.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_alternative.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ae#aalt>

### alternativeFractions

```dart
const FontFeature.alternativeFractions()
```

使用替代连字来表示分数。（`afrc`）

启用此特性后（且字体支持时），由 U+002F 斜线字符（/）或 U+2044 分数斜线（⁄）分隔的数字序列，会被替换为表示对应分数的连字。这些连字可能与 [FontFeature.fractions] 特性所用的连字不同。

此特性会覆盖所有其他特性。

{@tool sample}
Ubuntu Mono 字体支持 `afrc` 特性，它会使斜线前的数字变为上标、斜线后的数字变为下标，与 [FontFeature.fractions] 呈现的效果形成对比。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_afrc.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_alternative_fractions.0.dart **
{@end-tool}

另请参阅：

- [FontFeature.fractions]，效果与之类似（但有所不同）。
- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ae#afrc>

### caseSensitiveForms

```dart
const FontFeature.caseSensitiveForms()
```

启用大小写敏感形式。（`case`）

一些字形（例如括号或运算符）通常设计为能与大小写混合、甚至以小写为主的文本很好地搭配。当这些字形被放置在大写字母串附近时，看起来会略微偏离中心。

字体支持此特性时，会使这些字形略微偏移或做其他调整，以便与大写字母组合出更美观的效果。

{@tool sample}
Piazzolla 字体支持 `case` 特性，它会使括号、方括号、花括号、书名号、斜线、项目符号以及其他一些字形（未在下方展示）略微上移，使大写字母相比之下显得居中。禁用此特性时，这些字形针对小写字母做了优化，因此大写字母相对标点符号会显得偏高。

这种差异非常细微，对比方括号与大写字母 A 时可能最为明显。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_case.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_case_sensitive_forms.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ae#case>

### characterVariant

```dart
FontFeature.characterVariant(int value)
```

选择一个字符变体。（`cv01` 到 `cv99`）

字体最多可以有 99 组字符变体，编号从 1 到 99，每组都可以独立启用或禁用。

相关的字符变体通常会被归入风格集，由 [FontFeature.stylisticSet] 特性（`ssXX`）控制。

{@tool sample}
Source Code Pro 字体针对多个字符支持 `cvXX` 特性。在下面的示例中，选择了变体 1（`cv01`）、2（`cv02`）和 4（`cv04`）。变体 1 改变了 "a" 字符的渲染方式，变体 2 改变了小写 "g" 字符，变体 4 改变了小写 "i" 和 "l" 字符。此外还有一些（未在此展示）用于控制希腊字母（如 beta 和 theta）渲染方式的变体。

值得注意的是，这与风格集形成对比：影响 "a" 字符的风格集同时也会影响 beta，影响 "g" 字符的风格集同时也会影响 theta 和 delta。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_cvXX.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_character_variant.0.dart **
{@end-tool}

另请参阅：

- [FontFeature.stylisticSet]，允许一次性选择一整组字符变体，而非单个字符变体。
- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ae#cv01-cv99>

### contextualAlternates

```dart
const FontFeature.contextualAlternates()
```

启用上下文替代字形。（`calt`）

启用此特性后，特定字形可能会根据附近的文本被替换为替代形式。

{@tool sample}
Barriecito 字体支持 `calt` 特性，它会使某些字母在与自身其他实例紧邻时使用不同的字形，从而让字形看起来有更多变化，而不是每个字母始终使用同一个特定字形。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_calt.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_contextual_alternates.0.dart **
{@end-tool}

另请参阅：

- [FontFeature.randomize]，一种较少被支持、但能实现类似效果的更强大方式。
- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ae#calt>

### denominator

```dart
const FontFeature.denominator()
```

将数字显示为分母。（`dnom`）

此特性通常由字体渲染系统在实现 `frac`（分数）特性的分母部分时自动使用（参阅 [FontFeature.fractions]）。

{@tool sample}
Piazzolla 字体支持 `dnom` 特性，它会使数字渲染得更小，并靠近字身框（EM box）的底部。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_dnom.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_denominator.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ae#dnom>

### disable

```dart
const FontFeature.disable(String feature)
```

创建一个 [FontFeature] 对象，用于禁用给定标签对应的特性。

### enable

```dart
const FontFeature.enable(String feature)
```

创建一个 [FontFeature] 对象，用于启用给定标签对应的特性。

### fractions

```dart
const FontFeature.fractions()
```

使用连字来表示分数。（`afrc`）

启用此特性后（且字体支持时），由 U+002F 斜线字符（/）或 U+2044 分数斜线（⁄）分隔的数字序列，会被替换为表示对应分数的连字。

此特性可能隐含启用 [FontFeature.numerators] 和 [FontFeature.denominator] 特性。

{@tool sample}
Ubuntu Mono 字体支持 `frac` 特性，它会将斜线周围的数字转换为专用的分数字形，与 [FontFeature.alternativeFractions] 呈现的效果形成对比。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_frac.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_fractions.0.dart **
{@end-tool}

另请参阅：

- [FontFeature.alternativeFractions]，效果与之类似（但有所不同）。
- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_fj#frac>

### historicalForms

```dart
const FontFeature.historicalForms()
```

使用历史形式。（`hist`）

一些字体为那些字形随时代变迁而改变的字母提供了替代形式。在拉丁字母中，长形 "s" 或哥特体 "k" 就是常见的例子。此特性启用这些替代字形。

这不会启用传统连字，只启用单字符的替代形式。要启用历史连字，请使用 [FontFeature.historicalLigatures]。

此特性可能会覆盖其他字形替换特性。

{@tool sample}
Cardo 字体专门针对字母 "s" 支持 `hist` 特性：它会将该字母的出现替换为 U+017F（拉丁小写长 S）所使用的字形。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_historical.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_historical_forms.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_fj#hist>

### historicalLigatures

```dart
const FontFeature.historicalLigatures()
```

使用历史连字。（`hlig`）

一些字体支持如今已不常见、但在历史上曾广泛使用的连字。此特性启用这些连字。

例如，"长 s" 字形在历史上曾与 "t"、"h" 等字符排印为单个连字。

这不会启用传统形式，只启用连字。要启用单字符替换为历史替代形式，参阅 [FontFeature.historicalForms]。通常需要同时启用两者，因为连字通常专门应用于同样具有历史形式的字符。例如，历史形式特性可能会将 "s" 字符替换为 "长 s"（ſ）字符，而历史连字特性可能专门应用于 "长 s" 后面紧跟其他字符（如 "t"）的情形。在这种情况下，如果不启用历史形式，连字只会在显式使用 "长 s" 时才生效。

此特性可能会覆盖其他字形替换特性。

{@tool sample}
Cardo 字体支持 `hlig` 特性，它为 "VI" 和 "NT" 提供了传统连字，以及涉及 "长 s" 的各种连字。在下面的示例中，历史形式（`hist 1`）和历史连字（`hlig 1`）都被启用，因此例如 "fish" 会变为 "fiſh"，随后最后两个字符会以连字形式渲染。

同样，单词 "business" 会被 `hist` 转换为 "buſineſſ"，其中的 `ſi` 和 `ſſ` 字符对会被 `hlig` 连字。特别值得留意的是这些特性不同组合下 "business" 中 "i" 上方点的位置变化。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_historical.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_historical_ligatures.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_fj#hlig>

### liningFigures

```dart
const FontFeature.liningFigures()
```

使用等高数字。（`lnum`）

一些字体的数字（像小写拉丁字母一样）同时具有下延和上延部分。在某些情况下，尤其是与大写字母搭配使用时，这会导致美观上不太协调的不规则感。相比之下，等高数字具有统一的高度，与基线和大写字母的高度对齐，概念上可以将其理解为"大写数字"。

此特性可能与 [FontFeature.oldstyleFigures] 冲突。

{@tool sample}
Sorts Mill Goudy 字体支持 `lnum` 特性，它使数字与大写字母的搭配更加协调。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_lnum.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_lining_figures.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ko#lnum>

### localeAware

```dart
const FontFeature.localeAware({bool enable = true})
```

使用特定地区的字形。（`locl`）

一些字符（尤其是 Unicode 中日韩统一表意文字区块中的字符）的呈现形式会随所用 locale 而变化。例如，"草" 字（U+8349）在繁体中文中顶部横线是断开的，而在简体中文、日文、韩文和越南文中顶部横线是连续的。这类变化在其他字母系统中同样存在，例如保加利亚语和塞尔维亚语字母表中使用的西里尔字符，与俄语中的对应字符也有所不同。

某个特定字体可能默认使用其所设计针对的那个 locale 的形式，但仍支持其他 locale 的替代形式。启用此特性后，当存在特定 locale 的替代形式时，会使用该 locale（例如通过 [painting.TextStyle.locale] 指定）来决定使用哪种字形。禁用此特性会使字体渲染忽略 locale 信息，只使用默认字形。

此特性默认启用。使用 `FontFeature.localeAware(enable: false)` 可禁用 locale 感知（当然，一开始就不指定 locale 也是同样的效果）。

{@tool sample}
Noto Sans CJK 字体针对中日韩字符支持 `locl` 特性。在此示例中，并未显式使用 `localeAware` 特性，因为它默认已启用。此示例展示的是如何设置 locale，从而演示 Noto Sans 如何根据 locale 调整字形形状。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_locl.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_locale_aware.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ko#locl>
- <https://en.wikipedia.org/wiki/Han_unification>
- <https://en.wikipedia.org/wiki/Cyrillic_script>

### notationalForms

```dart
const FontFeature.notationalForms([int value = 1])
```

为数字显示替代字形（替代注释形式）。（`nalt`）

将编号列表中使用的字形（例如 1、2、3……；或 a、b、c……）替换为排版上可能更有趣的注释变体。

字体有时支持多种替代方案，参数用于选择要使用的集合（一个正整数，或 0 表示禁用此特性）。未指定时的默认集合为 1。

{@tool sample}
Gothic A1 字体通过 `nalt` 特性支持多个注释变体集合。

集合 1 改变字形的间距，集合 2 给拉丁字母加上括号并将数字缩小为下标，集合 3 给字形加上圆圈，集合 4 给数字加上括号，集合 5 对数字使用反色圆圈，集合 7 将数字变为上标。

以下代码展示了如何选择集合 3。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_nalt.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_notational_forms.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ko#nalt>

### numerators

```dart
const FontFeature.numerators()
```

将数字显示为分子。（`numr`）

此特性通常由字体渲染系统在实现 `frac`（分数）特性的分子部分时自动使用（参阅 [FontFeature.fractions]）。

{@tool sample}
Piazzolla 字体支持 `numr` 特性，它会使数字渲染得更小，并靠近字身框（EM box）的顶部。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_numr.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_numerators.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ko#numr>

### oldstyleFigures

```dart
const FontFeature.oldstyleFigures()
```

使用旧式数字。（`onum`）

一些字体为数字（例如数字 9）提供了变体：启用此特性后，这些数字会渲染出延伸到基线以下的下延部分，而不是完全位于基线之上。如果默认数字是等高数字，此特性可用于选择与大小写混合文本搭配更协调的数字。

此特性会覆盖 [FontFeature.slashedZero]，并可能与 [FontFeature.liningFigures] 冲突。

{@tool sample}
Piazzolla 字体支持 `onum` 特性，它会使数字延伸到基线以下。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_onum.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_oldstyle_figures.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ko#onum>
- <https://en.wikipedia.org/wiki/Text_figures>

### ordinalForms

```dart
const FontFeature.ordinalForms()
```

对字母字形使用序数形式。（`ordn`）

一些字体为字母字形提供了变体，专用于表达序数时跟在数字之后，如 "1st"、"2nd"、"3rd" 中的字母部分。此特性启用这些替代字形。

此特性可能会覆盖其他替换字形的特性。

{@tool sample}
Piazzolla 字体支持 `ordn` 特性，它会使字母字形变小并变为上标。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_ordn.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_ordinal_forms.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_ko#ordn>

### proportionalFigures

```dart
const FontFeature.proportionalFigures()
```

使用比例（宽度可变）数字。（`pnum`）

对于同时具有比例数字和表格（等宽）数字的字体，此特性启用比例数字。

此特性与 [FontFeature.tabularFigures] 互斥。

默认行为因字体而异。

{@tool sample}
Kufam 字体支持 `pnum` 特性，它会使数字变为按比例调整大小，而不是全部等宽。在此字体中，数字 "1" 的变化尤为明显：在这款无衬线字体中，"1" 通常带有明显的衬线，但启用比例数字后，该数字会变得窄得多。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_pnum.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_proportional_figures.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#pnum>

### randomize

```dart
const FontFeature.randomize()
```

随机化文本中使用的替代形式。（`rand`）

例如，此特性可与适当准备好的手写字体搭配使用，为每个字符使用不同的形式，因此，"cross-section" 这个词可能会用两种不同的 "c"、两种不同的 "o" 和三种不同的 "s" 来渲染。

在一些字体中，上下文替代字形（[FontFeature.contextualAlternates]）能产生类似的效果，但不使用随机性。

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#rand>

### scientificInferiors

```dart
const FontFeature.scientificInferiors()
```

使用科学下标。（`sinf`）

一些字体为数字（例如数字 2）提供了变体：启用此特性后，会以更适合科学场景下标数字（"下标形式"，如化学式中的下标）的方式渲染。

此特性可能会覆盖其他替换字形的特性。

{@tool sample}
Piazzolla 字体支持 `sinf` 特性，它会使数字变小并变为下标。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_sinf.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_scientific_inferiors.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#sinf>

### slashedZero

```dart
const FontFeature.slashedZero()
```

使用带斜线的零。（`zero`）

一些字体同时包含圆形的零和带斜线的零，此特性启用后者的形式。

此特性会被 [FontFeature.oldstyleFigures] 覆盖。

{@tool sample}
Source Code Pro 字体支持 `zero` 特性，它会使数字零以斜线绘制，而非默认渲染中的圆点样式。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_zero.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_slashed_zero.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_uz#zero>

### stylisticAlternates

```dart
const FontFeature.stylisticAlternates()
```

启用风格替代字形。（`salt`）

一些字体提供了不针对特定用途（如历史形式、上下文相关替代或连字等）的替代形式。此字体特性启用这些纯粹出于风格考虑的替代字形。

此特性可能会覆盖其他替换字形的特性。

{@tool sample}
Source Code Pro 字体支持 `salt` 特性，它会让一些字形渲染方式不同：例如 "a" 和 "g" 字形从排版上常见的双层结构变为更简单的单层结构，美元符号的竖线从不连续变为连续（并带有一定角度），"0" 的渲染从中心圆点变为斜线。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_salt.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_stylistic_alternates.0.dart **
{@end-tool}

另请参阅：

- [FontFeature.contextualAlternates]，启用针对特定上下文的替代字形。
- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#salt>

### stylisticSet

```dart
FontFeature.stylisticSet(int value)
```

选择一个风格集。（`ss01` 到 `ss20`）

字体最多可以有 20 组风格集，编号从 1 到 20，每组都可以独立启用或禁用。

如需更精细的控制，在一些字体中，单个字符变体也可以通过 [FontFeature.characterVariant] 特性（`cvXX`）控制。

{@tool sample}
Source Code Pro 字体针对多个集合支持 `ssXX` 特性。在下面的示例中，选择了风格集 2（`ss02`）、3（`ss03`）和 4（`ss04`）。风格集 2 改变了 "a" 字符和 beta 字符的渲染方式，风格集 3 改变了小写 "g"、theta 和 delta 字符，风格集 4 改变了小写 "i" 和 "l" 字符。

此字体同时支持字符变体（参阅 [FontFeature.characterVariant]）。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_ssXX_1.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_stylistic_set.0.dart **
{@end-tool}

{@tool sample}
Piazzolla 字体支持 `ssXX` 特性，用于实现更精巧的风格效果。集合 1 将部分拉丁字符转换为罗马数字，集合 2 支持用某些 ASCII 字符创建精美的箭头，依此类推。

*这些*风格集*并不*对应字符变体。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_ssXX_2.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_stylistic_set.1.dart **
{@end-tool}

另请参阅：

- [FontFeature.characterVariant]，允许选择单个字符变体，而非整个集合。
- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#ssxx>

### subscripts

```dart
const FontFeature.subscripts()
```

启用下标。（`subs`）

此特性使一些字体将部分字形改为其下标形式。

此特性通常不会影响所有字形，因此不适合用来让全部文本整体变为下标。

此特性可能会覆盖其他替换字形的特性。

{@tool sample}
Piazzolla 字体支持 `subs` 特性，它会使数字变小并变为下标。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_subs.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_subscripts.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#subs>
- [FontFeature.scientificInferiors]，效果类似，但专门用于科学场景中的下标。
- [FontFeature.superscripts]，效果类似，但用于上标。

### superscripts

```dart
const FontFeature.superscripts()
```

启用上标。（`sups`）

此特性使一些字体将部分字形改为其上标形式，这可能不仅仅是改变位置。例如，除了被抬高和缩小之外，数字可能还会变为等高数字（参阅 [FontFeature.liningFigures]）。

此特性通常不会影响所有字形，因此不适合用来让全部文本整体变为上标。

此特性可能会覆盖其他替换字形的特性。

{@tool sample}
Sorts Mill Goudy 字体支持 `sups` 特性，它会使数字变小、变为上标，并转换为等高数字（因此所有数字高度相同）。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_sups.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_superscripts.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#sups>
- [FontFeature.subscripts]，效果类似，但用于下标。

### swash

```dart
const FontFeature.swash([int value = 1])
```

启用花体字形。（`swsh`）

一些字体为部分字符提供了精美的装饰笔画，形式多样，例如夸张的衬线、长尾、长起笔，或其他形式的装饰性延伸。

此特性启用这些装饰笔画的渲染。一些字体每个字符都有多种花体形式；如果指定了参数，会选择使用哪种花体（0 表示完全禁用）。

一些字体拥有数量惊人的替代花体。例如，Adobe 的 Poetica 字体因通过此特性提供多达 63 种不同的 "&" 符号形式而著名！

{@tool sample}
BioRhyme Expanded 字体专门针对大写 "Q"、"R" 字形以及 "&" 符号支持 `swsh` 特性。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_swsh.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_swash.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#swsh>
- <https://en.wikipedia.org/wiki/Swash_(typography)>

### tabularFigures

```dart
const FontFeature.tabularFigures()
```

使用表格（等宽）数字。（`tnum`）

对于同时具有比例（宽度可变）数字和表格数字的字体，此特性启用表格数字。表格数字是等宽的（所有数字宽度相同），因此在数字表格中能够对齐。

此特性与 [FontFeature.proportionalFigures] 互斥。

默认行为因字体而异。

{@tool sample}
Piazzolla 字体支持 `tnum` 特性，它会使数字变为统一大小，而不是宽度可变。在此字体中，数字 "1" 的变化尤为明显：启用表格数字后，"1" 这个数字的间距会变得更宽。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/font_feature_tnum.png)

** See code in examples/api/lib/ui/text/font_feature.font_feature_tabular_figures.0.dart **
{@end-tool}

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/features_pt#tnum>

## 实例属性

### feature

标识此特性效果的标签，必须由 4 个 ASCII 字符（通常是小写字母）组成。

这些特性定义在微软维护的一个注册表中：<https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags>

### value

分配给此特性的值。

必须是一个正整数。许多特性是布尔值，接受 0（禁用该特性）或 1（启用该特性）。其他特性有一个有界的取值范围（对于拥有专用构造函数的特性，此范围可能会在这些 API 文档中说明，通常也会记录在官方注册表中）。在某些情况下，具体支持的范围取决于字体。

另请参阅：

- <https://docs.microsoft.com/en-us/typography/opentype/spec/featurelist>
