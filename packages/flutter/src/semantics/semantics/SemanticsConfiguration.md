---
title: SemanticsConfiguration
slug: SemanticsConfiguration-class
---

描述与所属 [RenderObject] 关联的语义信息。

此配置中提供的信息用于生成语义树。

## 实例属性

### accessibilityFocusBlockType

no setter
所属 [RenderObject] 及其子树是否在无障碍焦点中被阻止（不同于输入焦点）。

### attributedDecreasedValue

no setter
执行 [SemanticsAction.decrease] 操作后 [value] 将拥有的值，采用 [AttributedString] 格式。

如果提供了 [SemanticsAction.decrease] 的处理器，并且设置了 [value] 或 [attributedValue] 中的一个，则必须设置 [attributedDecreasedValue] 或 [decreasedValue] 中的一个。

朗读方向由 [textDirection] 指定。

另请参阅：

- [decreasedValue]，此属性的原始文本。

### attributedHint

no setter
对该节点执行操作后所产生结果的简要描述，采用 [AttributedString] 格式。

在 iOS 上，此属性用于 `UIAccessibility` 协议中定义的 `accessibilityAttributedHint` 属性。在 Android 上，它会与 [attributedLabel] 和 [attributedValue] 按以下顺序拼接：[attributedValue]、[attributedLabel]、[attributedHint]。拼接后的值随后会用作 `Text` 描述。

朗读方向由 [textDirection] 指定。

另请参阅：

- [hint]，此属性的原始文本。

### attributedIncreasedValue

no setter
执行 [SemanticsAction.increase] 操作后 [value] 将拥有的值，采用 [AttributedString] 格式。

如果提供了 [SemanticsAction.increase] 的处理器，并且设置了 [value] 或 [attributedValue] 中的一个，则必须设置 [attributedIncreasedValue] 或 [increasedValue] 中的一个。

朗读方向由 [textDirection] 指定。

另请参阅：

- [increasedValue]，此属性的原始文本。

### attributedLabel

no setter
所属 [RenderObject] 的文本描述，采用 [AttributedString] 格式。

在 iOS 上，此属性用于 `UIAccessibility` 协议中定义的 `accessibilityAttributedLabel` 属性。在 Android 上，它会与 [attributedValue] 和 [attributedHint] 按以下顺序拼接：[attributedValue]、[attributedLabel]、[attributedHint]。拼接后的值随后会用作 `Text` 描述。

朗读方向由 [textDirection] 指定。

另请参阅：

- [label]，此属性的原始文本。

### attributedValue

no setter
所属 [RenderObject] 当前值的文本描述，采用 [AttributedString] 格式。

在 iOS 上，此属性用于 `UIAccessibility` 协议中定义的 `accessibilityAttributedValue` 属性。在 Android 上，它会与 [attributedLabel] 和 [attributedHint] 按以下顺序拼接：[attributedValue]、[attributedLabel]、[attributedHint]。拼接后的值随后会用作 `Text` 描述。

朗读方向由 [textDirection] 指定。

另请参阅：

- [value]，此属性的原始文本。
- [attributedIncreasedValue]，描述执行 [SemanticsAction.increase] 后 [value] 将变成的值。
- [attributedDecreasedValue]，描述执行 [SemanticsAction.decrease] 后 [value] 将变成的值。

### childConfigurationsDelegate

no setter
决定如何处理组件子树中产生的 [SemanticsConfiguration] 的委托。

这些 [SemanticsConfiguration] 由子树中的渲染对象产生，并希望向上合并到其父节点。此委托可以决定其中哪些应合并在一起形成兄弟 SemanticsNode，哪些应向上合并到父 SemanticsNode 中。

如果此语义配置的渲染对象是叶子节点，或者子渲染对象对语义没有贡献，则 [SemanticsConfiguration] 的输入列表可以为空。

### controlsNodes

no setter
此节点所控制组件的 [SemanticsNode.identifier]。

### currentValueLength

no setter
当前已输入到可编辑文本字段中的字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在 [isTextField] 为 true 时设置此项。当设置了 [maxValueLength] 时，必须设置此项。

### customSemanticsActions

no setter
每个支持的 [CustomSemanticsAction] 的处理器。

