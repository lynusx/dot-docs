---
title: SemanticsProperties
slug: SemanticsProperties-class
---

包含供辅助技术使用的属性，以使应用更易于无障碍访问。

此类的属性用于在语义树中生成 [SemanticsNode]。

## 构造函数

### new

```dart
const SemanticsProperties({
  bool? enabled,
  bool? checked,
  bool? mixed,
  bool? expanded,
  bool? selected,
  bool? toggled,
  bool? button,
  bool? link,
  Uri? linkUrl,
  bool? header,
  int? headingLevel,
  bool? textField,
  bool? slider,
  bool? keyboardKey,
  bool? readOnly,
  bool? focusable,
  bool? focused,
  AccessibilityFocusBlockType? accessibilityFocusBlockType,
  bool? inMutuallyExclusiveGroup,
  bool? hidden,
  bool? obscured,
  bool? multiline,
  bool? scopesRoute,
  bool? namesRoute,
  bool? image,
  bool? liveRegion,
  bool? isRequired,
  int? maxValueLength,
  int? currentValueLength,
  String? identifier,
  Object? traversalParentIdentifier,
  Object? traversalChildIdentifier,
  String? label,
  AttributedString? attributedLabel,
  String? value,
  AttributedString? attributedValue,
  String? increasedValue,
  AttributedString? attributedIncreasedValue,
  String? decreasedValue,
  AttributedString? attributedDecreasedValue,
  String? hint,
  String? tooltip,
  AttributedString? attributedHint,
  SemanticsHintOverrides? hintOverrides,
  TextDirection? textDirection,
  SemanticsSortKey? sortKey,
  SemanticsTag? tagForChildren,
  SemanticsRole? role,
  Set<String>? controlsNodes,
  SemanticsInputType? inputType,
  SemanticsValidationResult validationResult = SemanticsValidationResult.none,
  ui.SemanticsHitTestBehavior? hitTestBehavior,
  VoidCallback? onTap,
  VoidCallback? onLongPress,
  VoidCallback? onScrollLeft,
  VoidCallback? onScrollRight,
  VoidCallback? onScrollUp,
  VoidCallback? onScrollDown,
  VoidCallback? onIncrease,
  VoidCallback? onDecrease,
  VoidCallback? onCopy,
  VoidCallback? onCut,
  VoidCallback? onPaste,
  MoveCursorHandler? onMoveCursorForwardByCharacter,
  MoveCursorHandler? onMoveCursorBackwardByCharacter,
  MoveCursorHandler? onMoveCursorForwardByWord,
  MoveCursorHandler? onMoveCursorBackwardByWord,
  SetSelectionHandler? onSetSelection,
  SetTextHandler? onSetText,
  VoidCallback? onDidGainAccessibilityFocus,
  VoidCallback? onDidLoseAccessibilityFocus,
  VoidCallback? onFocus,
  VoidCallback? onDismiss,
  VoidCallback? onExpand,
  VoidCallback? onCollapse,
  Map<CustomSemanticsAction, VoidCallback>? customSemanticsActions,
  String? minValue,
  String? maxValue,
})
```

创建一个语义标注。

## 实例属性

### accessibilityFocusBlockType

如果非 null，表示此子树或当前节点在无障碍焦点中是否被阻止。

这是针对无障碍焦点而言的，即 TalkBack 和 VoiceOver 等屏幕阅读器所使用的焦点。它与输入焦点不同，输入焦点通常由当前响应键盘输入的元素持有。

### attributedDecreasedValue

对此组件执行 [SemanticsAction.decrease] 操作后，[value] 或 [attributedValue] 将变成的 [AttributedString]。

如果提供了 [attributedDecreasedValue]，则也必须设置 [onDecrease]，并且必须存在环境 [Directionality]，或者必须提供显式的 [textDirection]。

调用方不得同时提供 [decreasedValue] 和 [attributedDecreasedValue]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.attributedDecreasedValue]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [decreasedValue]，此属性的纯字符串版本。

