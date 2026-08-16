---
title: EditableText
slug: EditableText-class
---

一个基本的文本输入字段。

该组件与 [TextInput] 服务交互，让用户能够编辑其包含的文本，同时也提供滚动、选择和光标移动功能。

[EditableText] 组件是一个底层组件，旨在作为自定义组件集合的构建基石。若要获得完整的用户体验，建议使用 [TextField] 或 [CupertinoTextField]。

## 处理用户输入

目前用户可以通过键盘或文本选择菜单更改该组件所包含的文本。当用户插入或删除文本时，你会收到变更通知，并有机会修改新的文本值：

- [inputFormatters] 会首先应用于用户输入。

- [controller] 的 [TextEditingController.value] 会更新为格式化后的结果，并通知 [controller] 的监听器。

- 最后才会调用 [onChanged] 回调（如果指定了的话）。

## 输入操作

可以提供 [TextInputAction] 来自定义 Android 和 iOS 软键盘上操作按钮的外观。默认操作是 [TextInputAction.done]。

许多 [TextInputAction] 在 Android 和 iOS 上是通用的。但是，如果在调试模式下提供的 [textInputAction] 不受当前平台支持，相应的 EditableText 获得焦点时将抛出错误。例如，在 Android 设备上运行时提供 iOS 的 "emergencyCall" 操作会在调试模式下导致错误。在发布模式下，不兼容的 [TextInputAction] 会被替换为 Android 上的 "unspecified" 或 iOS 上的 "default"。可以通过检测当前平台再选择合适的操作，来选出适当的 [textInputAction]。

{@template flutter.widgets.EditableText.lifeCycle}

## 生命周期

编辑完成时（例如按下键盘上的 "done" 按钮），会发生两个动作：

第一步：编辑操作被最终确定。此步骤的默认行为包括调用一次 [onChanged]，该默认行为可以被重写。详情参见 [onEditingComplete]。

第二步：以用户的输入值调用 [onSubmitted]。

当用户完成当前聚焦的输入组件的操作后，[onSubmitted] 可用于手动将焦点移动到另一个输入组件。

当该组件拥有焦点时，它会通过 [AutomaticKeepAliveClientMixin.wantKeepAlive] 阻止自身被销毁，以避免丢失选区。移除焦点后，才允许它被销毁。
{@endtemplate}

建议使用 [TextField] 而非直接使用该组件，[TextField] 是一个功能完备、遵循 Material Design 风格的文本输入字段，带有占位文本、标签，并与 [Form] 集成。

## 文本编辑 [Intent] 及其默认 [Action]

该组件为处理文本字段中常见的文本编辑 [Intent]（如删除、复制和粘贴）提供了默认的 [Action]。这些 [Action] 可以直接通过 [Actions.invoke] 或 [Actions.maybeInvoke] 方法调用。默认的文本编辑键盘 [Shortcuts]（通常在 [DefaultTextEditingShortcuts] 中声明）也使用这些 [Intent] 和 [Action] 来执行它们所绑定的文本编辑操作。

可以通过在该组件之上放置一个 [Actions] 组件来重写特定 [Intent] 的默认处理方式。有关如何重写预定义的可重写 [Action]，请参阅 [Action] 类和 [Action.overridable] 构造函数。

### 删除文本的 Intent 及其默认行为

