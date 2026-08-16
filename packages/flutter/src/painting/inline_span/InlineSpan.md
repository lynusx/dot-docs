---
title: InlineSpan
slug: InlineSpan-class
---

构成段落一部分的一段不可变行内内容。

- 子类 [TextSpan] 指定文本内容，且可以包含子 [InlineSpan]。
- 子类 [PlaceholderSpan] 表示一个可用非文本内容填充的占位符。[PlaceholderSpan] 本身定义了 [PlaceholderAlignment] 和 [TextBaseline]。要发挥实际作用，必须对 [PlaceholderSpan] 进行扩展以定义具体内容。widgets 库中的 [WidgetSpan] 类就是这样一个实例。
- 子类 [WidgetSpan] 指定内嵌的行内组件。

{@tool snippet}

以下示例展示了一棵 [InlineSpan] 树，用于构造一个内嵌 [TextField] 的姓名查询提示。

```dart
Text.rich(
  TextSpan(
    text: 'My name is ',
    style: const TextStyle(color: Colors.black),
    children: <InlineSpan>[
      WidgetSpan(
        alignment: PlaceholderAlignment.baseline,
        baseline: TextBaseline.alphabetic,
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 100),
          child: const TextField(),
        )
      ),
      const TextSpan(
        text: '.',
      ),
    ],
  ),
)
```

{@end-tool}

另请参阅：

- [Text]，用于显示样式统一的文本的组件。
- [RichText]，用于更精细地控制文本渲染的组件。
- [TextPainter]，用于在 [Canvas] 上绘制 [InlineSpan] 对象的类。

## 构造函数

### new

```dart
const InlineSpan({TextStyle? style})
```

用给定的值创建一个 [InlineSpan]。

## 实例属性

### style

应用于此 span 的 [TextStyle]。

当此对象是 [TextSpan] 的实例时，[style] 也会应用于所有子 span。

## 实例方法

### build

```dart
void build(
  ui.ParagraphBuilder builder, {
  TextScaler textScaler = TextScaler.noScaling,
  List<PlaceholderDimensions>? dimensions,
})
```

将此对象的属性应用到给定的 [ParagraphBuilder] 上，可从中获取一个 [Paragraph]。

`textScaler` 参数指定一个 [TextScaler]，文本和占位符将按其缩放。缩放在布局之前进行，因此文本将使用缩放后的字形和占位符进行布局。

`dimensions` 参数指定各占位符的尺寸。每个 [PlaceholderSpan] 都必须与一个 [PlaceholderDimensions] 配对，顺序与 [InlineSpan] 树中定义的顺序一致。

[Paragraph] 对象可以绘制在 [Canvas] 对象上。

### codeUnitAt

```dart
int? codeUnitAt(int index)
```

返回展平后的字符串中给定 `index` 处的 UTF-16 码元。

此方法只考虑 [TextSpan.text] 的值，忽略 [PlaceholderSpan]。

如果 `index` 超出范围，则返回 null。

### codeUnitAtVisitor

```dart
int? codeUnitAtVisitor(int index, Accumulator offset)
```

对每个 [InlineSpan] 执行检查，判断 `index` 是否落在该 span 的范围内，如果是则返回对应的码元，否则返回 null。

`offset` 参数用于追踪：若将 [InlineSpan] 树从根 [InlineSpan] 开始拼接后的文本缓冲区，当前的索引偏移量。

不应直接调用此方法，请改用 [codeUnitAt]。

### compareTo

```dart
RenderComparison compareTo(InlineSpan other)
```

从会给渲染造成多大程度影响的角度，描述此 span 与另一个 span 之间的差异。此比较是深度比较。

比较不同类型的 [InlineSpan] 对象（例如将 [TextSpan] 与 [WidgetSpan] 比较）时，结果始终为 [RenderComparison.layout]。

另请参阅：

- [TextStyle.compareTo]，对 [TextStyle] 执行相同的操作。

### computeSemanticsInformation

```dart
void computeSemanticsInformation(
  List<InlineSpanSemanticsInformation> collector,
)
```