### attributedHint

提供该组件执行操作后所产生结果简要描述的 [AttributedString] 版本。

如果提供了 [attributedHint]，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

调用方不得同时提供 [hint] 和 [attributedHint]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.attributedHint]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [hint]，此属性的纯字符串版本。

### attributedIncreasedValue

对此组件执行 [SemanticsAction.increase] 操作后，[value] 或 [attributedValue] 将变成的 [AttributedString]。

如果提供了 [attributedIncreasedValue]，则也必须设置 [onIncrease]，并且必须存在环境 [Directionality]，或者必须提供显式的 [textDirection]。

调用方不得同时提供 [increasedValue] 和 [attributedIncreasedValue]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.attributedIncreasedValue]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [increasedValue]，此属性的纯字符串版本。

### attributedLabel

提供该组件文本描述的 [AttributedString] 版本。

如果提供了 [attributedLabel]，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

调用方不得同时提供 [label] 和 [attributedLabel]。两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.attributedLabel]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [label]，此属性的纯字符串版本。

### attributedValue

提供该组件值的文本描述的 [AttributedString] 版本。

如果提供了 [attributedValue]，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

调用方不得同时提供 [value] 和 [attributedValue]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.attributedValue]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [value]，此属性的纯字符串版本。

### button

如果非 null，表示此子树代表一个按钮。

当按钮获得焦点时，TalkBack/VoiceOver 会向用户提供"button"（按钮）提示。

### checked

如果非 null，表示此子树代表一个复选框或具有"checked"（选中）状态的类似组件，并表示其当前状态。

当三态复选框的 [Checkbox.value] 为 null（表示混合状态）时，此值应为 false，此时 [mixed] 将为 true。

此属性与 [toggled] 和 [mixed] 互斥。

### controlsNodes

此子树所控制组件的 [SemanticsNode.identifier]。

{@template flutter.semantics.SemanticsProperties.controlsNodes}
如果某个组件正在控制另一个组件的可见性或内容——例如，[Tab] 控制 [TabBarView] 中子项的可见性，或 [ExpansionTile] 控制其展开内容的可见性——则必须为该内容分配一个 [SemanticsNode.identifier]，并向此属性提供一组包含该内容标识符的标识符集合。
{@endtemplate}

### currentValueLength

当前已输入到可编辑文本字段中的字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在 [textField] 为 true 时设置此项。当设置了 [maxValueLength] 时，必须设置此项。

### customSemanticsActions

从每个支持的 [CustomSemanticsAction] 到所提供处理器的映射。

每当收到类型为 [SemanticsAction.customAction] 的语义操作时，都会调用与每个自定义操作关联的处理器。所提供的参数是一个标识符，用于获取自定义操作的实例，进而从此映射中检索正确的处理器。

另请参阅：

- [CustomSemanticsAction]，其中说明了自定义操作。

### decreasedValue

对此组件执行 [SemanticsAction.decrease] 操作后，[value] 或 [attributedValue] 将变成的值。

如果提供了值，则也必须设置 [onDecrease]，并且必须存在环境 [Directionality]，或者必须提供显式的 [textDirection]。

调用方不得同时提供 [decreasedValue] 和 [attributedDecreasedValue]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.decreasedValue]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [attributedDecreasedValue]，此属性的 [AttributedString] 版本。

### enabled

如果非 null，表示此子树代表某个可以处于启用或禁用状态的事物。

例如，用户当前可以与之交互的按钮会将此字段设为 true；当前不响应用户交互的按钮会将此字段设为 false。

### expanded

如果非 null，表示此子树代表某个可以处于"展开"或"折叠"状态的事物。

例如，如果 [SubmenuButton] 已打开，则此属性应设为 true；否则应设为 false。

### focusable

如果非 null，表示该节点是否能够持有输入焦点。

如果 [focusable] 设为 false，则 [focused] 不得为 true。

