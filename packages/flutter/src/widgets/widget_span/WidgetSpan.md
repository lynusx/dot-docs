---
title: WidgetSpan
slug: WidgetSpan-class
---

一个不可变组件，会内嵌于文本中显示。

[child] 属性即为将被嵌入的组件。子组件的宽度会受段落宽度的约束。

[child] 属性可以（在适用的情况下）包含它自己的 [Widget] 子组件，包括 [Text] 和 [RichText] 组件，而这些组件还可以包含额外的 [WidgetSpan]。子级的 [Text] 和 [RichText] 组件会被独立布局，并在父级文本布局中占据一块矩形空间。

如果直接将 [WidgetSpan] 传给 [TextPainter]，它会被忽略。要正确地布局并绘制 [child] 组件，应将 [WidgetSpan] 传给 [Text.rich] 组件。

{@tool snippet}

一个卡片，内嵌显示 `Hello World!` 于 TextSpan 树中。

```dart
const Text.rich(
  TextSpan(
    children: <InlineSpan>[
      TextSpan(text: 'Flutter is'),
      WidgetSpan(
        child: SizedBox(
          width: 120,
          height: 50,
          child: Card(
            child: Center(
              child: Text('Hello World!')
            )
          ),
        )
      ),
      TextSpan(text: 'the best!'),
    ],
  )
)
```

{@end-tool}

[WidgetSpan] 会把 [WidgetSpan.child] 的语义信息贡献给语义树。

另请参阅：

- [TextSpan]：在 [InlineSpan] 树中表示文本的节点。
- [Text]：用于显示统一样式文本的组件。
- [RichText]：用于对文本渲染进行更精细控制的组件。
- [TextPainter]：用于在 [Canvas] 上绘制 [InlineSpan] 对象的类。

## 构造函数

### new

```dart
const WidgetSpan({
  required Widget child,
  ui.PlaceholderAlignment alignment,
  TextBaseline? baseline,
  TextStyle? style,
})
```

用给定的值创建一个 [WidgetSpan]。

[WidgetSpan] 是 [InlineSpan] 树中的一个叶子节点。子组件的宽度会受其所处段落宽度的约束。子组件的高度不受约束，可能导致文本溢出并被省略/截断。

可以通过 [style] 属性提供一个 [TextStyle]，但只有其中的 decoration、foreground、background 和 spacing 选项会被使用。

## 静态方法

### extractFromInlineSpan

```dart
List<Widget> extractFromInlineSpan(
  InlineSpan span,
  TextScaler textScaler,
)
```

一个辅助函数，用于从给定的 [InlineSpan] 中按前序遍历提取 [WidgetSpan]，并以组件列表的形式返回。

`textScaler` 是用于缩放内容的缩放策略。

该函数被 [EditableText] 和 [RichText] 使用，因此通常不需要直接调用它。

## 实例属性

### child

要内嵌显示于文本中的组件。

## 实例方法

### build

```dart
void build(
  ui.ParagraphBuilder builder, {
  TextScaler textScaler = TextScaler.noScaling,
  List<PlaceholderDimensions>? dimensions,
})
```

重写
如果已经为该组件计算出尺寸，则向该段落构建器（paragraph builder）添加一个占位框。

尺寸通过 `dimensions` 提供，其中应包含组件与已布局尺寸按顺序一一对应的映射关系。如果未提供对应的尺寸，该组件会被跳过。

`textScaler` 会作用于该组件已布局的尺寸上。

### debugAssertIsValid

```dart
bool debugAssertIsValid()
```

重写
在调试模式下，如果对象配置无效，则抛出异常；否则返回 true。

该方法用于如下用法：

```dart
assert(myWidgetSpan.debugAssertIsValid());
```

### getSpanForPosition

```dart
InlineSpan? getSpanForPosition(TextPosition position)
```

重写
返回文本中包含给定位置的 text span。

### visitChildren

```dart
bool visitChildren(InlineSpanVisitor visitor)
```

重写
对该 [WidgetSpan] 调用 `visitor`。它没有子 span 可供遍历。
