---
title: SemanticsNode
slug: SemanticsNode-class
---

表示某些语义数据的节点。

语义树在流水线的语义阶段（即 [PipelineOwner.flushSemantics] 期间）维护，该阶段发生在合成之后。随后，语义树会被上传到引擎，供辅助技术使用。

## 构造函数

### new

```dart
SemanticsNode({Key? key, VoidCallback? showOnScreen})
```

创建一个语义节点。

每个语义节点都有一个唯一标识符，该标识符在节点创建时被分配。

### root

```dart
SemanticsNode.root({
  Key? key,
  VoidCallback? showOnScreen,
  required SemanticsOwner owner,
})
```

创建一个代表语义树根节点的语义节点。

根节点被分配标识符 0。

## 实例属性

### areUserActionsBlocked

no setter
用户是否可以在辅助技术中与此节点交互。

即使此值为 true，此节点仍可以获得无障碍焦点。将此值设为 true 会阻止用户激活与指针相关的 [SemanticsAction]，例如 [SemanticsAction.tap] 或 [SemanticsAction.longPress]。

### attached

no setter
此节点所属的语义树是否已附加到某个 [SemanticsOwner]。

此值在调用 [attach] 期间变为 true。

此值在调用 [detach] 期间变为 false。

### attributedDecreasedValue

no setter
执行 [SemanticsAction.decrease] 操作后 [value] 或 [attributedValue] 将拥有的值，采用 [AttributedString] 格式。

仅当此节点上可执行 [SemanticsAction.decrease] 操作时，此属性才有效。

朗读方向由 [textDirection] 指定。

另请参阅 [decreasedValue]，它仅暴露原始文本。

### attributedHint

no setter
对该节点执行操作后所产生结果的简要描述，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [hint]，它仅暴露原始文本。

### attributedIncreasedValue

no setter
执行 [SemanticsAction.increase] 操作后 [value] 或 [attributedValue] 将拥有的值，采用 [AttributedString] 格式。

仅当此节点上可执行 [SemanticsAction.increase] 操作时，此属性才有效。

朗读方向由 [textDirection] 指定。

另请参阅 [increasedValue]，它仅暴露原始文本。

### attributedLabel

no setter
此节点的文本描述，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [label]，它仅暴露原始文本。

### attributedValue

no setter
该节点当前值的文本描述，采用 [AttributedString] 格式。

朗读方向由 [textDirection] 指定。

另请参阅 [value]，它仅暴露原始文本。

### childrenCount

no setter
此节点按命中测试（绘制）顺序排列的子节点数量。

### childrenCountInTraversalOrder

no setter
此节点按遍历顺序排列的子节点数量。

### controlsNodes

no setter
{@template flutter.semantics.SemanticsNode.controlsNodes}
此节点所控制组件的 [SemanticsNode.identifier]。
{@endtemplate}

{@macro flutter.semantics.SemanticsProperties.controlsNodes}

### currentValueLength

no setter
当前已输入到可编辑文本字段中的字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在设置了 [SemanticsFlag.isTextField] 时设置此项。当设置了 [maxValueLength] 时，必须设置此项。

### debugIsDirty

no setter
启用断言时，返回该节点是否被标记为脏（dirty）。

否则返回 null。

此 getter 仅供框架单元测试使用，应用程序不得依赖其值。

### decreasedValue

no setter
执行 [SemanticsAction.decrease] 操作后 [value] 将拥有的值。

仅当此节点上可执行 [SemanticsAction.decrease] 操作时，此属性才有效。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedDecreasedValue] 的原始文本。

### depth

no setter
此节点在语义树中的深度。

在树中向下遍历时，节点的深度会单调递增。兄弟节点之间的深度没有任何保证。

深度用于确保节点按深度顺序被处理。

### flagsCollection

no setter
语义标志。

### hasChildren

no setter
此节点是否拥有非零数量的子节点。

### headingLevel

no setter
该组件在屏幕结构层次中作为标题的级别。值为 1 表示最高的结构层级，值为 2 表示下一级，依此类推。

### hint

no setter
对该节点执行操作后所产生结果的简要描述。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedHint] 的原始文本。

### hintOverrides

no setter
提供在受支持平台上覆盖默认提示的提示值。

### hitTestBehavior

no setter
{@macro flutter.semantics.SemanticsProperties.hitTestBehavior}

### id

no setter
此节点的唯一标识符。

根节点的 id 为 0。其他节点在附加到 [SemanticsOwner] 时会被分配一个唯一 id。如果节点被分离，其 id 将失效，不应再使用。

在极少数情况下，如果此节点被分离后又重新附加到 [SemanticsOwner]，其 id 可能会发生变化。这种情况仅应在应用生成了过多语义节点时发生。

### identifier

no setter
{@macro flutter.semantics.SemanticsProperties.identifier}

### increasedValue

no setter
执行 [SemanticsAction.increase] 操作后 [value] 将拥有的值。

仅当此节点上可执行 [SemanticsAction.increase] 操作时，此属性才有效。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedIncreasedValue] 的原始文本。