输入焦点表示该节点将接收键盘事件，不应与无障碍焦点混淆。无障碍焦点是 TalkBack/VoiceOver 在其正在朗读的元素周围绘制的绿色/黑色矩形高亮，与输入焦点是分开的。

### focused

如果非 null，表示该节点当前是否持有输入焦点。

如果为 null，则该节点不可聚焦。

在树中，任意时刻最多只应有一个节点持有输入焦点；如果 [focusable] 为 false，则不应将此值设为 true。

输入焦点表示该节点将接收键盘事件，不应与无障碍焦点混淆。无障碍焦点是 TalkBack/VoiceOver 在其正在朗读的元素周围绘制的绿色/黑色矩形高亮，与输入焦点是分开的。

### header

如果非 null，表示此子树代表一个页眉。

页眉通常是页面或区块的顶部元素，例如页面标题或应用栏标题。

### headingLevel

文档结构中的标题级别。

标题用于将内容划分为多个区块。例如，通讯录应用可能会定义 A、B、C 等标题，将按字母顺序排列的联系人列表划分为多个区块。

屏幕阅读器使用此值来确定该标题代表页面结构的哪一部分。1 级标题通常表示页面的主标题，2 级标题表示第一个子部分，3 级标题是其下的子部分，依此类推。

在 Web 上，此设置会设置 `aria-level` 属性（例如 `aria-level="1"`）；在 Android 上，此设置会设置无障碍相关的 `isHeading` 属性。

### hidden

如果非 null，表示该节点是否被视为隐藏。

隐藏元素当前在屏幕上不可见，它们可能被其他元素遮挡，也可能位于视口可见区域之外。

隐藏元素无法通过常规触摸获得无障碍焦点，唯一能使其获得焦点的方式是通过线性导航将焦点移动到它们上面。

平台可以自由选择完全忽略隐藏元素，并鼓励新平台这样做。

通常应将元素完全排除在语义树之外，而不是将其标记为隐藏。将隐藏元素包含在语义树中，仅仅是为了绕过平台限制，主要用于在 iOS 上实现无障碍滚动。

### hint

提供该组件执行操作后所产生结果的简要文本描述。

如果提供了 hint，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

调用方不得同时提供 [hint] 和 [attributedHint]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.hint]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [attributedHint]，此属性的 [AttributedString] 版本。

### hintOverrides

覆盖平台提供的默认无障碍提示。

此 [hintOverrides] 属性不会影响平台处理提示的方式，它只设置辅助技术将朗读的自定义文本。

在 Android 上，这些覆盖会替换带有点击或长按操作的语义节点的默认提示。例如，如果提供了 [SemanticsHintOverrides.onTapHint]，屏幕阅读器将不会说 `Double tap to activate`，而是说 `Double tap to <onTapHint>`。

在 iOS 上，此属性会被忽略，采用默认的平台行为。

用法示例：

```dart
const Semantics.fromProperties(
 properties: SemanticsProperties(
   hintOverrides: SemanticsHintOverrides(
     onTapHint: 'open settings',
   ),
 ),
 child: Text('button'),
)
```

### hitTestBehavior

{@template flutter.semantics.SemanticsProperties.hitTestBehavior}
描述该语义节点在命中测试期间应有的行为。

更多详情请参阅 [ui.SemanticsHitTestBehavior]。
{@endtemplate}

### identifier

{@template flutter.semantics.SemanticsProperties.identifier}
在原生无障碍层次结构中为该语义节点提供一个标识符。

此值不会暴露给应用的用户。

通常用于通过查询原生无障碍功能进行工作的 UI 测试工具，例如 UIAutomator、XCUITest 或 Appium。可以使用 [CommonFinders.bySemanticsIdentifier] 对其进行匹配。

设置此属性后，会隐式强制创建一个新的 [SemanticsNode]（等同于在 [Semantics] 中将 `container` 设为 true）。这确保了该标识符始终附加在自己的节点上，而不会被合并到祖先节点中。

在 Android 上，此属性用于 `AccessibilityNodeInfo.setViewIdResourceName`，会在无障碍层次结构中以 `resource-id` 的形式出现。

