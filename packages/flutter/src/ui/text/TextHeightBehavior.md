---
title: TextHeightBehavior
slug: TextHeightBehavior-class
---

{@template dart.ui.textHeightBehavior}
定义如何将 [TextStyle.height] 应用于文本上方和下方。

[TextHeightBehavior.applyHeightToFirstAscent] 和 [TextHeightBehavior.applyHeightToLastDescent] 表示 [TextStyle.height] 修饰符是否会应用于对应的度量值。默认两个属性都为 `true`，[TextStyle.height] 按正常方式应用；设为 `false` 时，会使用字体的默认上升高度。

[TextHeightBehavior.leadingDistribution] 决定行距如何分布在文本上方和下方。此属性在 [TextHeightBehavior.applyHeightToFirstAscent] 和 [TextHeightBehavior.applyHeightToLastDescent] 之前生效。

{@endtemplate}

## 构造函数

### new

```dart
const TextHeightBehavior({
  bool applyHeightToFirstAscent = true,
  bool applyHeightToLastDescent = true,
  TextLeadingDistribution leadingDistribution =
      TextLeadingDistribution.proportional,
})
```

创建一个新的 TextHeightBehavior 对象。

- applyHeightToFirstAscent：为 `true` 时，[TextStyle.height] 修饰符会应用于第一行的上升高度；为 `false` 时，会使用字体的默认上升高度。
- applyHeightToLastDescent：为 `true` 时，[TextStyle.height] 修饰符会应用于最后一行的下降高度；为 `false` 时，会使用字体的默认下降高度。
- leadingDistribution：行距如何分布在文本上方和下方。

所有属性默认均为 `true`（高度修饰按正常方式应用）。

### _fromEncoded

```dart
const TextHeightBehavior._fromEncoded(
  int encoded,
  TextLeadingDistribution leadingDistribution,
)
```

从编码形式创建一个新的 TextHeightBehavior 对象。

关于编码形式的创建，参阅 [_encode]。

## 实例属性

### applyHeightToFirstAscent

是否将 [TextStyle.height] 修饰符应用于段落中第一行的上升高度。

为 `true` 时，[TextStyle.height] 修饰符会应用于第一行的上升高度；为 `false` 时，会使用字体的默认上升高度，[TextStyle.height] 不会影响第一行的上升高度。

此属性只有在指定了非空的 [TextStyle.height] 时才生效。

默认为 `true`（高度修饰按正常方式应用）。

### applyHeightToLastDescent

是否将 [TextStyle.height] 修饰符应用于段落中最后一行的下降高度。

为 `true` 时，[TextStyle.height] 修饰符会应用于最后一行的下降高度；为 `false` 时，会使用字体的默认下降高度，[TextStyle.height] 不会影响最后一行的下降高度。

此属性只有在指定了非空的 [TextStyle.height] 时才生效。

默认为 `true`（高度修饰按正常方式应用）。

### leadingDistribution

{@template dart.ui.textLeadingDistribution}
["行距"](https://en.wikipedia.org/wiki/Leading)如何分布在文本上方和下方。

未指定 [TextStyle.height] 时不影响布局。例如，当 [TextLeadingDistribution.even] 搭配远小于 1.0 的 [TextStyle.height] 使用时，行距可能变为负值。
{@endtemplate}

默认为 [TextLeadingDistribution.proportional]。