每当向节点添加自定义无障碍操作时，都会自动添加 [SemanticsAction.customAction] 操作。系统会创建一个处理器，该处理器使用传入的参数从此映射中查找自定义操作处理器，如果存在则调用它。

### decreasedValue

no setter
执行 [SemanticsAction.decrease] 操作后 [value] 将拥有的值。

设置此属性会覆盖 [attributedDecreasedValue]。

如果提供了 [SemanticsAction.decrease] 的处理器，并且设置了 [value] 或 [attributedValue] 中的一个，则必须设置 [attributedDecreasedValue] 或 [decreasedValue] 中的一个。

朗读方向由 [textDirection] 指定。

- [attributedDecreasedValue]，此属性的 [AttributedString] 版本。

### explicitChildNodes

此配置是否强制所属 [RenderObject] 中所有希望向语义树贡献语义信息的子节点，都以显式 [SemanticsNode] 的形式来贡献。

设为 false 时，所属 [RenderObject] 的子节点可以将其希望贡献给语义树的语义信息标注到其父节点的 [SemanticsNode] 上。设为 true 时，所属 [RenderObject] 的子节点向语义树贡献语义信息的唯一方式，是向树中引入新的显式 [SemanticsNode]。

此设置通常与 [isSemanticBoundary] 结合使用，以创建对子节点可写或不可写的语义边界。

### hasBeenAnnotated

no setter
此配置是否为空。

空配置不包含任何希望贡献给语义树的语义信息。

### hasImplicitScrolling

no setter
当用户尝试将焦点移动到屏幕外的子项时，平台是否可以滚动该语义节点。

例如，[ListView] 组件具有隐式滚动功能，以便用户可以轻松移动到下一组可见的子项；[TabBar] 组件不具有隐式滚动功能，以便用户在到达标签栏末尾时可以导航进入标签页主体。

### headingLevel

no setter
表示文档结构中的标题级别。

此属性仅用于 Web 语义，在其他平台上会被忽略。

### hint

no setter
对该节点执行操作后所产生结果的简要描述。

设置此属性会覆盖 [attributedHint]。

朗读方向由 [textDirection] 指定。

另请参阅：

- [attributedHint]，此属性的 [AttributedString] 版本。

### hintOverrides

no setter
提供在受支持平台上覆盖默认提示的提示值。

### hitTestBehavior

no setter
{@macro flutter.semantics.SemanticsProperties.hitTestBehavior}

### identifier

no setter
{@macro flutter.semantics.SemanticsProperties.identifier}

### increasedValue

no setter
执行 [SemanticsAction.increase] 操作后 [value] 将拥有的值。

设置此属性会覆盖 [attributedIncreasedValue]。

如果提供了 [SemanticsAction.increase] 的处理器，并且设置了 [value] 或 [attributedValue] 中的一个，则必须设置 [attributedIncreasedValue] 或 [increasedValue] 中的一个。

朗读方向由 [textDirection] 指定。

另请参阅：

- [attributedIncreasedValue]，此属性的 [AttributedString] 版本。

### indexInParent

no setter
此节点在其父节点的语义子节点列表中的索引。

这包括所有语义节点，而不仅仅是当前在子节点列表中的节点。例如，如果某个可滚动组件有五个子项，但前两个不可见（因而未包含在子节点列表中），那么最后一个节点的索引仍然是 4。

### inputType

no setter
{@macro flutter.semantics.SemanticsProperties.inputType}

### isBlockingSemanticsOfPreviouslyPaintedNodes

所属 [RenderObject] 是否使同一语义边界内先前绘制的其他 [RenderObject] 在无障碍功能上变得不可达。

如果设为 true，在深度优先先序遍历中排在此节点之前的所有兄弟节点和表亲节点的语义信息，都会从语义树中被丢弃，直到到达一个语义边界（由 [isSemanticBoundary] 定义）为止。

如果在同一节点上同时设置了 [isSemanticBoundary] 和 [isBlockingSemanticsOfPreviouslyPaintedNodes]，则所有先前绘制的兄弟节点和表亲节点都会被丢弃，直到下一个作为语义边界的祖先节点为止。

由 [RenderObject.visitChildrenForSemantics] 确定的绘制顺序，用于判断某个节点是否排在此节点之前。

### isBlockingUserActions