在 iOS 上，此属性会设置 `UIAccessibilityElement.accessibilityIdentifier`。

在 Web 上，此属性会在与该语义节点对应的 DOM 元素上设置 `flt-semantics-identifier` 属性。
{@endtemplate}

### image

如果非 null，表示该节点是否代表一张图片。

另请参阅：

- [SemanticsFlag.isImage]，此设置所控制的标志。

### inMutuallyExclusiveGroup

如果非 null，表示某个语义节点是否处于互斥分组中。

例如，单选按钮处于互斥分组中，因为该组中只能有一个单选按钮被标记为 [checked]。

### increasedValue

对此组件执行 [SemanticsAction.increase] 操作后，[value] 或 [attributedValue] 将变成的值。

如果提供了值，则也必须设置 [onIncrease]，并且必须存在环境 [Directionality]，或者必须提供显式的 [textDirection]。

调用方不得同时提供 [increasedValue] 和 [attributedIncreasedValue]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.increasedValue]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [attributedIncreasedValue]，此属性的 [AttributedString] 版本。

### inputType

{@template flutter.semantics.SemanticsProperties.inputType}
可编辑组件的输入类型。

此属性仅在该子树表示文本字段时使用。

辅助技术使用此属性向用户提供更好的信息。例如，屏幕阅读器在文本字段获得焦点时会朗读其输入类型。
{@endtemplate}

### isRequired

如果非 null，表示该节点是否应被视为必填项。

如果为 true，则在提交表单之前，用户必须对该语义节点进行输入；如果为 false，则该节点在提交表单之前是可选的；如果为 null，则该节点不具有"必填"这一语义。

例如，登录表单要求其电子邮件文本字段不能为空。

在 Web 上，此属性会在与该语义节点对应的 DOM 元素上设置 `aria-required` 属性。

另请参阅：

- [SemanticsFlag.isRequired]，此设置所控制的标志。

### keyboardKey

如果非 null，表示此子树代表一个键盘按键。

### label

提供该组件的文本描述。

如果提供了 label，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

调用方不得同时提供 [label] 和 [attributedLabel]。两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.label]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [attributedLabel]，此属性的 [AttributedString] 版本。

### link

如果非 null，表示此子树代表一个链接。

当链接获得焦点时，iOS 的 VoiceOver 会向用户提供独特的提示；Android 的 TalkBack 会以与按钮相同的方式播报链接提示。

### linkUrl

此节点所链接到的 URL。

在 Web 上，此属性用于设置 DOM 元素的 `href` 属性。

另请参阅：

- https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#href

### liveRegion

如果非 null，表示该节点是否应被视为一个实时区域（live region）。

实时区域表示对该语义节点的更新很重要。平台可能会利用此信息，以温和的方式向用户播报该节点的更新。

[SnackBar] 组件就是实时区域的一个例子。在 Android 和 iOS 上，即使该组件没有无障碍焦点，实时区域也会自动生成一次温和的播报。如果操作系统的无障碍服务正在播报其他内容——例如朗读某个已获焦点组件的标签，或提供系统播报——则此播报可能不会被朗读出来。

另请参阅：

- [SemanticsFlag.isLiveRegion]，此设置所控制的语义标志。
- [SemanticsConfiguration.liveRegion]，其中有关于实时区域的完整描述。

### maxValue

{@template flutter.semantics.SemanticsProperties.maxValue}
该节点的最大值。

与 [value] 配合使用，用于定义节点的当前值和取值范围。一个典型用法是进度指示器，其中 [value] 表示当前进度，[maxValue] 定义可能的最大值。

{@endtemplate}

### maxValueLength

可以输入到可编辑文本字段中的最大字符数。

就此函数而言，字符定义为一个 Unicode 标量值。

仅应在 [textField] 为 true 时设置此项。默认为 null，表示不对该文本字段施加限制。

### minValue

{@template flutter.semantics.SemanticsProperties.minValue}
该节点的最小值。

