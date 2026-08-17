---
title: SemanticsUpdateBuilder
slug: SemanticsUpdateBuilder-class
---

一个用于创建 [SemanticsUpdate] 对象的对象。

创建完成后，[SemanticsUpdate] 对象可传给 [PlatformDispatcher.updateSemantics]，以更新传达给用户的语义信息。

## 构造函数

### new

```dart
SemanticsUpdateBuilder()
```

创建一个空的 [SemanticsUpdateBuilder] 对象。

## 实例方法

### build

```dart
SemanticsUpdate build()
```

创建一个 [SemanticsUpdate] 对象，封装此对象所记录的各项更新。

返回的对象可传给 [PlatformDispatcher.updateSemantics]，以实际更新系统保留的语义信息。

调用 build 之后，此对象将无法继续使用。

### updateCustomAction

```dart
void updateCustomAction({
  required int id,
  String? label,
  String? hint,
  int overrideId = -1,
})
```

更新与给定 `id` 关联的自定义语义操作。

暴露给用户的操作名称是 `label`。对于重写标准操作的情况，此值会被忽略。

`hint` 应描述执行该操作后会发生什么，而不是描述完成一次点击的方式。例如，应使用"删除"而非"双击以删除"。

`hint` 和 `label` 的文本方向与全局窗口相同。

对于重写标准操作的情况，`overrideId` 对应一个 [SemanticsAction.index] 值；对于自定义操作，不应提供此参数。

### updateNode

```dart
void updateNode({
  required int id,
  required SemanticsFlags flags,
  required int actions,
  required int maxValueLength,
  required int currentValueLength,
  required int textSelectionBase,
  required int textSelectionExtent,
  required int platformViewId,
  required int scrollChildren,
  required int scrollIndex,
  required int traversalParent,
  required double scrollPosition,
  required double scrollExtentMax,
  required double scrollExtentMin,
  required Rect rect,
  required String identifier,
  required String label,
  required List<StringAttribute> labelAttributes,
  required String value,
  required List<StringAttribute> valueAttributes,
  required String increasedValue,
  required List<StringAttribute> increasedValueAttributes,
  required String decreasedValue,
  required List<StringAttribute> decreasedValueAttributes,
  required String hint,
  required List<StringAttribute> hintAttributes,
  required String tooltip,
  required TextDirection? textDirection,
  required Float64List transform,
  required Float64List hitTestTransform,
  required Int32List childrenInTraversalOrder,
  required Int32List childrenInHitTestOrder,
  required Int32List additionalActions,
  int headingLevel = 0,
  String linkUrl = '',
  SemanticsRole role = SemanticsRole.none,
  required List<String>? controlsNodes,
  SemanticsValidationResult validationResult = SemanticsValidationResult.none,
  SemanticsHitTestBehavior hitTestBehavior = SemanticsHitTestBehavior.defer,
  required SemanticsInputType inputType,
  required Locale? locale,
  required String minValue,
  required String maxValue,
})
```

更新与给定 `id` 关联节点的信息。

语义节点构成一棵树，树的根节点 id 始终为零。`childrenInTraversalOrder` 和 `childrenInHitTestOrder` 是此节点直接子节点的 id：前者按遍历顺序枚举各子节点，后者按命中测试顺序枚举相同的子节点。这两个列表长度必须相同，且包含相同的 id，只能在 id 的排列顺序上有所不同。关于不同子节点顺序的更多信息，参阅 [DebugSemanticsDumpOrder]。

系统会保留当前可从根节点到达的所有节点。某次给定的更新不需要包含未发生变化节点的信息。如果某个节点在一次更新后已无法从根节点到达，该节点会被从树中丢弃。

`flags` 是应用于此节点的 [SemanticsFlag] 位字段。

`actions` 是此节点可执行的 [SemanticsAction] 位字段。如果用户希望在此节点上执行这些操作之一，会调用 [PlatformDispatcher.onSemanticsActionEvent]，并传入一个指定待执行操作的 [SemanticsActionEvent]。由于语义树是异步维护的，[PlatformDispatcher.onSemanticsActionEvent] 回调被调用时，其指定的操作有可能已不再可行。

`identifier` 是一个字符串，供通过查询无障碍层级来工作的 UI 自动化工具（如 Android UI Automator、iOS XCUITest 或 Appium）用来描述该节点，不会暴露给用户。