是否阻止渲染子树的指针相关用户操作。

将此值设为 true，会阻止用户在辅助技术中通过指针相关的 [SemanticsAction] 与产生此语义配置的渲染对象及其子树进行交互。

由此语义配置创建的 [SemanticsNode] 仍可被辅助技术聚焦，只有指针相关的 [SemanticsAction]（例如 [SemanticsAction.tap] 及其同类操作）会被阻止。

如果此语义配置被合并到某个父语义节点中，则只有来自此渲染对象及其子树中渲染对象的 [SemanticsAction] 会被阻止。

### isButton

no setter
所属 [RenderObject] 是否为按钮（true 表示是，false 表示否）。

### isCheckStateMixed

no setter
如果此节点具有用户可控制的三态状态，表示该状态是否处于混合状态。

如果所属 [RenderObject] 不具有用户可控制的选中/未选中状态，请勿调用此字段的 setter。

如果所属 [RenderObject] 不具有混合选中状态，则 getter 返回 null。

### isChecked

no setter
如果此节点具有用户可控制的布尔状态，表示该状态是选中还是未选中，分别对应 true 和 false。

如果所属 [RenderObject] 不具有用户可控制的选中/未选中状态，请勿调用此字段的 setter。

如果所属 [RenderObject] 不具有选中/未选中状态，则 getter 返回 null。

### isEnabled

no setter
所属 [RenderObject] 当前是否已启用。

禁用的对象不会响应用户交互。只有那些通常会响应用户交互、但当前不响应的对象（例如已禁用的按钮）才应被标记为禁用。

对于从不响应用户交互的对象（例如静态文本），不应调用该 setter。

如果所属 [RenderObject] 不支持启用/禁用这一概念，则 getter 会返回 null。

此属性不控制是否启用语义。如果希望为特定组件禁用语义，应使用 [ExcludeSemantics] 组件。

### isExpanded

no setter
如果此节点具有用户可控制的布尔状态，表示该状态是展开还是折叠，分别对应 true 和 false。

如果所属 [RenderObject] 不具有用户可控制的展开/折叠状态，请勿调用此字段的 setter。

如果所属 [RenderObject] 不具有展开/折叠状态，则 getter 返回 null。

### isFocusable

no setter
所属 [RenderObject] 是否能够持有输入焦点。

### isFocused

no setter
所属 [RenderObject] 当前是否持有输入焦点。

### isHeader

no setter
所属 [RenderObject] 是否为页眉（true 表示是，false 表示否）。

### isHidden

no setter
所属 [RenderObject] 是否被视为隐藏。

隐藏元素当前在屏幕上不可见，它们可能被其他元素遮挡，也可能位于视口可见区域之外。

隐藏元素无法通过常规触摸获得无障碍焦点，唯一能使其获得焦点的方式是通过线性导航将焦点移动到它们上面。

平台可以自由选择完全忽略隐藏元素，并鼓励新平台这样做。

通常应将元素完全排除在语义树之外，而不是将其标记为隐藏。将隐藏元素包含在语义树中，仅仅是为了绕过平台限制，主要用于在 iOS 上实现无障碍滚动。

### isImage

no setter
该语义节点是否代表一张图片。

### isInMutuallyExclusiveGroup

no setter
所属 RenderObject 是否对应于允许用户从多个互斥选项中选择一个的 UI。

例如，[Radio] 按钮处于互斥分组中，因为该组中只能有一个单选按钮被标记为 [isChecked]。

### isKeyboardKey

no setter
所属 [RenderObject] 是否为键盘按键（true 表示是，false 表示否）。

### isLink

no setter
所属 [RenderObject] 是否为链接（true 表示是，false 表示否）。

### isMergingSemanticsOfDescendants

no setter
所属 [RenderObject] 及其所有后代所提供的语义信息，是否应被视为一个逻辑实体。

如果设为 true，所属 [RenderObject] 的 [SemanticsNode] 的后代节点会将其语义信息合并到代表所属 [RenderObject] 的 [SemanticsNode] 中。

将此值设为 true 要求 [isSemanticBoundary] 也必须为 true。

### isMultiline

no setter
该文本字段是否为多行。

此选项通常与 [isTextField] 结合使用，用于表示该文本字段被配置为多行。