与 [value] 配合使用，用于定义节点的当前值和取值范围。一个典型用法是进度指示器，其中 [value] 表示当前进度，[minValue] 定义可能的最小值。

{@endtemplate}

### mixed

如果非 null，表示此子树代表一个复选框或具有类似"半选中"状态的类似组件，并表示其当前是否处于该半选中状态。

当 [Checkbox.tristate] 为 false，或该组件不是复选框时，此值必须为 null。当三态复选框完全未选中/选中时，此值应为 false。

此属性与 [checked] 和 [toggled] 互斥。

### multiline

[value] 是否来自支持多行文本编辑的字段。

此选项仅在 [textField] 为 true 时才有意义，用于表示这是单行还是多行文本字段。

当 [textField] 为 false 时，此选项为 null。

### namesRoute

如果非 null，表示该节点是否包含某个路由的语义标签。

另请参阅：

- [SemanticsFlag.namesRoute]，其中描述了该名称的使用方式。

### obscured

如果非 null，表示是否应遮蔽 [value]。

此选项通常与 [textField] 结合使用，用于表示该文本字段包含密码（或其他敏感信息）。这样做会指示屏幕阅读器不要朗读 [value]。

### onCollapse

[SemanticsAction.collapse] 的处理器。

这是一个折叠当前获得焦点节点的请求。例如，下拉菜单可能会识别此操作。

此处理器仅应在节点处于展开状态（即 [expanded] 为 true）时设置。

### onCopy

[SemanticsAction.copy] 的处理器。

这是一个将当前选区复制到剪贴板的请求。

例如，Android 上的 TalkBack 用户可以从文本字段的本地上下文菜单中触发此操作。

### onCut

[SemanticsAction.cut] 的处理器。

这是一个剪切当前选区并将其放入剪贴板的请求。

例如，Android 上的 TalkBack 用户可以从文本字段的本地上下文菜单中触发此操作。

### onDecrease

[SemanticsAction.decrease] 的处理器。

这是一个降低该组件所表示值的请求。例如，滑块控件可能会识别此操作。

如果设置了 [value]，则也必须提供 [decreasedValue]，并且 [onDecrease] 必须确保 [value] 会被设为 [decreasedValue]。

iOS 上的 VoiceOver 用户可以通过单指下滑来触发此操作；Android 上的 TalkBack 用户可以通过按下音量减小键来触发此操作。

### onDidGainAccessibilityFocus

[SemanticsAction.didGainAccessibilityFocus] 的处理器。

当标注了此处理器的节点获得无障碍焦点时，会调用此处理器。无障碍焦点是屏幕上显示的绿色（在 Android 上使用 TalkBack 时）或黑色（在 iOS 上使用 VoiceOver 时）矩形，用于指示无障碍用户当前正在与哪个元素交互。

无障碍焦点与输入焦点不同。输入焦点通常由当前响应键盘输入的元素持有。无障碍焦点和输入焦点可以由两个不同的节点持有！

另请参阅：

- [onDidLoseAccessibilityFocus]，在节点失去无障碍焦点时调用。
- [onFocus]，在辅助技术请求某个组件获得输入焦点时调用。
- [FocusNode]、[FocusScope]、[FocusManager]，用于管理输入焦点。

### onDidLoseAccessibilityFocus

[SemanticsAction.didLoseAccessibilityFocus] 的处理器。

当标注了此处理器的节点失去无障碍焦点时，会调用此处理器。无障碍焦点是屏幕上显示的绿色（在 Android 上使用 TalkBack 时）或黑色（在 iOS 上使用 VoiceOver 时）矩形，用于指示无障碍用户当前正在与哪个元素交互。

无障碍焦点与输入焦点不同。输入焦点通常由当前响应键盘输入的元素持有。无障碍焦点和输入焦点可以由两个不同的节点持有！

另请参阅：

- [onDidGainAccessibilityFocus]，在节点获得无障碍焦点时调用。
- [FocusNode]、[FocusScope]、[FocusManager]，用于管理输入焦点。

