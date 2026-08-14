---
title: DiagnosticableTree
slug: DiagnosticableTree-class
---

一个基类，用于提供字符串和 [DiagnosticsNode] 调试表示形式，描述某个对象的属性及其子项。

字符串调试表示是从中间态的 [DiagnosticsNode] 表示生成的。[DiagnosticsNode] 表示还会被显示交互式对象与属性树的调试工具使用。

另请参阅：

- [DiagnosticableTreeMixin]，实现此类的一个 mixin。
- [Diagnosticable]，若对象没有子项，应改用此类来提供诊断信息。

## 构造函数

### new

```dart
const DiagnosticableTree()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可用于 const 表达式中。

## 实例方法

### debugDescribeChildren

```dart
List<DiagnosticsNode> debugDescribeChildren()
```

返回一个 [DiagnosticsNode] 对象列表，描述此节点的子项。

处于离屏（offstage）状态的子项，添加时应将 `style` 设置为 [DiagnosticsTreeStyle.offstage]，以表明它们处于离屏状态。

该列表不得包含任何 null 项。如果存在需要报告的显式 null 子项，可考虑使用 [DiagnosticsNode.message] 或 [DiagnosticsProperty<Object>] 作为可提供的 [DiagnosticsNode] 对象。

被 [toStringDeep]、[toDiagnosticsNode] 和 [toStringShallow] 使用。

另请参阅：

- [RenderTable.debugDescribeChildren]，为其子节点提供了高质量的自定义描述。

### toStringDeep

```dart
String toStringDeep({
  String prefixLineOne = '',
  String? prefixOtherLines,
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  int wrapWidth = 65,
})
```

返回此节点及其后代节点的字符串表示形式。

`prefixLineOne` 会被添加到输出第一行的开头。`prefixOtherLines` 会被添加到其余每一行的开头。如果 `prefixOtherLines` 为 null，则每一行都使用 `prefixLineOne`。默认情况下不加任何前缀。

`minLevel` 指定输出中包含的属性所需的最低 [DiagnosticLevel]。

`wrapWidth` 指定应用自动换行的列号。

[toStringDeep] 方法还接受其他参数，但那些参数仅供递归处理后代节点时内部使用，可以忽略。

另请参阅：

- [toString]，简要描述该对象，但不包括其子项。
- [toStringShallow]，详细描述该对象，但不包括其子项。

### toStringShallow

```dart
String toStringShallow({
  String joiner = ', ',
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
})
```

返回该对象的单行详细描述。

此描述通常会比较长。它包含与 [toStringDeep] 相同的信息，但不会递归处理任何子项。

`joiner` 指定从 [debugFillProperties] 得到的各部分之间使用的分隔字符串。传入类似 `'\n '` 这样的字符串会得到一个多行字符串，在对象名称下方缩进显示其属性（如同 [toString] 那样）。

`minLevel` 指定输出中包含的属性所需的最低 [DiagnosticLevel]。

另请参阅：

- [toString]，简要描述该对象。
- [toStringDeep]，描述以该对象为根的子树。
