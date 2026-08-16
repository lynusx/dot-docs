---
title: TextSpan
slug: TextSpan-class
---

一段不可变的文本片段。

[TextSpan] 对象可以通过其 [style] 属性设置样式，该样式会应用于 [text] 和 [children]。

[TextSpan] 对象可以只包含纯文本，也可以包含带有自身样式的子 [TextSpan] 对象，这些子对象的样式会（可能只是部分）覆盖此对象的 [style]。如果一个 [TextSpan] 同时具有 [text] 和 [children]，则 [text] 会被视为 [children] 列表开头一个未设置样式的 [TextSpan]。将 [TextSpan.text] 字段留空（null）会使该 [TextSpan] 在 [InlineSpan] 树中充当一个带有子列表的空节点。

要在 [Canvas] 上绘制 [TextSpan]，请使用 [TextPainter]；要在组件中显示文本片段，请使用 [RichText]。对于只有单一样式的文本，可考虑使用 [Text] 组件。

{@tool snippet}

文本"Hello world!"，黑色：

```dart
const TextSpan(
  text: 'Hello world!',
  style: TextStyle(color: Colors.black),
)
```

{@end-tool}

_[recognizer] 属性的文档中有更详细的示例代码。_

除非被 [TextSpan.semanticsLabel] 属性覆盖，否则 [TextSpan.text] 将被用作语义标签。[TextSpan.children] 列表中的任何 [PlaceholderSpan] 都会将其前后的文本分隔为两个语义节点。

另请参阅：

- [WidgetSpan]，[InlineSpan] 树中表示嵌入式内联组件的叶子节点。要在 [children] 列表中指定一个组件，请用 [WidgetSpan] 包裹该组件，该组件将在段落中以内联方式布局。
- [Text]，用于显示统一样式文本的组件。
- [RichText]，用于对文本渲染进行更精细控制的组件。
- [TextPainter]，用于在 [Canvas] 上绘制 [TextSpan] 对象的类。

## 构造函数

### new

```dart
const TextSpan({
  String? text,
  List<InlineSpan>? children,
  TextStyle? style,
  GestureRecognizer? recognizer,
  MouseCursor? mouseCursor,
  PointerEnterEventListener? onEnter,
  PointerExitEventListener? onExit,
  String? semanticsLabel,
  String? semanticsIdentifier,
  ui.Locale? locale,
  bool? spellOut,
})
```

使用给定的值创建一个 [TextSpan]。

要使此对象有意义，[text] 和 [children] 中至少应设置一个。

## 实例属性

### children

作为子项包含的其他文本片段。

如果 [text] 和 [children] 都非空，text 会排在 children 之前。

不支持在 [TextSpan] 创建后修改此列表，这样做可能产生意料之外的结果。

此列表不能包含任何 null 值。

### cursor

override
无 setter
返回 [mouseCursor] 的值。

此字段是 [MouseTrackerAnnotation] 所要求的，出于避免与文本光标混淆的考虑，未在公开 API 中直接暴露。

### locale

此文本片段及其子文本片段中文本的语言。

设置此文本片段的 locale 会影响 VoiceOver 或 TalkBack 等辅助技术朗读该文本的方式。

如果此文本片段包含其他子文本片段，除非子文本片段显式设置了不同的 locale，否则它们也会继承此文本片段的 locale。

### mouseCursor

鼠标悬停在此文本片段上时显示的鼠标光标。

如果 [recognizer] 非空，默认值为 [SystemMouseCursors.click]；否则为 [MouseCursor.defer]。

[TextSpan] 本身不实现命中测试或光标切换。负责绘制 [TextSpan] 的对象需要在其命中测试中返回该 [TextSpan]，并在该 [TextSpan] 的鼠标光标为 [MouseCursor.defer] 时提供正确的鼠标光标。

### recognizer

一个手势识别器，用于接收命中此文本片段的事件。

[InlineSpan] 本身不实现命中测试或事件分发。负责绘制 [InlineSpan] 的对象也负责分发事件。在渲染库中，这个对象就是 [RenderParagraph]，它对应于组件层中的 [RichText] 组件；这些对象不会在 [InlineSpan] 之间冒泡事件，因此 [recognizer] 只对直接命中该 [InlineSpan] 的 [text] 的事件有效，对其任何 [children] 均无效。

