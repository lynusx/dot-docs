---
title: TextSelection
slug: TextSelection-class
---

代表一个选区的文本范围。

## 构造函数

### new

```dart
const TextSelection({
  required int baseOffset,
  required int extentOffset,
  TextAffinity affinity = TextAffinity.downstream,
  bool isDirectional = false,
})
```

创建一个文本选区。

### collapsed

```dart
const TextSelection.collapsed({
  required int offset,
  TextAffinity affinity = TextAffinity.downstream,
})
```

在给定偏移量处创建一个折叠（collapsed）选区。

折叠选区的起点和终点是同一个偏移量，因此它不包含任何字符，而是作为文本中的一个插入点。

### fromPosition

```dart
TextSelection.fromPosition(TextPosition position)
```

在给定的文本位置创建一个折叠选区。

折叠选区的起点和终点是同一个偏移量，因此它不包含任何字符，而是作为文本中的一个插入点。

## 实例属性

### affinity

当文本范围已折叠且存在不止一个视觉位置时（例如出现在换行处），指定绘制光标时该使用两个位置中的哪一个。

### base

no setter
选区起始的位置。

{@template flutter.services.TextSelection.TextAffinity}
所得 [TextPosition] 的 [TextAffinity] 取决于该文本位置相对于另一个选区端点的逻辑位置：

- 如果 [baseOffset] < [extentOffset]，[base] 的取值为 [TextAffinity.downstream]，[extent] 的取值为 [TextAffinity.upstream]。
- 如果 [baseOffset] > [extentOffset]，[base] 的取值为 [TextAffinity.upstream]，[extent] 的取值为 [TextAffinity.downstream]。
- 如果 [baseOffset] == [extentOffset]，[base] 和 [extent] 都取该折叠选区的 [affinity]。
  {@endtemplate}

可能大于、小于或等于 extent。

### baseOffset

选区起始处的偏移量。

可能大于、小于或等于 extent。

### extent

no setter
选区终止的位置。

当用户使用方向键调整选区时，改变的正是这个值。同样，如果当前主题在选区一侧绘制光标，这里就是绘制光标的位置。

{@macro flutter.services.TextSelection.TextAffinity}

可能大于、小于或等于 base。

### extentOffset

选区终止处的偏移量。

当用户使用方向键调整选区时，改变的正是这个值。同样，如果当前主题在选区一侧绘制光标，这里就是绘制光标的位置。

可能大于、小于或等于 base。

### isDirectional

此选区是否已经区分出了其 base 和 extent。

在某些平台上，base 和 extent 在用户首次调整选区之前是不会被区分的。此时，选区的起点或终点之一会成为 base，另一个则成为 extent 并随之调整。

## 实例方法

### copyWith

```dart
TextSelection copyWith({
  int? baseOffset,
  int? extentOffset,
  TextAffinity? affinity,
  bool? isDirectional,
})
```

基于当前选区创建一个新的 [TextSelection]，并覆盖所提供的参数。

### expandTo

```dart
TextSelection expandTo(
  TextPosition position, [
  bool extentAtIndex = false,
])
```

返回能够扩展当前选区、以包含给定 [TextPosition] 的最小 [TextSelection]。

如果给定的 [TextPosition] 已经在选区之内，则原样返回 `this`，不做改动。

返回的选区始终是当前选区的严格超集。换句话说，选区会扩大以包含给定的 [TextPosition]。

如果 extentAtIndex 为 true，那么无论 [TextSelection.extentOffset] 与 [TextSelection.baseOffset] 原本的顺序如何，[TextSelection.extentOffset] 都会被放置在给定索引处。否则，它们的原有顺序会被保留。

## 与 [extendTo] 的区别

与此方法不同，[extendTo] 是一种"支点"式操作：它固定住 [TextSelection.baseOffset]，只把 [TextSelection.extentOffset] 移动到给定的 [TextPosition]。它并不严格地扩大选区，可能会使选区折叠或翻转其顺序。

### extendTo

```dart
TextSelection extendTo(TextPosition position)
```

固定选区的 [TextSelection.baseOffset]，把 [TextSelection.extentOffset] 作为支点移动到给定的 [TextPosition]。

在某些情况下，此操作可能导致 [TextSelection.baseOffset] 和 [TextSelection.extentOffset] 互换，选区的大小也可能因此缩小。

## 与 [expandTo] 的区别

与此方法不同，[expandTo] 是严格的扩大操作：选区会被扩大以包含给定的 [TextPosition]，且不会缩小。
