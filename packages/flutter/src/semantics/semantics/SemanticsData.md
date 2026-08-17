---
title: SemanticsData
slug: SemanticsData-class
---

关于 [SemanticsNode] 对象的摘要信息。

某个语义节点可能会 [SemanticsNode.mergeAllDescendantsIntoThisNode]，这意味着该语义节点上的各个字段无法完整描述该节点处的语义。此数据结构包含该节点的完整语义。

通常通过 [SemanticsNode.getSemanticsData] 获取。

## 构造函数

### new

```dart
SemanticsData({
  required SemanticsFlags flagsCollection,
  required int actions,
  required String identifier,
  required Object? traversalParentIdentifier,
  required Object? traversalChildIdentifier,
  required AttributedString attributedLabel,
  required AttributedString attributedValue,
  required AttributedString attributedIncreasedValue,
  required AttributedString attributedDecreasedValue,
  required AttributedString attributedHint,
  required String tooltip,
  required TextDirection? textDirection,
  required Rect rect,
  required TextSelection? textSelection,
  required int? scrollIndex,
  required int? scrollChildCount,
  required double? scrollPosition,
  required double? scrollExtentMax,
  required double? scrollExtentMin,
  required int? platformViewId,
  required int? maxValueLength,
  required int? currentValueLength,
  required int headingLevel,
  required Uri? linkUrl,
  required SemanticsRole role,
  required Set<String>? controlsNodes,
  required SemanticsValidationResult validationResult,
  required ui.SemanticsHitTestBehavior hitTestBehavior,
  required SemanticsInputType inputType,
  required Locale? locale,
  required String? minValue,
  required String? maxValue,
  Set<SemanticsTag>? tags,
  Matrix4? transform,
  List<int>? customSemanticsActionIds,
})
```

创建一个语义数据对象。

如果 [label] 不为空，则 [textDirection] 也不得为 null。

## 实例属性

### actions

适用于此节点的 [SemanticsAction] 位字段。

### attributedDecreasedValue

执行 [SemanticsAction.decrease] 操作后 [value] 将变成的值，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [decreasedValue]，它仅暴露原始文本。

### attributedHint

对该节点执行操作后所产生结果的简要描述，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [hint]，它仅暴露原始文本。

### attributedIncreasedValue

执行 [SemanticsAction.increase] 操作后 [value] 将变成的值，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [increasedValue]，它仅暴露原始文本。

### attributedLabel

该节点当前标签的文本描述，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [label]，它仅暴露原始文本。

### attributedValue

该节点当前值的文本描述，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [value]，它仅暴露原始文本。

### controlsNodes

{@macro flutter.semantics.SemanticsNode.controlsNodes}

{@macro flutter.semantics.SemanticsProperties.controlsNodes}

### currentValueLength

当前已输入到可编辑文本字段中的字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在设置了 [SemanticsFlag.isTextField] 时设置此项。当设置了 [maxValueLength] 时，必须同时设置此项。

### customSemanticsActionIds

此节点的自定义语义操作和标准操作覆盖的标识符。

该列表必须按升序排列。

另请参阅：

- [CustomSemanticsAction]，其中说明了自定义操作。

### decreasedValue

no setter
执行 [SemanticsAction.decrease] 操作后 [value] 将变成的值。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedDecreasedValue] 的原始文本。

### flags

no setter
适用于此节点的 [SemanticsFlag] 位字段。

### flagsCollection

语义标志。

### headingLevel

表示此子树代表一个标题。

值为 0 表示这不是标题。该值应为 1 到 6 之间的数字，表示作为标题的层级。

### hint

no setter
对该节点执行操作后所产生结果的简要描述。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedHint] 的原始文本。

### hitTestBehavior

{@macro flutter.semantics.SemanticsProperties.hitTestBehavior}

### identifier

{@macro flutter.semantics.SemanticsProperties.identifier}

### increasedValue

no setter
执行 [SemanticsAction.increase] 操作后 [value] 将变成的值。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedIncreasedValue] 的原始文本。

### inputType

{@macro flutter.semantics.SemanticsNode.inputType}

### label

no setter
该节点当前标签的文本描述。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedLabel] 的原始文本。

### linkUrl

此节点所链接到的 URL。

另请参阅：

- [SemanticsFlag.isLink]，用于表示此节点是一个链接。

### locale

此语义节点的语言区域。

辅助技术使用此属性来正确解读此语义节点的内容。

### maxValue

{@macro flutter.semantics.SemanticsProperties.maxValue}

### maxValueLength

可以输入到可编辑文本字段中的最大字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在设置了 [SemanticsFlag.isTextField] 时设置此项。默认为 null，表示不对该文本字段施加限制。

### minValue

{@macro flutter.semantics.SemanticsProperties.minValue}

### platformViewId

该平台视图的 id，其语义节点将作为此节点的子节点被添加进来。

如果此值非 null，则该 SemanticsNode 不得拥有任何子节点，因为它们会被所引用平台视图的语义节点替换。

另请参阅：

- [AndroidView]，即 Android 上的平台视图。
- [UiKitView]，即 iOS 上的平台视图。

### rect

此节点在其坐标系中的边界框。

### role

{@macro flutter.semantics.SemanticsNode.role}

### scrollChildCount

对语义有贡献的可滚动子项总数。

如果子项数量未知或无界，则此值为 null。

### scrollExtentMax

如果该节点可滚动，表示 [scrollPosition] 的有效范围内的最大值。

如果滚动是无界的，此值可能为无穷大。

另请参阅：

- [ScrollPosition.maxScrollExtent]，此值通常取自该处。

### scrollExtentMin

如果该节点可滚动，表示 [scrollPosition] 的有效范围内的最小值。

如果滚动是无界的，此值可能为无穷大。

另请参阅：

- [ScrollPosition.minScrollExtent]，此值通常取自该处。

### scrollIndex

滚动节点中第一个可见语义子项的索引。

### scrollPosition

如果该节点可滚动，表示当前的滚动位置，单位为逻辑像素。

属性 [scrollExtentMin] 和 [scrollExtentMax] 表示该属性的有效范围。[scrollPosition] 的值可能（临时）超出该范围，例如在过度滚动期间。

另请参阅：

- [ScrollPosition.pixels]，此值通常取自该处。

### tags

与此节点关联的 [SemanticsTag] 集合。

### textDirection

[label]、[value]、[increasedValue]、[decreasedValue] 和 [hint] 中文本的朗读方向。

### textSelection

如果此节点表示一个文本字段，则为 [value] 中当前选中的文本（或光标位置）。

### tooltip

该组件工具提示的文本描述。

朗读方向由 [textDirection] 指定。

### transform

从此节点的坐标系到其父节点坐标系的变换。

默认情况下，该变换为 null，表示恒等变换（即此节点与其父节点拥有相同的坐标系）。

### traversalChildIdentifier

{@macro flutter.semantics.SemanticsProperties.traversalChildIdentifier}

### traversalParentIdentifier

{@macro flutter.semantics.SemanticsProperties.traversalParentIdentifier}

### validationResult

{@macro flutter.semantics.SemanticsProperties.validationResult}

### value

no setter
该节点当前值的文本描述。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedValue] 的原始文本。

## 实例方法

### hasAction

```dart
bool hasAction(SemanticsAction action)
```

[actions] 中是否包含给定操作。

### hasFlag

```dart
bool hasFlag(SemanticsFlag flag)
```

[flags] 中是否包含给定标志。