### isObscured

no setter
是否应遮蔽 [value]。

此选项通常与 [isTextField] 结合使用，用于表示该文本字段包含密码（或其他敏感信息）。这样做会指示屏幕阅读器不要朗读 [value]。

### isReadOnly

no setter
所属 [RenderObject] 是否为只读。

仅在 [isTextField] 为 true 时适用。

### isRequired

no setter
该语义节点是否具有必填状态。

如果所属 [RenderObject] 不具有用户可控制的必填状态，请勿调用此字段的 setter。

如果所属 [RenderObject] 不具有必填状态，则 getter 返回 null。

另请参阅：

- [SemanticsFlag.isRequired]，其中有关于必填节点的完整描述。

### isSelected

no setter
所属 [RenderObject] 是否被选中（true 表示是，false 表示否）。

这与拥有无障碍焦点不同。获得无障碍焦点的元素可能被选中，也可能未被选中；例如，[ListTile] 可以拥有无障碍焦点，但其 [ListTile.selected] 属性设为 false，此时它不会被标记为已选中。

### isSemanticBoundary

no setter
此配置的 [RenderObject] 所有者是否希望拥有自己的 [SemanticsNode]。

设为 true 时，与此配置的 [RenderObject] 所有者或其任何后代关联的语义信息都不会泄漏到父节点中。由此配置生成的 [SemanticsNode] 将充当边界。

所属 [RenderObject] 的后代是否可以将其语义信息添加到由此配置引入的 [SemanticsNode] 中，由 [explicitChildNodes] 控制。

如果 [isMergingSemanticsOfDescendants] 也为 true，则此值必须为 true。

### isSlider

no setter
所属 [RenderObject] 是否为滑块（true 表示是，false 表示否）。

### isTextField

no setter
所属 [RenderObject] 是否为文本字段。

### isToggled

no setter
如果此节点具有用户可控制的布尔状态，表示该状态是开启还是关闭，分别对应 true 和 false。

如果所属 [RenderObject] 不具有用户可控制的开启/关闭状态，请勿调用此字段的 setter。

如果所属 [RenderObject] 不具有开启/关闭状态，则 getter 返回 null。

### label

no setter
所属 [RenderObject] 的文本描述。

设置此属性会覆盖 [attributedLabel]。

朗读方向由 [textDirection] 指定。

另请参阅：

- [attributedLabel]，此属性的 [AttributedString] 版本。

### linkUrl

no setter
所属 [RenderObject] 所链接到的 URL。

### liveRegion

no setter
该语义节点是否为实时区域。

实时区域表示对该语义节点的更新很重要。平台可能会利用此信息，以温和的方式向用户播报该节点的更新。

[SnackBar] 组件就是实时区域的一个例子。在 Android 和 iOS 上，即使该组件没有无障碍焦点，实时区域也会自动生成一次温和的播报。如果操作系统的无障碍服务正在播报其他内容——例如朗读某个已获焦点组件的标签，或提供系统播报——则此播报可能不会被朗读出来。

另请参阅：

- [SemanticsFlag.isLiveRegion]，此设置所控制的语义标志。

### locale

如果此配置形成了一个语义节点，则为该节点的语言区域。

此属性在内部用于追踪从父渲染对象继承的语言区域，不应直接使用。

如需为渲染对象设置语言区域，请改用 [localeForSubtree]。

### localeForSubtree

no setter
子树中组件的语言区域。

### maxValue

no setter
{@macro flutter.semantics.SemanticsProperties.maxValue}

### maxValueLength

no setter
可以输入到可编辑文本字段中的最大字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在 [isTextField] 为 true 时设置此项。默认为 null，表示不对该文本字段施加限制。

### minValue

no setter
{@macro flutter.semantics.SemanticsProperties.minValue}

### namesRoute

no setter
该语义节点是否包含某个路由的标签。

另请参阅：

- [SemanticsFlag.namesRoute]，其中有关于路由命名的完整描述。

### onCollapse

no setter
[SemanticsAction.collapse] 的处理器。

这是一个折叠当前获得焦点节点的请求。

### onCopy

no setter
[SemanticsAction.copy] 的处理器。

这是一个将当前选区复制到剪贴板的请求。