### indexInParent

此节点在其父节点的语义子节点列表中的索引。

这包括所有语义节点，而不仅仅是当前在子节点列表中的节点。例如，如果某个可滚动组件有五个子项，但前两个不可见（因而未包含在子节点列表中），那么最后一个节点的索引仍然是 4。

### inputType

no setter
{@template flutter.semantics.SemanticsNode.inputType}
可编辑节点的输入类型。

此属性仅在此节点表示文本字段时使用。

辅助技术使用此属性向用户提供更好的信息。例如，屏幕阅读器在文本字段获得焦点时会朗读其输入类型。
{@endtemplate}

### isInvisible

no setter
此节点是否不可见。

如果某个节点的 [rect] 位于屏幕边界之外、因而用户无法触及，并且其语义信息未按 [isMergedIntoParent] 所指示的那样合并到一个（部分）可见的父节点中，则认为该节点不可见。

可以安全地将不可见节点从语义树中移除，而不会丢失与描述屏幕上当前显示内容相关的语义信息。

### isMergedIntoParent

no setter
此节点是否将其语义信息合并到某个祖先节点中。

此值表示此节点是否存在任何将 [mergeAllDescendantsIntoThisNode] 设为 true 的祖先节点。

### isMultiline

no setter
如果此节点表示一个文本字段，此属性表示它是否为多行文本字段。

### isPartOfNodeMerging

no setter
此节点是否参与了语义信息的合并。

如果该节点被合并到某个祖先节点中，或者有后代节点被合并到此节点中，则返回 true。

另请参阅：

- [isMergedIntoParent]
- [mergeAllDescendantsIntoThisNode]

### key

在兄弟节点列表中唯一标识此节点。

键（Key）用于语义树的构建过程，不会被传递给引擎。

### label

no setter
此节点的文本描述。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedLabel] 的原始文本。

### linkUrl

no setter
此节点所链接到的 URL。

### maxValue

no setter
{@macro flutter.semantics.SemanticsProperties.maxValue}

### maxValueLength

no setter
可以输入到可编辑文本字段中的最大字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在设置了 [SemanticsFlag.isTextField] 时设置此项。默认为 null，表示不对该文本字段施加限制。

### mergeAllDescendantsIntoThisNode

no setter
此节点及其所有后代是否应被视为一个逻辑实体。

### minValue

no setter
{@macro flutter.semantics.SemanticsProperties.minValue}

### owner

no setter
此节点的所有者（如果未附加，则为 null）。

此节点所属的整个语义树都拥有相同的所有者。

### parent

no setter
此节点在语义树中的父节点。

语义树中根节点的 [parent] 为 null。

### parentPaintClipRect

祖先节点应用于此节点的绘制裁剪区域。

以该节点的坐标系表示。如果未应用任何裁剪，则可能为 null。

位于此矩形之外的后代 [SemanticsNode] 要么会被排除在语义树之外（如果它们与 [parentSemanticsClipRect] 没有重叠），要么会被包含在内并标记为隐藏（如果它们与 [parentSemanticsClipRect] 有重叠）。

此矩形完全被 [parentSemanticsClipRect] 包含。

如果此矩形为 null，则 [parentSemanticsClipRect] 也必须为 null。

### parentSemanticsClipRect

祖先节点应用于此节点的语义裁剪区域。

以该节点的坐标系表示。如果未应用任何裁剪，则可能为 null。

位于此矩形之外的后代 [SemanticsNode] 会被排除在语义树之外。与此矩形有重叠、但位于 [parentPaintClipRect] 之外的后代 [SemanticsNode] 会被包含在树中，但会被标记为隐藏，因为它们被假定在屏幕上不可见。

如果此矩形为 null，则所有位于 [parentPaintClipRect] 之外的后代 [SemanticsNode] 都会被排除在树之外。

如果此矩形非 null，则它必须完全包含 [parentPaintClipRect]。如果 [parentPaintClipRect] 为 null，则此属性也为 null。

### platformViewId

no setter
该平台视图的 id，其语义节点将作为此节点的子节点被添加进来。

如果此值非 null，则该 SemanticsNode 不得拥有任何子节点，因为它们会被所引用平台视图的语义节点替换。

另请参阅：

- [AndroidView]，即 Android 上的平台视图。
- [UiKitView]，即 iOS 上的平台视图。

### rect

no setter
此节点在其坐标系中的边界框。

### role

no setter
{@template flutter.semantics.SemanticsNode.role}
此节点所代表的角色

语义节点的角色有助于屏幕阅读器等辅助技术正确理解 UI 并与之交互。

有关可能角色的列表，请参阅 [SemanticsRole]。
{@endtemplate}

### scrollChildCount

no setter
对语义有贡献的可滚动子项总数。

如果子项数量未知或无界，则此值为 null。

### scrollExtentMax

no setter
如果该节点可滚动，表示 [scrollPosition] 的有效范围内的最大值。

如果滚动是无界的，此值可能为无穷大。

另请参阅：

- [ScrollPosition.maxScrollExtent]，此值通常取自该处。