### onDismiss

[SemanticsAction.dismiss] 的处理器。

这是一个关闭当前获得焦点节点的请求。

Android 上的 TalkBack 用户可以在本地上下文菜单中触发此操作，iOS 上的 VoiceOver 用户可以通过标准手势或菜单选项触发此操作。

### onExpand

[SemanticsAction.expand] 的处理器。

这是一个展开当前获得焦点节点的请求。例如，下拉菜单可能会识别此操作。

此处理器仅应在节点处于折叠状态（即 [expanded] 为 false）时设置。

### onFocus

{@template flutter.semantics.SemanticsProperties.onFocus}
[SemanticsAction.focus] 的处理器。

当辅助技术请求与此语义节点对应的可聚焦组件获得输入焦点时，会调用此处理器。管理该组件焦点的 [FocusNode] 必须获得焦点，该组件必须开始响应相关的按键事件。例如：

- 按钮必须响应通过键盘快捷键产生的点按/点击事件。
- 文本字段必须变为已聚焦且可编辑状态，必要时显示屏幕键盘。
- 复选框、开关和单选按钮必须可以使用键盘快捷键切换。

焦点行为因平台和所使用的辅助技术而异。更多详情请参阅 [SemanticsAction.focus] 的文档。

另请参阅：

- [onDidGainAccessibilityFocus]，在节点获得无障碍焦点时调用。
  {@endtemplate}

### onIncrease

[SemanticsAction.increase] 的处理器。

这是一个提高该组件所表示值的请求。例如，滑块控件可能会识别此操作。

如果设置了 [value]，则也必须提供 [increasedValue]，并且 [onIncrease] 必须确保 [value] 会被设为 [increasedValue]。

iOS 上的 VoiceOver 用户可以通过单指上滑来触发此操作；Android 上的 TalkBack 用户可以通过按下音量增大键来触发此操作。

### onLongPress

[SemanticsAction.longPress] 的处理器。

这在语义上等同于用户用手指按住屏幕几秒钟而不移动。

iOS 上的 VoiceOver 用户和 Android 上的 TalkBack 用户*可能*会通过双击屏幕、并在第二次点击后不抬起手指来触发此操作。

注意：不同的操作系统或辅助技术可能会以不同方式解读用户输入。有些会模拟真实的长按，而有些会调用语义长按。正确处理长按的一种方式是，为手势长按和语义长按提供相同的处理器。

### onMoveCursorBackwardByCharacter

[SemanticsAction.moveCursorBackwardByCharacter] 的处理器。

当用户想要将文本字段中的光标向后移动一个字符时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量减小键来触发此操作。

### onMoveCursorBackwardByWord

[SemanticsAction.moveCursorBackwardByWord] 的处理器。

当用户想要将文本字段中的光标向后移动一个单词时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量减小键来触发此操作。

### onMoveCursorForwardByCharacter

[SemanticsAction.moveCursorForwardByCharacter] 的处理器。

当用户想要将文本字段中的光标向前移动一个字符时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量增大键来触发此操作。

### onMoveCursorForwardByWord

[SemanticsAction.moveCursorForwardByWord] 的处理器。

当用户想要将文本字段中的光标向后移动一个单词时，会调用此处理器。

TalkBack 用户可以在输入焦点位于文本字段中时，通过按下音量减小键来触发此操作。

### onPaste

[SemanticsAction.paste] 的处理器。

这是一个粘贴剪贴板当前内容的请求。

例如，Android 上的 TalkBack 用户可以从文本字段的本地上下文菜单中触发此操作。

### onScrollDown

[SemanticsAction.scrollDown] 的处理器。

这在语义上等同于用户将手指从屏幕顶部滑动到底部。可垂直滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指下滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向左滑再向右滑来触发此操作。在 Android 上，[onScrollDown] 和 [onScrollRight] 共用同一手势，因此只应提供其中之一。

### onScrollLeft