例如，Android 上的 TalkBack 用户可以从文本字段的本地上下文菜单中触发此操作。

### onCut

no setter
[SemanticsAction.cut] 的处理器。

这是一个剪切当前选区并将其放入剪贴板的请求。

例如，Android 上的 TalkBack 用户可以从文本字段的本地上下文菜单中触发此操作。

### onDecrease

no setter
[SemanticsAction.decrease] 的处理器。

这是一个降低该组件所表示值的请求。例如，滑块控件可能会识别此操作。

如果设置了 [value]，则也必须提供 [decreasedValue]，并且 [onDecrease] 必须确保 [value] 会被设为 [decreasedValue]。

iOS 上的 VoiceOver 用户可以通过单指下滑来触发此操作；Android 上的 TalkBack 用户可以通过按下音量减小键来触发此操作。

### onDidGainAccessibilityFocus

no setter
[SemanticsAction.didGainAccessibilityFocus] 的处理器。

当标注了此处理器的节点获得无障碍焦点时，会调用此处理器。无障碍焦点是屏幕上显示的绿色（在 Android 上使用 TalkBack 时）或黑色（在 iOS 上使用 VoiceOver 时）矩形，用于指示无障碍用户当前正在与哪个元素交互。

无障碍焦点与输入焦点不同。输入焦点通常由当前响应键盘输入的元素持有。无障碍焦点和输入焦点可以由两个不同的节点持有！

另请参阅：

- [onDidLoseAccessibilityFocus]，在节点失去无障碍焦点时调用。
- [FocusNode]、[FocusScope]、[FocusManager]，用于管理输入焦点。

### onDidLoseAccessibilityFocus

no setter
[SemanticsAction.didLoseAccessibilityFocus] 的处理器。

当标注了此处理器的节点失去无障碍焦点时，会调用此处理器。无障碍焦点是屏幕上显示的绿色（在 Android 上使用 TalkBack 时）或黑色（在 iOS 上使用 VoiceOver 时）矩形，用于指示无障碍用户当前正在与哪个元素交互。

无障碍焦点与输入焦点不同。输入焦点通常由当前响应键盘输入的元素持有。无障碍焦点和输入焦点可以由两个不同的节点持有！

另请参阅：

- [onDidGainAccessibilityFocus]，在节点获得无障碍焦点时调用。
- [FocusNode]、[FocusScope]、[FocusManager]，用于管理输入焦点。

### onDismiss

no setter
[SemanticsAction.dismiss] 的处理器。

这是一个关闭当前获得焦点节点的请求。

Android 上的 TalkBack 用户可以在本地上下文菜单中触发此操作，iOS 上的 VoiceOver 用户可以通过标准手势或菜单选项触发此操作。

### onExpand

no setter
[SemanticsAction.expand] 的处理器。

这是一个展开当前获得焦点节点的请求。

### onFocus

no setter
{@macro flutter.semantics.SemanticsProperties.onFocus}

### onIncrease

no setter
[SemanticsAction.increase] 的处理器。

这是一个提高该组件所表示值的请求。例如，滑块控件可能会识别此操作。

如果设置了 [value]，则也必须提供 [increasedValue]，并且 [onIncrease] 必须确保 [value] 会被设为 [increasedValue]。

iOS 上的 VoiceOver 用户可以通过单指上滑来触发此操作；Android 上的 TalkBack 用户可以通过按下音量增大键来触发此操作。

### onLongPress

no setter
[SemanticsAction.longPress] 的处理器。

这在语义上等同于用户用手指按住屏幕几秒钟而不移动。

iOS 上的 VoiceOver 用户和 Android 上的 TalkBack 用户可以通过双击屏幕、并在第二次点击后不抬起手指来触发此操作。

### onMoveCursorBackwardByCharacter

no setter
[SemanticsAction.moveCursorBackwardByCharacter] 的处理器。

当用户想要将文本字段中的光标向后移动一个字符时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量减小键来触发此操作。

### onMoveCursorBackwardByWord

no setter
[SemanticsAction.moveCursorBackwardByWord] 的处理器。

当用户想要将文本字段中的光标向后移动一个单词时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量减小键来触发此操作。

### onMoveCursorForwardByCharacter

no setter
[SemanticsAction.moveCursorForwardByCharacter] 的处理器。