### scrollExtentMin

no setter
如果该节点可滚动，表示 [scrollPosition] 的有效范围内的最小值。

如果滚动是无界的，此值可能为无穷大。

另请参阅：

- [ScrollPosition.minScrollExtent]，此值通常取自该处。

### scrollIndex

no setter
滚动节点中第一个可见语义子项的索引。

### scrollPosition

no setter
如果该节点可滚动，表示当前的滚动位置，单位为逻辑像素。

属性 [scrollExtentMin] 和 [scrollExtentMax] 表示该属性的有效范围。[scrollPosition] 的值可能（临时）超出该范围，例如在过度滚动期间。

另请参阅：

- [ScrollPosition.pixels]，此值通常取自该处。

### sortKey

no setter
决定此节点在遍历排序顺序中，相对于其兄弟节点的位置。

用于描述平台无障碍服务（例如 iOS 上的 VoiceOver 和 Android 上的 TalkBack）遍历该语义节点的顺序。

### tags

此节点被打上的 [SemanticsTag] 标签。

标签用于语义树的构建过程，不会被传递给引擎。

### textDirection

no setter
[label]、[value]、[hint]、[increasedValue] 和 [decreasedValue] 的朗读方向。

### textSelection

no setter
如果此节点表示一个文本字段，则为 [value] 中当前选中的文本（或光标位置）。

### tooltip

no setter
该组件工具提示的文本描述。

朗读方向由 [textDirection] 指定。

### transform

no setter
从此节点的坐标系到其父节点坐标系的变换。

默认情况下，该变换为 null，表示恒等变换（即此节点与其父节点拥有相同的坐标系）。

### traversalChildIdentifier

no setter
{@macro flutter.semantics.SemanticsProperties.traversalChildIdentifier}

### traversalParent

no setter
此节点在遍历顺序中的真实父节点。

这在 [OverlayPortal] 或类似场景中很有用，此时节点的命中测试父节点（即 [parent]）与其遍历父节点（即 [traversalParent]）不同。如果此节点表示一个 overlay portal 子节点，则 [traversalParent] 是其在遍历顺序中的 overlay portal 父节点；否则，它与 [parent] 相同。当需要按遍历顺序更新此节点的变换时，会用到 [traversalParent]。

### traversalParentIdentifier

no setter
{@macro flutter.semantics.SemanticsProperties.traversalParentIdentifier}

### validationResult

no setter
{@macro flutter.semantics.SemanticsProperties.validationResult}

### value

no setter
该节点当前值的文本描述。

朗读方向由 [textDirection] 指定。

此属性暴露 [attributedValue] 的原始文本。

## 实例方法

### attach

```dart
void attach(SemanticsOwner owner)
```

将此节点标记为已附加到给定的所有者。

### debugListChildrenInOrder

```dart
List<SemanticsNode> debugListChildrenInOrder(
  DebugSemanticsDumpOrder childOrder,
)
```

按指定顺序返回此节点的直接子节点列表。

### detach

```dart
void detach()
```

将此节点标记为已从其所有者分离。

### getSemanticsData

```dart
SemanticsData getSemanticsData()
```

返回此节点语义的摘要。

如果此节点设置了 [mergeAllDescendantsIntoThisNode]，则返回的数据会包含此节点后代的信息；否则，返回的数据与此节点上的数据一致。

### hasFlag

```dart
bool hasFlag(SemanticsFlag flag)
```

此节点当前是否具有给定的 [SemanticsFlag]。

### isTagged

```dart
bool isTagged(SemanticsTag tag)
```

此节点是否被打上了 `tag` 标签。

### sendEvent

```dart
void sendEvent(SemanticsEvent event)
```

发送一个与此 [SemanticsNode] 关联的 [SemanticsEvent]。

应发送语义事件，以将 UI 的变化告知感兴趣的各方（例如操作系统的无障碍系统）。

### toStringDeep

```dart
String toStringDeep({
  String prefixLineOne = '',
  String? prefixOtherLines,
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  DebugSemanticsDumpOrder childOrder = DebugSemanticsDumpOrder.traversalOrder,
  int wrapWidth = 65,
})
```

override
返回此节点及其后代的字符串表示形式。

[SemanticsNode] 的子节点打印顺序由 [childOrder] 参数控制。

### updateWith

```dart
void updateWith({
  required SemanticsConfiguration? config,
  List<SemanticsNode>? childrenInInversePaintOrder,
})
```

重新配置此对象的属性，以描述 `config` 参数中提供的配置以及 `childrenInInversePaintOrder` 参数中列出的子节点。

这些参数可以为 null，表示一个空配置（所有值均为默认值，没有子节点）。

不会保留对 [SemanticsConfiguration] 对象的引用，但子节点列表会被原样使用，因此在此调用之后不应再更改该列表。

### visitChildren

```dart
void visitChildren(SemanticsNodeVisitor visitor)
```

访问此节点的直接子节点。

此函数会对每个直接子节点调用 visitor，直到 visitor 返回 false 为止。