| **Intent 类** | **存在选中文本时的默认行为** | **存在插入符（[caret](https://en.wikipedia.org/wiki/Caret_navigation)）时的默认行为（选区为 [TextSelection.collapsed]）** | | :------------------------------- | :--------------------------------------------------- | :----------------------------------------------------------------------- | | [DeleteCharacterIntent] | 删除选中的文本 | 删除插入符前面或后面用户视角下的一个字符。 | | [DeleteToNextWordBoundaryIntent] | 删除选中的文本，以及选区 [TextSelection.extent] 位置前面或后面的单词 | 从插入符位置删除到前一个或下一个单词边界 | | [DeleteToLineBreakIntent] | 删除选中的文本，并从选区 [TextSelection.extent] 位置删除到该行的起始/末尾 | 从插入符位置删除到当前行的逻辑起始或末尾 |

### 移动[插入符](https://en.wikipedia.org/wiki/Caret_navigation)的 Intent

| **Intent 类** | **存在选中文本时的默认行为** | **存在插入符时的默认行为（[TextSelection.collapsed]）** | | :----------------------------------------------------------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------- | | [ExtendSelectionByCharacterIntent](`collapseSelection: true`) | 将选区收缩到选区逻辑上的起始/末尾位置 | 将插入符移动到当前插入符位置之前或之后用户视角下的一个字符处。 | | [ExtendSelectionToNextWordBoundaryIntent](`collapseSelection: true`) | 将选区收缩到选区 [TextSelection.extent] 位置前/后的单词边界处 | 将插入符移动到前一个/下一个单词边界处。 | | [ExtendSelectionToNextWordBoundaryOrCaretLocationIntent](`collapseSelection: true`) | 将选区收缩到选区 [TextSelection.extent] 位置前/后的单词边界处，或收缩到 [TextSelection.base]（取给定方向上距离更近的一个） | 将插入符移动到前一个/下一个单词边界处。 | | [ExtendSelectionToLineBreakIntent](`collapseSelection: true`) | 将选区收缩到选区 [TextSelection.extent] 位置所在行的起始/末尾 | 将插入符移动到当前行的起始/末尾。 | | [ExtendSelectionVerticallyToAdjacentLineIntent](`collapseSelection: true`) | 将选区收缩到前一行/下一行上与选区 [TextSelection.extent] 最接近的位置 | 将插入符移动到前一行/下一行上最接近的位置。 | | [ExtendSelectionVerticallyToAdjacentPageIntent](`collapseSelection: true`) | 将选区收缩到前一页/下一页上与选区 [TextSelection.extent] 最接近的位置 | 将插入符移动到前一页/下一页上最接近的位置。 | | [ExtendSelectionToDocumentBoundaryIntent](`collapseSelection: true`) | 将选区收缩到文档的起始/末尾 | 将插入符移动到文档的起始/末尾。 |

#### 扩展选区的 Intent

| **Intent 类** | **存在选中文本时的默认行为** | **存在插入符时的默认行为（[TextSelection.collapsed]）** | | :----------------------------------------------------------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------- | | [ExtendSelectionByCharacterIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到它前面/后面用户视角下的一个字符处 | | [ExtendSelectionToNextWordBoundaryIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到前一个/下一个单词边界处 | | [ExtendSelectionToNextWordBoundaryOrCaretLocationIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到前一个/下一个单词边界处，或移动到 [TextSelection.base]（取给定方向上距离更近的一个） | 将选区的 [TextSelection.extent] 移动到前一个/下一个单词边界处。 | | [ExtendSelectionToLineBreakIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到该行的起始/末尾 | | [ExtendSelectionVerticallyToAdjacentLineIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到前一行/下一行上最接近的位置 | | [ExtendSelectionVerticallyToAdjacentPageIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到前一页/下一页上最接近的位置 | | [ExtendSelectionToDocumentBoundaryIntent](`collapseSelection: false`) | 将选区的 [TextSelection.extent] 移动到文档的起始/末尾 | | [SelectAllTextIntent] | 选中整个文档 |

### 其他 Intent

| **Intent 类** | **默认行为** | | :-------------------------------------- | :--------------------------------------------------- | | [DoNothingAndStopPropagationTextIntent] | 在输入字段中不执行任何操作，并阻止按键事件在组件树中进一步传播。 | | [ReplaceTextIntent] | 替换输入字段的 [TextEditingController] 中当前的 [TextEditingValue]，并触发所有相关的用户回调和 [TextInputFormatter]。 | | [UpdateSelectionIntent] | 更新输入字段的 [TextEditingController] 中的当前选区，并触发 [onSelectionChanged] 回调。 | | [CopySelectionTextIntent] | 将选中的文本复制或剪切到剪贴板 | | [PasteTextIntent] | 将剪贴板中的当前文本插入到插入符位置之后；若选区未收缩，则替换选中的文本。 |

## 文本编辑 [Shortcuts]

也可以通过在组件树中该组件之上插入一个 [Shortcuts] 组件，直接将键盘快捷键重新映射到新的 [Intent]。使用 [WidgetsApp] 时，大量默认的文本编辑键盘快捷键在组件树靠近顶部的位置由 [DefaultTextEditingShortcuts] 声明，介于它和这个 [EditableText] 之间的任何 [Shortcuts] 组件都会覆盖这些默认设置。

{@template flutter.widgets.editableText.shortcutsAndTextInput}

### [Shortcuts] 与文本输入之间的交互

快捷键会阻止文本输入字段将按键当作文本输入接收。例如，在文本输入字段之上的组件树中放置一个 [Shortcuts] 组件，并为 [LogicalKeyboardKey.keyA] 创建一个快捷键，会阻止该字段将该按键当作文本输入接收。换句话说，在字段中输入字符 "A" 会触发该快捷键，而不会向字段中插入字母 "a"。

之所以会发生这种情况，是因为 Flutter 处理按键的方式。当 Flutter 引擎收到一次按键时，它首先让框架有机会通过 [SystemChannels.keyEvent] 将其作为原始按键事件处理，[Shortcuts] 正是通过其 [FocusNode] 间接监听这个通道的。如果该事件未被处理，接下来会尝试通过 [SystemChannels.textInput] 将其作为文本输入处理，[EditableTextState] 正是通过 [TextInputClient] 监听这个通道的。

这种"快捷键阻止文本输入某个字段"的行为，可以通过在组件树更靠下的位置使用另一个 [Shortcuts] 组件，并将所需的按键映射到 [DoNothingAndStopPropagationIntent] 来重写。这样该按键事件会被框架报告为未处理，随后会照常作为文本输入发送。
{@endtemplate}

## 手势事件处理

当 [rendererIgnoresPointer] 为 false（默认值）时，该组件会为点击、长按和滚动等用户操作提供基本的、与平台无关的手势处理。

若要提供更完整的手势处理，包括双击选中单词、拖动选择，以及针对长按等手势的平台特定处理，建议将 [rendererIgnoresPointer] 设为 true，并使用 [TextSelectionGestureDetectorBuilder]。

{@template flutter.widgets.editableText.showCaretOnScreen}

## 聚焦时保持插入符可见

聚焦时，该组件会在以下情况下尝试保持文本区域及其插入符（即使 [showCursor] 为 `false`）可见：

- 当用户聚焦该文本字段且它不是 [readOnly] 时。
- 当用户更改文本字段的选区，或在文本字段不是 [readOnly] 时更改文本时。
- 当虚拟键盘弹出时。
  {@endtemplate}

## 滚动方面的考虑

如果该 [EditableText] 不是 [Scaffold] 的后代，而是在 [Scrollable] 或嵌套的 [Scrollable] 中使用，建议在包含该 [EditableText] 的根 [Scrollable] 之上放置一个 [ScrollNotificationObserver]，以确保 [EditableText] 及其 [TextSelectionOverlay] 等组件之间正确的滚动协调。

{@template flutter.widgets.editableText.accessibility}

## 排查常见的无障碍问题

### 自定义用户输入无障碍播报内容

要自定义文本更改所触发的用户输入无障碍播报内容，可使用 [SemanticsService.sendAnnouncement] 发出所需的无障碍播报。

在 iOS 上，当 [TextInputFormatter] 为货币值文本字段插入千位分隔符时，屏幕键盘可能会错误地播报最近一次输入。以下示例演示了如何通过始终将文本字段的内容播报为美元货币值来抑制默认的无障碍播报（`\$` 会插入美元符号，`$newText` 会插值 `newText` 变量）：

```dart
onChanged: (String newText) {
  if (newText.isNotEmpty) {
    SemanticsService.sendAnnouncement(
      View.of(context),
      '\$$newText',
       Directionality.of(context),
    );
  }
}
```

{@endtemplate}

另请参阅：

- [TextField]，一个功能完备、遵循 Material Design 风格的文本输入字段，带有占位文本、标签，并与 [Form] 集成。

## 构造函数

### new

```dart
EditableText({
  Key? key,
  required TextEditingController controller,
  required FocusNode focusNode,
  bool readOnly = false,
  String obscuringCharacter = '•',
  bool obscureText = false,
  bool? autocorrect,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
  bool enableSuggestions = true,
  required TextStyle style,
  StrutStyle? strutStyle,
  required Color cursorColor,
  required Color backgroundCursorColor,
  TextAlign textAlign = TextAlign.start,
  TextDirection? textDirection,
  Locale? locale,
  double? textScaleFactor,
  TextScaler? textScaler,
  int? maxLines = 1,
  int? minLines,
  bool expands = false,
  bool forceLine = true,
  TextHeightBehavior? textHeightBehavior,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  bool autofocus = false,
  bool? showCursor,
  bool showSelectionHandles = false,
  Color? selectionColor,
  TextSelectionControls? selectionControls,
  TextInputType? keyboardType,
  TextInputAction? textInputAction,
  TextCapitalization textCapitalization = TextCapitalization.none,
  ValueChanged<String>? onChanged,
  VoidCallback? onEditingComplete,
  ValueChanged<String>? onSubmitted,
  AppPrivateCommandCallback? onAppPrivateCommand,
  SelectionChangedCallback? onSelectionChanged,
  VoidCallback? onSelectionHandleTapped,
  Object groupId = EditableText,
  TapRegionCallback? onTapOutside,
  TapRegionUpCallback? onTapUpOutside,
  List<TextInputFormatter>? inputFormatters,
  MouseCursor? mouseCursor,
  bool rendererIgnoresPointer = false,
  double cursorWidth = 2.0,
  double? cursorHeight,
  Radius? cursorRadius,
  bool cursorOpacityAnimates = false,
  Offset? cursorOffset,
  bool paintCursorAboveText = false,
  ui.BoxHeightStyle? selectionHeightStyle,
  ui.BoxWidthStyle? selectionWidthStyle,
  EdgeInsets scrollPadding = const EdgeInsets.all(20.0),
  Brightness keyboardAppearance = Brightness.light,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool? enableInteractiveSelection,
  bool? selectAllOnFocus,
  ScrollController? scrollController,
  ScrollPhysics? scrollPhysics,
  Color? autocorrectionTextRectColor,
  @Deprecated(
    'Use `contextMenuBuilder` instead. '
    'This feature was deprecated after v3.3.0-0.5.pre.',
  )
  ToolbarOptions? toolbarOptions,
  Iterable<String>? autofillHints = const <String>[],
  AutofillClient? autofillClient,
  Clip clipBehavior = Clip.hardEdge,
  String? restorationId,
  ScrollBehavior? scrollBehavior,
  bool scribbleEnabled = true,
  bool stylusHandwritingEnabled = defaultStylusHandwritingEnabled,
  bool enableIMEPersonalizedLearning = true,
  ContentInsertionConfiguration? contentInsertionConfiguration,
  EditableTextContextMenuBuilder? contextMenuBuilder,
  SpellCheckConfiguration? spellCheckConfiguration,
  TextMagnifierConfiguration magnifierConfiguration =
      TextMagnifierConfiguration.disabled,
  UndoHistoryController? undoController,
  List<Locale>? hintLocales,
  bool? enableInlinePrediction,
})
```

创建一个基本的文本输入控件。

可以将 [maxLines] 属性设置为 null 来移除对行数的限制。默认情况下它为 1，表示这是一个单行文本字段。[maxLines] 必须为 null 或大于零。

如果 [keyboardType] 未设置或为 null，且 [autofillHints] 不为空，其值将从 [autofillHints] 推断得出。否则，当 [maxLines] 恰好为 1 时默认为 [TextInputType.text]，当 [maxLines] 为 null 或大于 1 时默认为 [TextInputType.multiline]。

当 [showCursor] 为 false，或 [showCursor] 为 null（默认值）且 [readOnly] 为 true 时，不会显示文本光标。

## 静态属性

### debugDeterministicCursor

将该属性设为 true 会使光标在获得焦点出现后停止闪烁或淡入淡出。此属性主要用于测试目的。

它不影响 EditableText 首先获得焦点才能显示光标这一必要条件。

默认为 false，此时呈现典型的闪烁光标。

### defaultSelectionHeightStyle

无 setter
[selectionHeightStyle] 的默认值。

在 web 平台上，默认为 [ui.BoxHeightStyle.max]。

在原生平台上，所有平台的默认值均为 [ui.BoxHeightStyle.includeLineSpacingMiddle]。

### defaultSelectionWidthStyle

无 setter
[selectionWidthStyle] 的默认值。

在 web 平台上，对于运行基于 Safari（webkit）浏览器的苹果平台，默认为 [ui.BoxWidthStyle.max]；对其他平台默认为 [ui.BoxWidthStyle.tight]。

在非 web 平台上，默认为 [ui.BoxWidthStyle.max]。

### defaultStylusHandwritingEnabled

[stylusHandwritingEnabled] 的默认值。

## 静态方法

### getEditableButtonItems

```dart
List<ContextMenuButtonItem> getEditableButtonItems({
  required ClipboardStatus? clipboardStatus,
  required VoidCallback? onCopy,
  required VoidCallback? onCut,
  required VoidCallback? onPaste,
  required VoidCallback? onSelectAll,
  required VoidCallback? onLookUp,
  required VoidCallback? onSearchWeb,
  required VoidCallback? onShare,
  required VoidCallback? onLiveTextInput,
})
```

返回一组 [ContextMenuButtonItem]，表示当前平台上可编辑字段默认选择菜单中的按钮。

例如，[EditableText] 使用它来生成上下文菜单的默认按钮。

另请参阅：

- [EditableTextState.contextMenuButtonItems]，可给出特定 EditableText 的 [ContextMenuButtonItem]。
- [SelectableRegion.getSelectableButtonItems]，为可选中但不可编辑的内容执行类似的角色。
- [AdaptiveTextSelectionToolbar]，用于构建工具栏本身，可通过 [AdaptiveTextSelectionToolbar.buttonItems] 传入 [ContextMenuButtonItem] 列表。
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons]，根据给定的 [ContextMenuButtonItem] 为当前平台构建按钮组件。

## 实例属性

### autocorrect

{@template flutter.widgets.editableText.autocorrect}
是否启用自动纠错。

在 iOS 上，如果 [autofillHints] 包含与密码相关的提示，则为 false，否则为 true。
{@endtemplate}

### autocorrectionTextRectColor

绘制自动纠错矩形框时使用的颜色。

对于 [CupertinoTextField]，该值设为环境 [CupertinoThemeData.primaryColor] 的 20% 不透明度。对于 [TextField]，在非 iOS 平台上该值为 null，在 iOS 上则使用与 [CupertinoTextField] 相同的颜色。

目前自动纠错矩形框仅在 iOS 上出现。

默认为 null，此时禁用自动纠错矩形框的绘制。

### autofillClient

控制该输入字段自动填充行为的 [AutofillClient]。

若为 null，该组件的 [EditableTextState] 会被用作 [AutofillClient]。此属性可能会覆盖 [autofillHints]。

### autofillHints

{@template flutter.widgets.editableText.autofillHints}
一组字符串列表，帮助自动填充服务识别该文本输入的类型。

若设为 null，该文本输入不会将其自动填充信息发送给平台，从而无法参与由不同 [AutofillClient] 触发的自动填充，即使它们处于同一 [AutofillScope] 中。此外，在 Android 和 web 上，将其设为 null 会禁用该文本字段的自动填充功能。

支持自动填充的最低平台 SDK 版本为：Android API level 26，iOS 10.0。

默认为空列表。

### 设置 iOS 自动填充：

为提供最佳用户体验并确保应用在 iOS 上完全支持密码自动填充，请遵循以下步骤：

- 设置 iOS 应用的[关联域名](https://developer.apple.com/documentation/safariservices/supporting_associated_domains_in_your_app)。
- 部分自动填充提示只能配合特定的 [keyboardType] 使用。例如，[AutofillHints.name] 需要 [TextInputType.name]，[AutofillHints.email] 仅能配合 [TextInputType.emailAddress] 使用。请确保输入字段具有兼容的 [keyboardType]。经验表明，[TextInputType.name] 能与许多 iOS 上预定义的自动填充提示良好配合。

### 排查自动填充问题

自动填充服务提供商严重依赖 [autofillHints]。请确保 [autofillHints] 中的条目受当前使用的自动填充服务支持（该服务的名称通常可以在移动设备的系统设置中找到）。

#### 点击文本字段时自动填充界面不出现

请检查设备的系统设置，确保自动填充功能已开启，并且自动填充服务中存有可用的凭据。

- iOS 密码自动填充：进入"设置" -> "密码"，开启"自动填充密码"，然后点击右上角的"+"按钮添加新密码用于测试。如果尚未为应用设置关联域名，可使用任意"网站"。只要存有至少一个密码，聚焦与密码相关的字段时，应该能在软键盘的快速输入栏中看到一个钥匙形图标。

- iOS 联系人信息自动填充：iOS 似乎会从设备当前关联的 Apple ID 中提取联系人信息。进入"设置" -> "Apple ID"（通常是第一项，若设备尚未设置则显示为"登录 iPhone"），并填写相关字段。如果想测试更多联系人信息类型，可尝试在"通讯录" -> "我的名片"中添加。

- Android 自动填充：进入"设置" -> "系统" -> "语言和输入法" -> "自动填充服务"。启用你所选择的自动填充服务，并确保存在与你的应用关联的可用凭据。

指定 [InputDecoration.hintText] 也可能有助于自动填充服务（如 Samsung Pass）判断输入字段所期望的内容类型，不过在存在 autofillHints 的情况下通常不是必需的。

#### 调用了 `TextInput.finishAutofillContext`，但没有出现自动填充保存

提示

- iOS：iOS 在保存用户密码时可能不会显示提示或任何其他视觉提示。进入"设置" -> "密码"，检查新密码是否已保存。如果应用未正确设置关联域名，无论是保存密码还是自动生成强密码都无法正常工作。要设置关联域名，请遵循 <https://developer.apple.com/documentation/safariservices/supporting_associated_domains_in_your_app> 中的说明。

{@endtemplate}
{@macro flutter.services.AutofillConfiguration.autofillHints}

### autofocus

{@template flutter.widgets.editableText.autofocus}
在没有其他组件已获得焦点时，该文本字段是否应自行获得焦点。

若为 true，该文本字段一旦获得焦点，键盘就会立即弹出。否则，只有在用户点击文本字段后才会显示键盘。

默认为 false。
{@endtemplate}

### backgroundCursorColor

在渲染浮动光标时，用于绘制与文本对齐的背景光标的颜色。

通常将其设为 [CupertinoColors.inactiveGray]。

另请参阅：

- [FloatingCursorDragState]，其中详细说明了浮动光标功能。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### contentInsertionConfiguration

{@template flutter.widgets.editableText.contentInsertionConfiguration}
通过系统输入法插入的媒体内容的处理程序配置。

默认为 null，此时禁用媒体内容插入功能，系统会显示一条消息，告知用户该文本字段不支持插入媒体内容。

设置 [ContentInsertionConfiguration.onContentInserted] 以提供处理程序。此外，可设置 [ContentInsertionConfiguration.allowedMimeTypes] 来限制所插入内容允许的 MIME 类型。

{@tool dartpad}

此示例展示了如何在 `TextField` 中访问插入内容的数据。

** See code in examples/api/lib/widgets/editable_text/editable_text.on_content_inserted.0.dart **
{@end-tool}

如果未提供 [contentInsertionConfiguration]，默认情况下会向 Flutter 引擎发送一个空的 MIME 类型列表。必须提供处理程序函数才能自定义所插入内容允许的 MIME 类型。

如果在没有处理程序的情况下插入了富内容，系统会显示一条消息，告知用户当前的文本输入不支持插入富内容。
{@endtemplate}

### contextMenuBuilder

{@template flutter.widgets.EditableText.contextMenuBuilder}
在用户请求时构建文本选择工具栏。

上下文菜单会在调用 [EditableTextState.showToolbar] 时构建，该调用通常来自 [TextSelectionGestureDetectorBuilder.buildGestureDetector] 所创建组件安装的回调之一。[contextMenuBuilder] 返回的组件会被传递给 [ContextMenuController]。

如果未提供回调，则不会显示上下文菜单。

[contextMenuBuilder] 回调所使用的 [EditableTextContextMenuBuilder] 签名有两个参数：[EditableText] 的 [BuildContext] 以及 [EditableText] 的 [EditableTextState]。

[EditableTextState] 有两个属性在构建上下文菜单组件时尤其有用：

- [EditableTextState.contextMenuAnchors] 指定了上下文菜单期望的锚点位置。

- [EditableTextState.contextMenuButtonItems] 表示通常应为该组件构建的按钮（例如剪切、复制、粘贴）。

[TextSelectionToolbarLayoutDelegate] 类在遵循首选锚点位置方面可能特别有用。

出于向后兼容的考虑，当 [EditableText.selectionControls] 被设置为一个未混入 [TextSelectionHandleControls] 的对象时，[contextMenuBuilder] 会被忽略，转而使用 [TextSelectionControls.buildToolbar] 方法。

{@tool dartpad}
此示例展示了如何自定义菜单，在此例中保留了该平台的默认按钮，但修改了它们的外观。

** See code in examples/api/lib/material/context_menu/editable_text_toolbar_builder.0.dart **
{@end-tool}

{@tool dartpad}
此示例展示了如何仅在当前选中电子邮件地址时显示一个自定义按钮。

** See code in examples/api/lib/material/context_menu/editable_text_toolbar_builder.1.dart **
{@end-tool}

另请参阅：

- [AdaptiveTextSelectionToolbar]，为当前平台构建默认的文本选择工具栏，但允许自定义按钮。
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons]，根据给定的 [ContextMenuButtonItem] 为当前平台构建按钮组件。
- [BrowserContextMenu]，允许在 web 上禁用浏览器的上下文菜单，转而显示 Flutter 渲染的上下文菜单。
  {@endtemplate}

### controller

控制正在编辑的文本。

### cursorColor

绘制光标时使用的颜色。

### cursorHeight

{@template flutter.widgets.editableText.cursorHeight}
光标的高度。

若此属性为 null，将使用 [RenderEditable.preferredLineHeight]。
{@endtemplate}

### cursorOffset

{@macro flutter.rendering.RenderEditable.cursorOffset}

### cursorOpacityAnimates

{@template flutter.widgets.editableText.cursorOpacityAnimates}
光标在每次闪烁时是否会从完全透明动画过渡到完全不透明。

默认情况下，光标不透明度动画在 iOS 平台上启用，在 Android 平台上不启用。
{@endtemplate}

### cursorRadius

{@template flutter.widgets.editableText.cursorRadius}
光标的圆角程度。

默认情况下，光标没有圆角。
{@endtemplate}

### cursorWidth

{@template flutter.widgets.editableText.cursorWidth}
光标的粗细。

默认为 2.0。

光标会在文本下方绘制。对于从左到右的文本，光标宽度会向字符边界右侧延伸；对于从右到左的文本，则向左侧延伸。这相当于相对于选中位置向下游延伸。可以使用负值来反转该行为。
{@endtemplate}

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### enableIMEPersonalizedLearning

{@macro flutter.services.TextInputConfiguration.enableIMEPersonalizedLearning}

### enableInlinePrediction

{@macro flutter.services.TextInputConfiguration.enableInlinePrediction}

### enableInteractiveSelection

{@template flutter.widgets.editableText.enableInteractiveSelection}
是否启用用于更改文本选区的用户界面功能。

例如，将其设为 true 会启用诸如长按 TextField 以选择文本并显示剪切/复制/粘贴菜单，以及点击移动文本插入符等功能。

当其为 false 时，用户无法调整文本选区，剪切/复制/粘贴菜单被隐藏，剪切/复制/粘贴文本的快捷键除了阻止按键事件向焦点链中其他按键事件处理程序传播外不会做任何事。

默认为 true。
{@endtemplate}

### enableSuggestions

{@macro flutter.services.TextInputConfiguration.enableSuggestions}

### expands

{@template flutter.widgets.editableText.expands}
该组件的高度是否会调整为填满其父组件。

若设为 true 并包裹在 [Expanded] 或 [SizedBox] 等父组件中，输入框会扩展以填满父组件。

设为 true 时，[maxLines] 和 [minLines] 都必须为 null，否则会抛出错误。

默认为 false。

有关 [maxLines]、[minLines] 和 [expands] 如何相互作用产生各种行为的完整说明，参见 [maxLines] 中的示例。

高度与父组件一致的输入框：

```dart
const Expanded(
  child: TextField(maxLines: null, expands: true),
)
```

{@endtemplate}

### focusNode

控制该组件是否拥有键盘焦点。

### forceLine

文本是否会占满整个宽度，而不论文本宽度如何。

设为 false 时，宽度将基于文本宽度，同时也会受 [textWidthBasis] 影响。

默认为 true。

另请参阅：

- [textWidthBasis]，控制文本宽度的计算方式。

### groupId

{@template flutter.widgets.editableText.groupId}
该文本字段所属 [TextFieldTapRegion] 的分组标识符。

具有相同分组标识符的文本字段共享同一个点击区域。默认为 [EditableText] 的类型。

另请参阅：

- [TextFieldTapRegion]，用于为一个应被纳入设置了 [groupId] 的 [EditableText] 点击区域的组件指定 [groupId]。
  {@endtemplate}

### hintLocales

{@macro flutter.services.TextInputConfiguration.hintLocales}

### inputFormatters

{@template flutter.widgets.editableText.inputFormatters}
可选的输入验证及格式化重写。

当用户更改该组件所包含的文本时，会按提供的顺序依次运行这些格式化器。当此参数发生变化时，新的格式化器要到用户下一次插入或删除文本时才会生效。与 [onChanged] 回调类似，通过 [controller] 以编程方式更改文本时，格式化器不会运行。

另请参阅：

- [TextEditingController]，实现了 [Listenable] 接口，会在 [TextEditingValue] 发生变化时通知其监听器。
  {@endtemplate}

### keyboardAppearance

键盘的外观。

此设置仅在 iOS 设备上生效。

默认为 [Brightness.light]。

### keyboardType

{@template flutter.widgets.editableText.keyboardType}
用于编辑文本的键盘类型。

当 [maxLines] 为 1 时默认为 [TextInputType.text]，否则默认为 [TextInputType.multiline]。
{@endtemplate}

### locale

当同一个 Unicode 字符可能因区域设置不同而呈现不同渲染效果时，用于选择字体。

很少需要设置此属性。默认情况下，它的值继承自 `Localizations.localeOf(context)` 所在的外层应用。

更多信息参见 [RenderEditable.locale]。

### magnifierConfiguration

用于该文本字段中选区的放大镜配置。

{@macro flutter.widgets.magnifier.intro}

### maxLines

{@template flutter.widgets.editableText.maxLines}
一次最多显示的行数，超出时会自动换行。

这会影响字段本身的高度，但不会限制可以输入到字段中的行数。

若为 1（默认值），文本不会换行，而是改为水平滚动。

若为 null，则行数没有限制，文本容器一开始会有足够容纳一行的垂直空间，并随着行的输入自动增长，直到达到约束的高度上限。

若不为 null，该值必须大于零，此时输入框将被锁定为给定的行数，并占用足以容纳该行数的水平空间。同时设置 [minLines] 可以让输入框在指定范围内增长和收缩。

[minLines] 和 [maxLines] 所能产生的全部行为如下。这些示例同样适用于 [TextField]、[TextFormField]、[CupertinoTextField] 和 [EditableText]。

占据单行并根据需要水平滚动的输入框。

```dart
const TextField()
```

高度从一行开始，随着输入文本所需增长到任意行数。如果父组件施加了高度限制，达到该限制后会垂直滚动。

```dart
const TextField(maxLines: null)
```

输入框的高度足以容纳给定的行数。如果输入了更多行，输入框会垂直滚动。

```dart
const TextField(maxLines: 2)
```

高度随内容在最小值和最大值之间增长的输入框。使用 `maxLines: null` 可实现无限的最大值。

```dart
const TextField(minLines: 2, maxLines: 4)
```

另请参阅：

- [minLines]，设置可见的最小行数。
  {@endtemplate}
- [expands]，决定该字段是否应填满其父组件的高度。

### minLines

{@template flutter.widgets.editableText.minLines}
当内容占据的行数少于此值时，该字段所占据的最小行数。

这会影响字段本身的高度，但不会限制可以输入到字段中的行数。

若为 null（默认值），文本容器一开始会有足够容纳一行的垂直空间，并随着行的输入而增长。

它可以与 [maxLines] 结合使用，以产生多种不同的行为。

如果设置了该值，必须大于零。如果该值大于 1，[maxLines] 也应设置为 null 或大于该值。

同时设置 [maxLines] 时，高度会在指定的行数范围内增长。当 [maxLines] 为 null 时，高度会从 [minLines] 开始，按需增长。

[minLines] 和 [maxLines] 所能产生的部分行为示例如下。这些同样适用于 [TextField]、[TextFormField]、[CupertinoTextField] 和 [EditableText]。

始终占据至少 2 行且最大值无限制的输入框，按需垂直扩展。

```dart
TextField(minLines: 2)
```

高度从 2 行开始，最多增长到 4 行，达到该高度上限。如果输入了更多行，会垂直滚动。

```dart
const TextField(minLines:2, maxLines: 4)
```

默认为 null。

另请参阅：

- [maxLines]，设置可见的最大行数，并提供了几个说明 minLines 与 maxLines 如何相互作用产生各种行为的示例。
  {@endtemplate}
- [expands]，决定该字段是否应填满其父组件的高度。

### mouseCursor

鼠标指针进入或悬停在该组件上时使用的光标样式。

若此属性为 null，将使用 [SystemMouseCursors.text]。

[mouseCursor] 是 [EditableText] 中唯一控制鼠标指针外观的属性。所有其他与"cursor"相关的属性指的都是文本光标，通常是编辑位置处的一条闪烁竖线。

### obscureText

{@template flutter.widgets.editableText.obscureText}
是否隐藏正在编辑的文本（例如用于密码）。

设为 true 时，文本字段中的所有字符都会被替换为 [obscuringCharacter]，且该字段中的文本无法通过复制或剪切来获取。如果 [readOnly] 同时为 true，那么该文本将无法被选中。

默认为 false。
{@endtemplate}

### obscuringCharacter

{@template flutter.widgets.editableText.obscuringCharacter}
当 [obscureText] 为 true 时用于遮蔽文本的字符。

必须仅为单个字符。

默认为字符 U+2022 BULLET（•）。
{@endtemplate}

### onAppPrivateCommand

{@template flutter.widgets.editableText.onAppPrivateCommand}
用于从输入法接收私有命令。

在收到 [TextInputClient.performPrivateCommand] 的结果时调用。

它可用于提供仅特定输入法与其客户端之间已知的、特定于领域的功能。

另请参阅：

- [performPrivateCommand](<https://developer.android.com/reference/android/view/inputmethod/InputConnection#performPrivateCommand(java.lang.String,%20android.os.Bundle)>)，performPrivateCommand 的 Android 文档，用于从输入法发送命令。
- [sendAppPrivateCommand](https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#sendAppPrivateCommand)，sendAppPrivateCommand 的 Android 文档，用于向输入法发送命令。
  {@endtemplate}

### onChanged

{@template flutter.widgets.editableText.onChanged}
当用户主动更改 TextField 的值时调用：即用户插入或删除了文本。

当 TextField 的文本是通过其 [controller] 以编程方式更改时，该回调不会运行。通常不需要针对这类更改收到通知，因为它们是由应用自身发起的。

如果要收到 TextField 文本、光标和选区所有变化的通知，可以通过 [TextEditingController.addListener] 给它的 [controller] 添加一个监听器。

当用户表明编辑已完成时（例如按下键盘上的"done"按钮），[onChanged] 会在 [onSubmitted] 之前被调用。该默认行为可以被重写，详情参见 [onEditingComplete]。

{@tool dartpad}
此示例展示了如何使用 onChanged 在用户每次插入或删除字符时检查 TextField 的当前值。

** See code in examples/api/lib/widgets/editable_text/editable_text.on_changed.0.dart **
{@end-tool}
{@endtemplate}

## 处理表情符号及其他复杂字符

{@template flutter.widgets.EditableText.onChanged}
在处理可能包含复杂字符的用户输入文本时，务必始终使用 [characters](https://pub.dev/packages/characters)。这能确保扩展字位簇（extended grapheme cluster）和代理对（surrogate pair）被当作用户所看到的单个字符处理。

例如，在计算某段用户输入的长度时，应使用 `string.characters.length`，不要使用 `string.length`，甚至不要使用 `string.runes.length`。对于复杂字符 "👨‍👩‍👦"，用户看来这是一个字符，`string.characters.length` 会直观地返回 1；而 `string.length` 会返回 8，`string.runes.length` 会返回 5！
{@endtemplate}

另请参阅：

- [inputFormatters]，在 [onChanged] 运行之前调用，可以校验并更改（"格式化"）输入值。
- [onEditingComplete]、[onSubmitted]、[onSelectionChanged]：更为专用的输入变化通知。
- [TextEditingController]，实现了 [Listenable] 接口，会在 [TextEditingValue] 发生变化时通知其监听器。

### onEditingComplete

{@template flutter.widgets.editableText.onEditingComplete}
当用户提交可编辑内容时调用（例如用户按下键盘上的"done"按钮）。

[onEditingComplete] 的默认实现会根据情况执行两种不同的行为：

- 当按下的是完成类操作，如"done"、"go"、"send" 或 "search" 时，用户的内容会提交给 [controller]，随后放弃焦点。

- 当按下的是非完成类操作，如"next" 或 "previous" 时，用户的内容会提交给 [controller]，但不会放弃焦点，因为开发者可能希望在 [onSubmitted] 中立即将焦点转移到另一个输入组件。

提供 [onEditingComplete] 会阻止上述默认行为。
{@endtemplate}

### onSelectionChanged

{@template flutter.widgets.editableText.onSelectionChanged}
当用户更改文本选区（包括光标位置）时调用。
{@endtemplate}

### onSelectionHandleTapped

{@macro flutter.widgets.SelectionOverlay.onSelectionHandleTapped}

### onSubmitted

{@template flutter.widgets.editableText.onSubmitted}
当用户表明已完成对该字段中文本的编辑时调用。

默认情况下，当用户完成编辑后，[onSubmitted] 会在 [onChanged] 之后被调用；如果默认行为已被重写，则在 [onEditingComplete] 之后调用。详情参见 [onEditingComplete]。

## 测试

以下是在测试中触发 [onSubmitted] 的推荐方式：

```dart
await tester.testTextInput.receiveAction(TextInputAction.done);
```

通过 `tester.sendKeyEvent` 发送 `LogicalKeyboardKey.enter` 不会触发 [onSubmitted]。这是因为在真实设备上，引擎会将回车键转换为完成操作，而 `tester.sendKeyEvent` 只会将按键发送给框架。
{@endtemplate}

### onTapOutside

{@template flutter.widgets.editableText.onTapOutside}
当文本字段拥有焦点时，每次在 [TextFieldTapRegion] 分组之外发生按下事件时调用。

若此值为 null，将调用 [EditableTextTapOutsideIntent]。在默认实现中，当在 UI 的其他部分收到 [PointerDownEvent] 时，会对该文本字段的 [focusNode] 调用 [FocusNode.unfocus]。但为了遵循平台惯例，移动应用的触摸事件（不包括鼠标点击）不会导致失焦。要更改此行为，可以在此处设置回调，或重写 [EditableTextTapOutsideIntent]。

在向文本字段添加额外控件时（例如一个数值步进器、一个复制所选文本的按钮，或修改格式的按钮），如果点击这些控件不会使文本字段失焦会很有帮助。为了让外部组件在判断是否点击到字段"外部"时被视为该字段的一部分，可将该控件包裹在 [TextFieldTapRegion] 中。

传递给该函数的 [PointerDownEvent] 是触发该通知的事件。该事件可能发生在文本字段直接定义的边界框之外，但仍会位于某个 [TextFieldTapRegion] 成员的边界框之内。
{@endtemplate}

{@tool dartpad}
此示例展示了如何使用 `TextFieldTapRegion` 包裹一组"步进器"按钮，用于在 [TextField] 中递增和递减一个值，同时不会导致文本字段失去键盘焦点。

此示例包含一个通用的 `SpinnerField<T>` 类，你可以将其复制到自己的项目中并进行自定义。

** See code in examples/api/lib/widgets/tap_region/text_field_tap_region.0.dart **
{@end-tool}

另请参阅：

- [TapRegion]，了解区域分组是如何确定的。
- [onTapUpOutside]，在每次抬起事件时调用。
- [EditableTextTapOutsideIntent]，此值为 null 时所调用的 intent。

### onTapUpOutside

{@template flutter.widgets.editableText.onTapUpOutside}
当文本字段拥有焦点时，每次在 [TextFieldTapRegion] 分组之外发生抬起事件时调用。

若此值为 null，将调用 [EditableTextTapUpOutsideIntent]。在默认实现中，这是一个空操作。要更改此行为，可以在此处设置回调，或重写 [EditableTextTapUpOutsideIntent]。

传递给该函数的 [PointerUpEvent] 是触发该通知的事件。该事件可能发生在文本字段直接定义的边界框之外，但仍会位于某个 [TextFieldTapRegion] 成员的边界框之内。
{@endtemplate}

另请参阅：

- [TapRegion]，了解区域分组是如何确定的。
- [onTapOutside]，在每次按下事件时调用。
- [EditableTextTapOutsideIntent]，此值为 null 时所调用的 intent。

### paintCursorAboveText

{@macro flutter.rendering.RenderEditable.paintCursorAboveText}

### readOnly

{@template flutter.widgets.editableText.readOnly}
文本是否可以被更改。

设为 true 时，任何快捷键或键盘操作都无法修改该文本。该文本仍然可以被选中。

默认为 false。
{@endtemplate}

### rendererIgnoresPointer

是调用方负责提供手势处理（true），还是期望由 [EditableText] 自己处理基本手势（false）。

当此值为 false 时，[EditableText]（更具体地说是 [RenderEditable]）会启用一些基本手势（点击定位光标、长按全选，以及一些滚动行为）。

这些行为在调试时已经足够，但对于面向用户的应用来说是不够的。要启用特定于平台的行为，可使用 [TextSelectionGestureDetectorBuilder] 包裹 [EditableText]，并将 [rendererIgnoresPointer] 设为 true。

当 [rendererIgnoresPointer] 为 true 时，该组件所创建的 [RenderEditable] 将不处理指针事件。

此属性默认为 false。

另请参阅：

- [RenderEditable.ignorePointer]，实现了此功能。
- [TextSelectionGestureDetectorBuilder]，实现了特定于平台的手势和行为。

### restorationId

用于保存和恢复 [EditableText] 滚动偏移量的 restoration ID。

如果提供了 restoration id，[EditableText] 会持久化其当前的滚动偏移量，并在状态恢复期间将其还原。

滚动偏移量保存在从周围 [RestorationScope] 中、使用给定 restoration ID 申领的 [RestorationBucket] 中。

持久化和恢复 [EditableText] 内容的责任在于 [controller] 的所有者，其可为此目的使用 [RestorableTextEditingController]。

另请参阅：

- [RestorationManager]，其中说明了 Flutter 中状态恢复的工作原理。

### scribbleEnabled

{@template flutter.widgets.editableText.scribbleEnabled}
是否为该组件启用 iOS 14 的涂鸦（Scribble）功能。

仅在 iPad 上可用。

默认为 true。
{@endtemplate}

### scrollBehavior

{@template flutter.widgets.editableText.scrollBehavior}
单独应用于该组件的 [ScrollBehavior]。

默认为 null，此时会复制并修改继承来的 [ScrollBehavior]，以改变视口装饰（如 [Scrollbar]）。

[ScrollBehavior] 同时也提供 [ScrollPhysics]。如果在 [scrollPhysics] 中显式提供了 [ScrollPhysics]，会优先于该值，其次是 [scrollBehavior]，再次是继承而来的祖先 [ScrollBehavior]。
{@endtemplate}

继承的 [ScrollConfiguration] 中的 [ScrollBehavior] 默认会被修改为仅在 [maxLines] 大于 1 时才应用 [Scrollbar]。

### scrollController

{@template flutter.widgets.editableText.scrollController}
垂直滚动输入框时使用的 [ScrollController]。

若为 null，将实例化一个新的 ScrollController。

参见 [Scrollable.controller]。
{@endtemplate}

### scrollPadding

{@template flutter.widgets.editableText.scrollPadding}
配置当文本字段滚动进入视野时，[Scrollable] 周围边缘的内边距。

当该组件获得焦点且未完全可见（例如部分滚动出屏幕，或被键盘遮挡）时，如果存在周围的 [Scrollable]，它会尝试通过滚动该 [Scrollable] 让自己变得可见。此值控制滚动后 TextField 距离 [Scrollable] 边缘有多远。

默认为 EdgeInsets.all(20.0)。
{@endtemplate}

### scrollPhysics

{@template flutter.widgets.editableText.scrollPhysics}
垂直滚动输入框时使用的 [ScrollPhysics]。

如果未指定，将按照当前平台的行为运作。

参见 [Scrollable.physics]。
{@endtemplate}

如果向 [scrollBehavior] 提供了显式的 [ScrollBehavior]，该行为提供的 [ScrollPhysics] 将优先于 [scrollPhysics]。

### selectAllOnFocus

{@template flutter.widgets.editableText.selectAllOnFocus}
该字段在获得焦点时是否应选中全部文本。

若为 false，聚焦该文本字段时其现有的文本选区不会改变。

在 web 和桌面平台上默认为 true，在移动平台上默认为 false。
{@endtemplate}

### selectionColor

绘制选区时使用的颜色。

如果此属性为 null，该组件会从 [DefaultSelectionStyle] 获取选区颜色。

对于 [CupertinoTextField]，该值设为环境 [CupertinoThemeData.primaryColor] 的 20% 不透明度。对于 [TextField]，该值设为环境 [TextSelectionThemeData.selectionColor]。

### selectionControls

{@template flutter.widgets.editableText.selectionControls}
用于构建文本选择手柄的可选委托。

历史上，该字段也控制工具栏，现在改由 [contextMenuBuilder] 处理。但出于向后兼容的考虑，当 [selectionControls] 被设置为一个未混入 [TextSelectionHandleControls] 的对象时，[contextMenuBuilder] 会被忽略，转而使用 [TextSelectionControls.buildToolbar] 方法。
{@endtemplate}

另请参阅：

- [CupertinoTextField]，包裹了一个 [EditableText]，并会在符合 iOS 平台习惯的用户事件发生时显示选择工具栏。
- [TextField]，一个采用 Material Design 风格的 [EditableText] 包装，会根据 [ThemeData.platform] 中设置的用户平台，在适当的用户事件发生时显示选择工具栏。

### selectionEnabled

无 setter
{@template flutter.widgets.editableText.selectionEnabled}
与 [enableInteractiveSelection] 相同。

该 getter 的存在主要是为了与 [RenderEditable.selectionEnabled] 保持一致。
{@endtemplate}

### selectionHeightStyle

控制选区高亮框的计算高度。

有关可用样式的详细信息，参见 [ui.BoxHeightStyle]。

### selectionWidthStyle

控制选区高亮框的计算宽度。

有关可用样式的详细信息，参见 [ui.BoxWidthStyle]。

### showCursor

{@template flutter.widgets.editableText.showCursor}
是否显示光标。

此处的光标指的是 [EditableText] 获得焦点时闪烁的插入符。
{@endtemplate}

另请参阅：

- [showSelectionHandles]，控制选择手柄的可见性。

### showSelectionHandles

是否显示选择手柄。

当存在活动选区时，边界两侧各有一个手柄；如果选区已收缩，则只有一个手柄。可以拖动这些手柄来调整选区。

另请参阅：

- [showCursor]，控制光标的可见性。

### smartDashesType

{@macro flutter.services.TextInputConfiguration.smartDashesType}

### smartQuotesType

{@macro flutter.services.TextInputConfiguration.smartQuotesType}

### spellCheckConfiguration

{@template flutter.widgets.EditableText.spellCheckConfiguration}
详细说明拼写检查应如何执行的配置。

指定用于对文本输入进行拼写检查的 [SpellCheckService]，以及用于为拼写错误的单词添加样式的 [TextStyle]。

对于密码输入，拼写检查会被禁用，包括 [obscureText] 为 true、[keyboardType] 为 [TextInputType.visiblePassword]，或 [autofillHints] 包含 [AutofillHints.password] 或 [AutofillHints.newPassword] 的情况。

若 [SpellCheckService] 保留为 null，默认情况下拼写检查会被禁用，除非支持 [DefaultSpellCheckService]，此时会使用该服务。目前仅在 Android 和 iOS 上受支持。

若该配置保留为 null，则拼写检查默认被禁用。
{@endtemplate}

### strutStyle

无 setter
{@template flutter.widgets.editableText.strutStyle}
用于垂直布局的支柱样式（strut style）。

[StrutStyle] 用于建立可预测的垂直布局。由于字体可能因用户输入和字体回退而有所不同，默认启用 [StrutStyle.forceStrutHeight]，将所有行锁定为由 [style] 提供的基础 [TextStyle] 的高度，以确保所输入的文本能够容纳在分配的空间内。

若为 null，所使用的支柱将继承 [style] 中的值，并将 [StrutStyle.forceStrutHeight] 设为 true。如果未传入 [style]，则会改用主题的 [TextStyle] 来生成 [strutStyle]。

要禁用基于支柱的垂直对齐，改为根据所输入的字形进行动态垂直布局，请使用 [StrutStyle.disabled]。

Flutter 的支柱基于[排版支柱](<https://en.wikipedia.org/wiki/Strut_(typesetting)>)概念以及 CSS 的 [line-height](https://www.w3.org/TR/CSS2/visudet.html#line-height)。
{@endtemplate}

在可编辑文本和文本字段内，[StrutStyle] 不会使用其独立的默认值，而是会从 [TextStyle] 中继承被省略/为 null 的属性。参见 [StrutStyle.inheritFromTextStyle]。

用户或平台可以通过 [MediaQuery] 祖先的 [MediaQueryData.lineHeightScaleFactorOverride] 覆盖该 [strutStyle] 的 [StrutStyle.height]。

### style

用于可编辑文本的文本样式。

无论其 [TextStyle.inherit] 值如何，用户或平台都可以通过 [MediaQuery] 祖先的 [MediaQueryData.boldText]、[MediaQueryData.lineHeightScaleFactorOverride]、[MediaQueryData.letterSpacingOverride] 和 [MediaQueryData.wordSpacingOverride] 覆盖该 [style] 的 [TextStyle.fontWeight]、[TextStyle.height]、[TextStyle.letterSpacing] 和 [TextStyle.wordSpacing]。

### stylusHandwritingEnabled

{@template flutter.widgets.editableText.stylusHandwritingEnabled}
该输入是否支持手写笔手写，即用户可以直接在字段上方书写。

目前仅支持以下设备：

- 使用 Apple Pencil、运行 iOS 14 及以上版本的 iPad。
- 使用主动式手写笔、运行 API 34 及以上版本的 Android 设备。
  {@endtemplate}

在 Android 上，Scribe 手势是在 [EditableText] 之外检测的，通常由 [TextSelectionGestureDetectorBuilder] 处理。在 [TextField] 中这是自动处理的。

另请参阅：

- [ScribbleClient]，可以混入任意组件以提供 iOS Scribble 功能。
- [Scribe]，可用于直接与 Android Scribe 交互。

### textAlign

{@template flutter.widgets.editableText.textAlign}
文本应如何水平对齐。

默认为 [TextAlign.start]。
{@endtemplate}

### textCapitalization

{@template flutter.widgets.editableText.textCapitalization}
配置平台键盘如何选择大写或小写键盘。

仅支持文本键盘，其他键盘类型会忽略此配置。大小写转换会感知区域设置。

默认为 [TextCapitalization.none]。

另请参阅：

- [TextCapitalization]，说明了每种大小写转换行为。

{@endtemplate}

### textDirection

{@template flutter.widgets.editableText.textDirection}
文本的方向性。

这决定了 [textAlign] 中诸如 [TextAlign.start] 和 [TextAlign.end] 之类的值该如何解读。

它同时也用于消除双向文本渲染方式的歧义。例如，如果文本是一段英文短语后跟一段希伯来语短语，在 [TextDirection.ltr] 环境下英文短语会在左边，希伯来语短语在其右边；而在 [TextDirection.rtl] 环境下，英文短语会在右边，希伯来语短语在其左边。

默认为环境中的 [Directionality]（如果存在）。
{@endtemplate}

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}

### textInputAction

配合软键盘使用的操作按钮类型。

### textScaleFactor

{@template flutter.widgets.editableText.textScaleFactor}
已弃用。将在未来版本的 Flutter 中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放系数为 1.5，文本会比指定的字体大小大 50%。

默认为从环境 [MediaQuery] 获取的 [MediaQueryData.textScaleFactor]；若范围内不存在 [MediaQuery]，则默认为 1.0。
{@endtemplate}

### textScaler

{@macro flutter.painting.textPainter.textScaler}

### textWidthBasis

{@macro flutter.painting.textPainter.textWidthBasis}

### toolbarOptions

工具栏选项的配置。

默认情况下所有选项均已启用。如果 [readOnly] 为 true，粘贴和剪切将始终被禁用。如果 [obscureText] 为 true，剪切和复制将始终被禁用。如果 [readOnly] 和 [obscureText] 同时为 true，全选也会被禁用。

### undoController

控制当前可编辑文本的撤销状态。

若为 null，该组件会创建自己的 [UndoHistoryController]。
</content>