当用户想要将文本字段中的光标向前移动一个字符时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量增大键来触发此操作。

### onMoveCursorForwardByWord

no setter
[SemanticsAction.moveCursorForwardByWord] 的处理器。

当用户想要将文本字段中的光标向后移动一个单词时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量减小键来触发此操作。

### onPaste

no setter
[SemanticsAction.paste] 的处理器。

这是一个粘贴剪贴板当前内容的请求。

例如，Android 上的 TalkBack 用户可以从文本字段的本地上下文菜单中触发此操作。

### onScrollDown

no setter
[SemanticsAction.scrollDown] 的处理器。

这在语义上等同于用户将手指从屏幕顶部滑动到底部。可垂直滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指下滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向左滑再向右滑来触发此操作。在 Android 上，[onScrollDown] 和 [onScrollRight] 共用同一手势，因此只应提供其中之一。

### onScrollLeft

no setter
[SemanticsAction.scrollLeft] 的处理器。

这在语义上等同于用户将手指从屏幕右侧滑动到左侧。可水平滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指左滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向右滑再向左滑来触发此操作。在 Android 上，[onScrollUp] 和 [onScrollLeft] 共用同一手势，因此只应提供其中之一。

### onScrollRight

no setter
[SemanticsAction.scrollRight] 的处理器。

这在语义上等同于用户将手指从屏幕左侧滑动到右侧。可水平滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指右滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向左滑再向右滑来触发此操作。在 Android 上，[onScrollDown] 和 [onScrollRight] 共用同一手势，因此只应提供其中之一。

### onScrollToOffset

no setter
[SemanticsAction.scrollToOffset] 的处理器。

此处理器仅在 iOS 上由 UIKit 调用：当 iOS 焦点引擎将焦点切换到某个过于靠近可滚动容器边缘的项目时，为确保该获焦项目始终完全可见而调用。

如果该回调不为 `null`，通常应将相关可滚动容器的滚动偏移量设置为给定的 `targetOffset`，且不带动画，因为调用方已经在处理动画：iOS 焦点引擎会在滚动动画期间的每一帧都以带动画效果的滚动偏移值调用 [onScrollToOffset]。

### onScrollUp

no setter
[SemanticsAction.scrollUp] 的处理器。

这在语义上等同于用户将手指从屏幕底部滑动到顶部。可垂直滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指上滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向右滑再向左滑来触发此操作。在 Android 上，[onScrollUp] 和 [onScrollLeft] 共用同一手势，因此只应提供其中之一。

### onSetSelection

no setter
[SemanticsAction.setSelection] 的处理器。

当用户想要更改文本字段中当前选中的文本，或想要更改光标位置时，会调用此处理器。

TalkBack 用户可以通过从本地上下文菜单中选择"移动光标到开头/结尾"或"全选"来触发此处理器。

### onSetText

no setter
[SemanticsAction.setText] 的处理器。

当用户想要用新文本替换文本字段中的当前文本时，会调用此处理器。

语音访问（Voice Access）用户可以通过向其 Android 设备说出 `type <text>` 来触发此处理器。

### onShowOnScreen

no setter
[SemanticsAction.showOnScreen] 的处理器。

一个在屏幕上完整显示该语义节点的请求。例如，此操作可能会被发送到可滚动列表中部分位于屏幕外的节点，以将其带入屏幕内。

对于可滚动列表中的元素，框架为此操作提供了默认实现，不建议通过此 setter 提供自定义实现。

### onTap

no setter
[SemanticsAction.tap] 的处理器。

这在语义上等同于用户用手指短暂点击屏幕而不移动。例如，按钮应实现此操作。

iOS 上的 VoiceOver 用户和 Android 上的 TalkBack 用户可以在某个元素获得焦点时，通过双击屏幕来触发此操作。

在 Android Oreo 之前的版本上，当具有 [onTap] 处理器的元素获得焦点时双击屏幕，并不会调用已注册的处理器。相反，Android 会在获焦元素的中心位置模拟一次指针按下和抬起事件。这些指针事件的分发方式，与禁用 TalkBack 时的常规点击完全相同：事件会由监听获焦元素中心手势的任何 [GestureDetector] 处理。因此，为确保 [onTap] 处理器在 Oreo 之前的 Android 版本上正常工作，带有 onTap 处理器的 [GestureDetector] 应始终包裹定义了语义 [onTap] 处理器的元素。默认情况下，[GestureDetector] 会按照此原则注册自己的语义 [onTap] 处理器。