[SemanticsAction.scrollLeft] 的处理器。

这在语义上等同于用户将手指从屏幕右侧滑动到左侧。可水平滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指左滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向右滑再向左滑来触发此操作。在 Android 上，[onScrollUp] 和 [onScrollLeft] 共用同一手势，因此只应提供其中之一。

### onScrollRight

[SemanticsAction.scrollRight] 的处理器。

这在语义上等同于用户将手指从屏幕左侧滑动到右侧。可水平滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指右滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向左滑再向右滑来触发此操作。在 Android 上，[onScrollDown] 和 [onScrollRight] 共用同一手势，因此只应提供其中之一。

### onScrollUp

[SemanticsAction.scrollUp] 的处理器。

这在语义上等同于用户将手指从屏幕底部滑动到顶部。可垂直滚动的控件应识别此操作。

iOS 上的 VoiceOver 用户可以通过三指上滑来触发此操作；Android 上的 TalkBack 用户可以通过在一个连续动作中先向右滑再向左滑来触发此操作。在 Android 上，[onScrollUp] 和 [onScrollLeft] 共用同一手势，因此只应提供其中之一。

### onSetSelection

[SemanticsAction.setSelection] 的处理器。

当用户想要更改文本字段中当前选中的文本，或想要更改光标位置时，会调用此处理器。

TalkBack 用户可以通过从本地上下文菜单中选择"移动光标到开头/结尾"或"全选"来触发此处理器。

### onSetText

[SemanticsAction.setText] 的处理器。

当用户想要用新文本替换文本字段中的当前文本时，会调用此处理器。

语音访问（Voice Access）用户可以通过向其 Android 设备说出 `type <text>` 来触发此处理器。

### onTap

[SemanticsAction.tap] 的处理器。

这在语义上等同于用户用手指短暂点击屏幕而不移动。例如，按钮应实现此操作。

iOS 上的 VoiceOver 用户和 Android 上的 TalkBack 用户*可能*会在某个元素获得焦点时，通过双击屏幕来触发此操作。

注意：不同的操作系统或辅助技术可能会以不同方式解读用户输入。有些会模拟真实的屏幕点击，而有些会调用语义点击。正确处理点击的一种方式是，为手势点击和语义点击提供相同的处理器。

### readOnly

如果非 null，表示此子树是只读的。

仅在 [textField] 为 true 时适用。

TalkBack/VoiceOver 会将其视为不可编辑的文本字段。

### role

{@template flutter.semantics.SemanticsProperties.role}
用于描述该子树所代表角色的枚举。

为组件子树设置角色有助于屏幕阅读器等辅助技术正确理解 UI 并与之交互。

如果未设置，默认为 [SemanticsRole.none]，表示该子树不代表任何复杂的 UI 或控件。

有关可用角色的列表，请参阅 [SemanticsRole]。
{@endtemplate}

### scopesRoute

如果非 null，表示该节点是否对应于应播报路由名称的子树的根节点。

通常，此设置会与 [SemanticsConfiguration.explicitChildNodes] 结合使用，因为具有此标志的节点不会被 Android 或 iOS 视为可聚焦。

另请参阅：

- [SemanticsFlag.scopesRoute]，其中描述了播报值的选择方式。

### selected

如果非 null，表示此子树代表某个可以处于选中或未选中状态的事物，并表示其当前状态。

例如，标签栏中处于活动状态的标签被视为"已选中"，而所有其他标签则为未选中。

### slider

如果非 null，表示此子树代表一个滑块。

当滑块获得焦点时，TalkBack/VoiceOver 会向用户提供"slider"（滑块）提示。

### sortKey

决定此节点在遍历排序顺序中，相对于其兄弟节点的位置。

用于描述平台无障碍服务（例如 iOS 上的 VoiceOver 和 Android 上的 TalkBack）遍历该语义节点的顺序。

### tagForChildren

应用于此组件子 [SemanticsNode] 的标签。