[InlineSpan] 也不管理手势识别器的生命周期。持有 [GestureRecognizer] 对象的代码必须在不再使用该 [InlineSpan] 对象时调用 [GestureRecognizer.dispose]。

{@tool snippet}

此示例展示了如何管理提供给 [InlineSpan] 对象的手势识别器的生命周期。它定义了一个 `BuzzingText` 组件，当用户长按以波浪绿色下划线标注的 "find the" 文本片段时，该组件使用 [HapticFeedback] 类使设备震动。命中测试由 [RichText] 组件处理。它还会将悬停时的鼠标光标改为 `precise`。

```dart
class BuzzingText extends StatefulWidget {
  const BuzzingText({super.key});

  @override
  State<BuzzingText> createState() => _BuzzingTextState();
}

class _BuzzingTextState extends State<BuzzingText> {
  late LongPressGestureRecognizer _longPressRecognizer;

  @override
  void initState() {
    super.initState();
    _longPressRecognizer = LongPressGestureRecognizer()
      ..onLongPress = _handlePress;
  }

  @override
  void dispose() {
    _longPressRecognizer.dispose();
    super.dispose();
  }

  void _handlePress() {
    HapticFeedback.vibrate();
  }

  @override
  Widget build(BuildContext context) {
    return Text.rich(
      TextSpan(
        text: 'Can you ',
        style: const TextStyle(color: Colors.black),
        children: <InlineSpan>[
          TextSpan(
            text: 'find the',
            style: const TextStyle(
              color: Colors.green,
              decoration: TextDecoration.underline,
              decorationStyle: TextDecorationStyle.wavy,
            ),
            recognizer: _longPressRecognizer,
            mouseCursor: SystemMouseCursors.precise,
          ),
          const TextSpan(
            text: ' secret?',
          ),
        ],
      ),
    );
  }
}
```

{@end-tool}

### semanticsIdentifier

此 [TextSpan] 语义节点的唯一标识符。

这在需要通过自动化工具唯一标识该 [TextSpan] 的文本内容、且不希望依赖可能具有动态性质的实际文本内容时非常有用。

### semanticsLabel

此 [TextSpan] 的替代语义标签。

如果存在此值，该文本片段的语义信息将使用此值而非实际文本。

这对于用完整文本值替换缩写或简写形式很有用：

```dart
const TextSpan(text: r'$$', semanticsLabel: 'Double dollars')
```

### spellOut

辅助技术是否应逐字符拼读此文本。

如果文本为 "hello world"，将此属性设置为 true 会使 VoiceOver 或 TalkBack 等辅助技术朗读 "h-e-l-l-o-space-w-o-r-l-d"，而不是完整的单词。这对密码或验证码之类的文本很有用。

如果此文本片段包含其他子文本片段，除非子文本片段显式设置了此属性，否则它们也会继承此属性。

如果未设置此属性，此文本片段会继承其父级的拼读设置。如果此文本片段没有父级，或父级没有拼读设置，则此文本片段默认不会逐字符拼读文本。

### text

此文本片段中包含的文本。

如果 [text] 和 [children] 都非空，text 会排在 children 之前。

此 getter 不包含其子项的内容。

## 实例方法

### build

```dart
void build(
  ui.ParagraphBuilder builder, {
  TextScaler textScaler = TextScaler.noScaling,
  List<PlaceholderDimensions>? dimensions,
})
```

override
将此对象的 [style]、[text] 和 [children] 应用到给定的 [ParagraphBuilder]，由此可获得一个 [Paragraph]。[Paragraph] 对象可以绘制到 [Canvas] 对象上。

比起直接使用此方法，使用 [TextPainter] 类将 [TextSpan] 对象绘制到 [Canvas] 对象上更为简便。

### debugAssertIsValid

```dart
bool debugAssertIsValid()
```

override
在调试模式下，如果对象配置无效，则抛出异常；否则返回 true。

此方法的预期用法如下：

```dart
assert(myTextSpan.debugAssertIsValid());
```

### getSpanForPositionVisitor

```dart
InlineSpan? getSpanForPositionVisitor(
  TextPosition position,
  Accumulator offset,
)
```

override
返回文本中包含给定位置的文本片段。

### visitChildren

```dart
bool visitChildren(InlineSpanVisitor visitor)
```

override
按前序遍历此 [TextSpan] 及其后代，并对每个含有文本的片段调用 [visitor]。

当 `visitor` 返回 true 时，遍历会继续；当 `visitor` 返回 false 时，遍历会结束。