`label` 是描述此节点的字符串。`value` 属性以字符串形式描述该节点的当前值。执行 [SemanticsAction.increase] 操作后，`value` 字符串会变为 `increasedValue` 字符串；执行 [SemanticsAction.decrease] 操作后，`value` 字符串会变为 `decreasedValue` 字符串。`hint` 字符串描述在此节点上执行某个操作会产生的结果。所有这些字符串的阅读方向由 `textDirection` 给出。

`labelAttributes`、`valueAttributes`、`hintAttributes`、`increasedValueAttributes` 和 `decreasedValueAttributes` 分别是 `label`、`value`、`hint`、`increasedValue` 和 `decreasedValue` 所携带的 [StringAttribute] 列表。在此次语义更新期间，它们的内容不得改变。

`tooltip` 是一个字符串，描述用户悬停或长按此语义节点所支持组件时的附加信息。

`textSelectionBase` 和 `textSelectionExtent` 字段描述 `value` 内当前被选中的文本，值为 -1 表示当前没有文本选区的起点或终点。

`maxValueLength` 字段用于表示某个可编辑文本框对输入字符数量存在限制；如果为 -1，表示对输入字符数量没有限制。`currentValueLength` 字段表示该限制已被使用了多少。当 `maxValueLength` >= 0 时，`currentValueLength` 也必须 >= 0，否则应将其指定为 -1。

`platformViewId` 字段引用了某个平台视图，该视图的语义节点会作为此节点的子节点添加。如果指定了平台视图，`childrenInHitTestOrder` 和 `childrenInTraversalOrder` 必须为空。值为 -1 表示此节点未与任何平台视图关联。

对于可滚动节点，`scrollPosition` 以逻辑像素描述当前的滚动位置，`scrollExtentMax` 和 `scrollExtentMin` 描述 `scrollPosition` 可取值范围的最大值和最小值，两者都可以（或其中一个可以）为无穷大，以表示无边界滚动。`scrollPosition` 的值（暂时）可以超出此范围，例如在过度滚动期间。`scrollChildren` 是提供语义信息的子节点总数，`scrollIndex` 是当前第一个可见、且提供语义信息的子节点的索引。

`traversalParent` 指定了在无障碍遍历中作为此节点逻辑父节点的语义节点的 ID。此参数仅由 Web 引擎用于在绘制顺序上未直接相连的节点之间建立父子关系。为确保正确的无障碍遍历，应将 `traversalParent` 设为逻辑遍历父节点的 ID。此参数是 Web 专属的，因为其他平台可以在按遍历顺序生成语义树时完成"嫁接"，嫁接之后遍历顺序和命中测试顺序会有所不同，这对其他平台是可以接受的；但 Web 引擎假定这两种顺序完全相同，因此无法在 Web 上提前完成嫁接，而是通过此参数在 Web 引擎中设置 `aria-owns` 属性来更新遍历顺序。值为 -1 表示没有特殊的遍历父节点。此参数在其他平台上没有任何效果。

`rect` 是此节点在其自身坐标系中所占据的区域。

`transform` 是一个将此节点的坐标系映射到其父节点坐标系的矩阵。

`headingLevel` 描述此节点是一个标题，以及此节点作为标题所代表的层级。值为 0 表示此节点不是标题，值为 1 或更大表示此节点是指定层级的标题，合法取值范围为 1 到 6（含两端）。此属性仅用于 Web 平台，在其他平台上没有任何效果。

`linkUrl` 描述此节点链接到的 URI。如果该节点不是链接，此值应为空字符串。

`role` 描述此节点的角色，如果未设置，默认为 [SemanticsRole.none]。

`locale` 描述此节点内容（即 label、value 和 hint）所使用的语言。

如果 `validationResult` 非空，表示某个表单字段的校验结果；如果为空，表示该节点未被校验，或校验结果未知。对于校验用户输入、但不使用此参数的表单字段，应使用其他方式向用户传达校验错误，例如将校验错误文本嵌入 label 中。

`hitTestBehavior` 描述此节点在命中测试期间应有的行为。设为 [SemanticsHitTestBehavior.defer]（默认值）时，平台会根据该节点自身的其他语义属性（不从父节点继承）推断出合适的行为，不同平台可能会以不同方式实现这一点。

例如，对话框等模态界面可以将此值设为 [SemanticsHitTestBehavior.opaque]，阻止指针事件到达其后方的内容；而非交互式的装饰性元素可以将此值设为 [SemanticsHitTestBehavior.transparent]，允许指针事件穿透。

另请参阅：

- https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/heading_role
- https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-level
- [SemanticsValidationResult]，描述 `validationResult` 参数的可能取值。
- [SemanticsHitTestBehavior]，描述命中测试的行为方式。