在寻找要附加的父 SemanticsNode 的过程中，凡经过此组件对应 [RenderObject] 的所有子 [SemanticsNode]，都会被添加此标签。

标签用于向父 SemanticsNode 传达某个子 SemanticsNode 经过了特定 RenderObject 这一信息。父节点可以利用此信息来确定语义树的形状。

另请参阅：

- [SemanticsConfiguration.addTagForChildren]，此处提供的标签会被传递给它。

### textDirection

[label]、[value]、[increasedValue]、[decreasedValue] 和 [hint] 的朗读方向。

默认为环境 [Directionality]。

### textField

如果非 null，表示此子树代表一个文本字段。

TalkBack/VoiceOver 为向文本字段输入文本提供了特殊的辅助功能。

### toggled

如果非 null，表示此子树代表一个开关或具有"开启"状态的类似组件，并表示其当前状态。

此属性与 [checked] 和 [mixed] 互斥。

### tooltip

提供该组件工具提示的文本描述。

在 Android 上，此属性会设置 `AccessibilityNodeInfo.setTooltipText`；在 iOS 上，此属性会被追加到 `UIAccessibilityElement.accessibilityLabel` 的末尾。

如果提供了 [tooltip]，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

### traversalChildIdentifier

{@template flutter.semantics.SemanticsProperties.traversalChildIdentifier}
为在语义遍历树中建立父子关系提供一个标识符。

此属性用于在可能未在组件树中直接连接的语义节点之间创建逻辑父子关系，主要与 [OverlayPortal] 一起使用，以便在覆盖层内容需要在语义上与其父组件相连时，确保正确的无障碍遍历顺序。

当某个语义节点具有 [traversalChildIdentifier] 时，表示该节点应被视为另一个将此相同标识符作为其 [traversalParentIdentifier] 的节点的子节点。这使辅助技术能够按正确的逻辑顺序导航 UI。

`traversalChildIdentifier` 的值可以在多个语义节点之间重复。要将一个或多个节点确立为某个父节点的遍历子节点，请将此标识符赋值为与该父节点的 `traversalParentIdentifier` 相同的值。
{@endtemplate}

### traversalParentIdentifier

{@template flutter.semantics.SemanticsProperties.traversalParentIdentifier}
为在语义遍历树中建立父子关系提供一个标识符。

此属性用于在可能未在组件树中直接连接的语义节点之间创建逻辑父子关系，主要与 [OverlayPortal] 一起使用，以便在覆盖层内容需要在语义上与其父组件相连时，确保正确的无障碍遍历顺序。

当某个语义节点具有 [traversalParentIdentifier] 时，表示该节点可以作为父节点，供其他在其 [traversalChildIdentifier] 中引用此标识符的节点使用。这使辅助技术能够按正确的逻辑顺序导航 UI。

`traversalParentIdentifier` 在整个语义中必须是唯一的，不能有两个语义节点拥有相同的 `traversalParentIdentifier`。此唯一标识符是其遍历子节点的唯一引用依据。要将其他节点嫁接为此节点的遍历子节点，请将此相同的值赋给它们的 `traversalChildIdentifier`。
{@endtemplate}

### validationResult

{@template flutter.semantics.SemanticsProperties.validationResult}
描述此组件所代表表单字段的校验结果。

提供校验结果有助于屏幕阅读器等辅助技术向用户传达其在表单中提供的信息是否正确。

如果未设置，默认为 [SemanticsValidationResult.none]，表示对应的语义节点没有可用的校验信息。

有关可用校验结果的列表，请参阅 [SemanticsValidationResult]。
{@endtemplate}

### value

提供该组件值的文本描述。

如果提供了 value，则必须存在环境 [Directionality]，或者应提供显式的 [textDirection]。

调用方不得同时提供 [value] 和 [attributedValue]；两者中至少有一个必须为 null。

另请参阅：

- [SemanticsConfiguration.value]，其中描述了该属性在 TalkBack 和 VoiceOver 中的呈现方式。
- [attributedLabel]，此属性的 [AttributedString] 版本。