遍历 [InlineSpan] 树，累积一份 [InlineSpanSemanticsInformation] 对象列表。

不应直接调用此方法，请改用 [getSemanticsInformation]。

树中的 [PlaceholderSpan] 将用一个 [InlineSpanSemanticsInformation.placeholder] 值表示。

### computeToPlainText

```dart
void computeToPlainText(
  StringBuffer buffer, {
  bool includeSemanticsLabels = true,
  bool includePlaceholders = true,
})
```

遍历 [InlineSpan] 树，将其纯文本表示形式写入 `buffer`。

不应直接调用此方法，请改用 [toPlainText]。

此过程不考虑样式。如果 `includeSemanticsLabels` 为 true，返回的文本将用 [TextSpan.semanticsLabel] 替代 [TextSpan] 的文本内容。

当 `includePlaceholders` 为 true 时，树中的 [PlaceholderSpan] 将用 0xFFFC「对象替换字符」表示。

此 [InlineSpan] 的纯文本表示形式会被写入 `buffer`。此方法随后会对其子 [InlineSpan]（如果存在）递归调用 [computeToPlainText]。

### debugAssertIsValid

```dart
bool debugAssertIsValid()
```

在调试模式下，如果该对象的配置无效，则抛出异常；否则返回 true。

其预期用法如下：

```dart
assert(myInlineSpan.debugAssertIsValid());
```

### getSemanticsInformation

```dart
List<InlineSpanSemanticsInformation> getSemanticsInformation()
```

将 [InlineSpan] 树展平为一份 [InlineSpanSemanticsInformation] 对象列表。

树中的 [PlaceholderSpan] 将用一个 [InlineSpanSemanticsInformation.placeholder] 值表示。

### getSpanForPosition

```dart
InlineSpan? getSpanForPosition(TextPosition position)
```

返回文本中包含给定位置的 [InlineSpan]。

### getSpanForPositionVisitor

```dart
InlineSpan? getSpanForPositionVisitor(
  TextPosition position,
  Accumulator offset,
)
```

对每个 [InlineSpan] 执行检查，判断 `position` 是否落在该 span 的范围内，如果是则返回该 span。

`offset` 参数用于追踪：若将 [InlineSpan] 树从根 [InlineSpan] 开始拼接后的文本缓冲区，当前的索引偏移量。

不应直接调用此方法，请改用 [getSpanForPosition]。

### toPlainText

```dart
String toPlainText({
  bool includeSemanticsLabels = true,
  bool includePlaceholders = true,
})
```

将 [InlineSpan] 树展平为单个字符串。

此过程不考虑样式。如果 `includeSemanticsLabels` 为 true，返回的文本将用 [TextSpan.semanticsLabel] 替代 [TextSpan] 的文本内容。

当 `includePlaceholders` 为 true 时，树中的 [PlaceholderSpan] 将用 0xFFFC「对象替换字符」表示。

### visitChildren

```dart
bool visitChildren(InlineSpanVisitor visitor)
```

按前序遍历此 [InlineSpan] 及其所有后代，对每个具有内容的 span 调用 `visitor`。

当 `visitor` 返回 true 时，遍历将继续；当 `visitor` 返回 false 时，遍历将结束。

另请参阅：

- [visitDirectChildren]，它按 `build` 顺序遍历此 [InlineSpan] 的直接子节点，无论这些子节点是否有内容。

### visitDirectChildren

```dart
bool visitDirectChildren(InlineSpanVisitor visitor)
```

对此 [InlineSpan] 的每个直接子节点调用 `visitor`。

访问直接子节点的顺序，与它们在 [build] 方法中被添加到 [ui.ParagraphBuilder] 的顺序相同，这也是这些子 [InlineSpan] 在文本中的逻辑顺序。

遍历会在访问完所有直接子节点后停止，或在 `visitor` 回调对某个直接子节点返回 `false` 时停止。此方法本身会返回一个 `bool`，表示 `visitor` 回调是否对所有直接子节点都返回了 `true`。

另请参阅：

- [visitChildren]，如果此 [InlineSpan] 有内容，会对其及其所有有内容的后代执行前序遍历。