### platformViewId

no setter
该平台视图的 id，其语义节点将作为此节点的子节点被添加进来。

### role

no setter
{@macro flutter.semantics.SemanticsProperties.role}

### scopesRoute

no setter
该语义节点是否为应播报值的子树的根节点。

另请参阅：

- [SemanticsFlag.scopesRoute]，其中有关于路由作用域的完整描述。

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
第一个对语义有贡献的可见可滚动子项的索引。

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

此排序键是否会影响 [SemanticsNode] 的排序顺序，取决于此配置的使用方式。例如，[absorb] 方法在合并多个 [SemanticsConfiguration] 对象时，可能会决定不使用此键。

### tagsForChildren

no setter
此配置希望添加到所有子 [SemanticsNode] 的标签集合。

另请参阅：

- [addTagForChildren]，用于添加标签，并了解更多关于其用法的信息。

### textDirection

no setter
[label]、[value]、[hint]、[increasedValue] 和 [decreasedValue] 中文本的朗读方向。

### textSelection

no setter
如果此节点表示一个文本字段，则为 [value] 中当前选中的文本（或光标位置）。

### tooltip

no setter
该组件工具提示的文本描述。

朗读方向由 [textDirection] 指定。

### traversalChildIdentifier

no setter
{@macro flutter.semantics.SemanticsProperties.traversalChildIdentifier}

### traversalParentIdentifier

no setter
{@macro flutter.semantics.SemanticsProperties.traversalParentIdentifier}

### validationResult

no setter
{@macro flutter.semantics.SemanticsProperties.validationResult}

### value

no setter
所属 [RenderObject] 当前值的文本描述。

设置此属性会覆盖 [attributedValue]。

朗读方向由 [textDirection] 指定。

另请参阅：

- [attributedValue]，此属性的 [AttributedString] 版本。
- [increasedValue] 和 [attributedIncreasedValue]，描述执行 [SemanticsAction.increase] 后 [value] 将变成的值。
- [decreasedValue] 和 [attributedDecreasedValue]，描述执行 [SemanticsAction.decrease] 后 [value] 将变成的值。

## 实例方法

### absorb

```dart
void absorb(SemanticsConfiguration child)
```

将来自 `child` 的语义信息吸收到此配置中。

此操作会合并两个配置的语义信息，并将结果保存在此配置中。

拥有 `child` 配置的 [RenderObject] 必须是拥有此配置的 [RenderObject] 的后代。

只有将 [explicitChildNodes] 设为 false 的配置才能吸收其他配置，并且建议只吸收由 [isCompatibleWith] 判定为兼容的配置。

### addTagForChildren

```dart
void addTagForChildren(SemanticsTag tag)
```

指定此配置希望应用于所有子 [SemanticsNode] 的 [SemanticsTag]。

在寻找要附加的父 [SemanticsNode] 的过程中，凡经过拥有此配置的 [RenderObject] 的所有 [SemanticsNode]，都会被添加此标签。

标签用于向父 [SemanticsNode] 传达某个子 [SemanticsNode] 经过了特定 [RenderObject] 这一信息。父节点可以利用此信息来确定语义树的形状。

另请参阅：

- [RenderViewport.excludeFromScrolling]，其中有标签用法的示例。

### copy

```dart
SemanticsConfiguration copy()
```

返回此配置的精确副本。

### getActionHandler

```dart
SemanticsActionHandler? getActionHandler(SemanticsAction action)
```

返回为 [action] 注册的操作处理器；如果没有注册任何处理器，则返回 null。

### isCompatibleWith

```dart
bool isCompatibleWith(SemanticsConfiguration? other)
```

此配置是否与所提供的 `other` 配置兼容。

如果两个配置可以被添加到同一个 [SemanticsNode] 中而不丢失任何语义信息，则称它们是兼容的。

### tagsChildrenWith

```dart
bool tagsChildrenWith(SemanticsTag tag)
```

此配置是否会用给定的 [SemanticsTag] 标记子语义节点。
