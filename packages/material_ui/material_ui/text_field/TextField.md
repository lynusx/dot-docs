---
title: TextField
slug: TextField-class
---

一个 Material Design 风格的文本框。

文本框让用户可以通过硬件键盘或屏幕键盘输入文本。

每当用户更改文本框中的文本时，文本框都会调用 [onChanged] 回调。如果用户表示已完成在该字段中的输入（例如，通过按下软键盘上的某个按钮），文本框会调用 [onSubmitted] 回调。

要控制文本框中显示的文本，请使用 [controller]。例如，要设置文本框的初始值，可以使用一个已包含部分文本的 [controller]。[controller] 还可以控制选区与组字区域（并观察文本、选区和组字区域的变化）。

默认情况下，文本框带有一个 [decoration]，会在文本框下方绘制一条分隔线。你可以使用 [decoration] 属性来控制装饰效果，例如添加标签或图标。如果将 [decoration] 属性设为 null，装饰会被完全移除，包括装饰为给标签预留空间而引入的额外内边距。

如果 [decoration] 不为 null（这是默认情况），文本框要求其祖先节点中必须有一个 [Material] 组件。

要将 [TextField] 与其他 [FormField] 组件一起集成到 [Form] 中，可以考虑使用 [TextFormField]。

{@macro cupertino_ui.textfield.wantKeepAlive}

请记得在不再需要 [TextEditingController] 时调用其 [TextEditingController.dispose] 方法，这能确保释放该对象所占用的所有资源。

如果该字段位于一个懒加载构建子项的滚动容器中（例如 [ListView] 或 [CustomScrollView]），则应指定一个 [controller]。该控制器的生命周期应由滚动容器的某个有状态组件祖先节点来管理。

## 隐藏输入内容

<callout-box>

此示例展示了如何创建一个会隐藏输入内容的 [TextField]。[InputDecoration] 使用 [OutlineInputBorder] 为该字段加上边框并添加了标签。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_field/text_field.0.dart#body}

</callout-box>

## 读取值

从 TextField 读取值的常见方式是使用 [onSubmitted] 回调。用户完成编辑时，该回调会作用于文本框的当前值。

<callout-box>

此示例展示了如何通过 [onSubmitted] 回调从 TextField 获取值。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_field/text_field.1.dart#body}

</callout-box>

{@macro flutter.widgets.EditableText.lifeCycle}

对于大多数应用而言，[onSubmitted] 回调已足以应对用户输入。

用户完成编辑时 [onEditingComplete] 回调也会运行。它与 [onSubmitted] 的区别在于，它有一个默认行为：更新文本控制器并让出键盘焦点。需要不同行为的应用可以重写默认的 [onEditingComplete] 回调。

请记住，你也始终可以使用 [TextEditingController.text] 从 TextField 的 [TextEditingController] 中读取当前字符串。

## 处理 emoji 及其他复杂字符

{@macro flutter.widgets.EditableText.onChanged}

在上面的实时 Dartpad 示例中，尝试在字段中输入 emoji 表情 👨‍👩‍👦 并提交。由于示例代码使用 `value.characters.length` 来测量长度，该 emoji 会被正确地计为单个字符。

{@macro flutter.widgets.editableText.showCaretOnScreen}

{@macro flutter.widgets.editableText.accessibility}

<callout-box>

此示例展示了如何设置文本框的样式，以匹配填充式或轮廓式的 Material Design 3 文本框。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_field/text_field.2.dart#body}

</callout-box>

## 滚动相关注意事项

如果此 [TextField] 不是 [Scaffold] 的后代节点，且被用在某个 [Scrollable] 或嵌套的多个 [Scrollable] 中，建议在包含此 [TextField] 的最外层根 [Scrollable] 之上放置一个 [ScrollNotificationObserver]，以确保 [TextField] 及其 [TextSelectionOverlay] 等组件的滚动协调正常工作。

<callout-box>

此示例演示了如何使用 [Shortcuts] 和 [Actions] 组件，为 [TextField] 创建一个自定义的 `Shift+Enter` 键盘快捷键，用于插入换行符。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_field/text_field.3.dart#body}

</callout-box>

另请参阅：

- [TextFormField]，它可以与 [Form] 组件集成。
- [InputDecorator]，它会显示围绕实际文本编辑组件的标签及其他可视元素。
- [EditableText]，它是 [TextField] 核心的原始文本编辑控件。除非你要实现一套完全不同的设计语言（例如 Cupertino），否则很少会直接使用 [EditableText] 组件。
- <https://material.io/design/components/text-fields.html>
- Cookbook（教程集）：[创建并设置文本框样式](https://docs.flutter.dev/cookbook/forms/text-input)
- Cookbook（教程集）：[处理文本框的更改](https://docs.flutter.dev/cookbook/forms/text-field-changes)
- Cookbook（教程集）：[获取文本框的值](https://docs.flutter.dev/cookbook/forms/retrieve-input)
- Cookbook（教程集）：[焦点与文本框](https://docs.flutter.dev/cookbook/forms/focus)

## 构造函数

### new

```dart
const TextField({
  super.key,
  Object groupId = EditableText,
  TextEditingController? controller,
  FocusNode? focusNode,
  UndoHistoryController? undoController,
  InputDecoration? decoration = const InputDecoration(),
  TextInputType? keyboardType,
  TextInputAction? textInputAction,
  TextCapitalization textCapitalization = TextCapitalization.none,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign textAlign = TextAlign.start,
  TextAlignVertical? textAlignVertical,
  TextDirection? textDirection,
  bool readOnly = false,
  ToolbarOptions? toolbarOptions,
  bool? showCursor,
  bool autofocus = false,
  MaterialStatesController? statesController,
  String obscuringCharacter = '•',
  bool obscureText = false,
  bool? autocorrect,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
  bool enableSuggestions = true,
  int? maxLines = 1,
  int? minLines,
  bool expands = false,
  int? maxLength,
  MaxLengthEnforcement? maxLengthEnforcement,
  ValueChanged<String>? onChanged,
  VoidCallback? onEditingComplete,
  ValueChanged<String>? onSubmitted,
  AppPrivateCommandCallback? onAppPrivateCommand,
  List<TextInputFormatter>? inputFormatters,
  bool? enabled,
  bool? ignorePointers,
  double cursorWidth = 2.0,
  double? cursorHeight,
  Radius? cursorRadius,
  bool? cursorOpacityAnimates,
  Color? cursorColor,
  Color? cursorErrorColor,
  ui.BoxHeightStyle? selectionHeightStyle,
  ui.BoxWidthStyle? selectionWidthStyle,
  Brightness? keyboardAppearance,
  EdgeInsets scrollPadding = const EdgeInsets.all(20.0),
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool? enableInteractiveSelection,
  bool? selectAllOnFocus,
  TextSelectionControls? selectionControls,
  GestureTapCallback? onTap,
  bool onTapAlwaysCalled = false,
  TapRegionCallback? onTapOutside,
  TapRegionUpCallback? onTapUpOutside,
  MouseCursor? mouseCursor,
  InputCounterWidgetBuilder? buildCounter,
  ScrollController? scrollController,
  ScrollPhysics? scrollPhysics,
  Iterable<String>? autofillHints = const <String>[],
  ContentInsertionConfiguration? contentInsertionConfiguration,
  Clip clipBehavior = Clip.hardEdge,
  String? restorationId,
  bool scribbleEnabled = true,
  bool stylusHandwritingEnabled =
      EditableText.defaultStylusHandwritingEnabled,
  bool enableIMEPersonalizedLearning = true,
  bool? enableInlinePrediction,
  EditableTextContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  bool canRequestFocus = true,
  SpellCheckConfiguration? spellCheckConfiguration,
  TextMagnifierConfiguration? magnifierConfiguration,
  List<Locale>? hintLocales,
})
```

创建一个 Material Design 文本框。

如果 [decoration] 不为 null（这是默认情况），文本框要求其祖先节点中必须有一个 [Material] 组件。

若要完全移除装饰（包括装饰为给标签预留空间而引入的额外内边距），请将 [decoration] 设为 null。

[maxLines] 属性可设为 null 以取消对行数的限制。默认值为 1，表示这是单行文本框。[maxLines] 不能为 0。

[maxLength] 属性默认为 null，表示对文本框中允许输入的字符数不做限制。如果设置了 [maxLength]，字段下方会显示一个字符计数器，展示已输入的字符数。如果该值设为正整数，还会显示允许输入的最大字符数。如果该值设为 [TextField.noMaxLength]，则只显示当前长度。

输入达到 [maxLength] 个字符后，除非将 [maxLengthEnforcement] 设为 [MaxLengthEnforcement.none]，否则后续输入会被忽略。文本框通过 [LengthLimitingTextInputFormatter] 强制执行该长度限制，该限制器会在提供的 [inputFormatters]（如果有）之后被求值。[maxLength] 的值必须为 null 或大于零。

如果将 [maxLengthEnforcement] 设为 [MaxLengthEnforcement.none]，则允许输入超过 [maxLength] 的字符数，并且当超出限制时，错误计数器和分隔线会切换为 [decoration].errorStyle 的样式。

如果 [showCursor] 为 false，或者 [showCursor] 为 null（默认值）且 [readOnly] 为 true，则不会显示文本光标。

[selectionHeightStyle] 和 [selectionWidthStyle] 属性可用于更改选区高亮的形状。这两个属性分别默认为 [EditableText.defaultSelectionHeightStyle] 和 [EditableText.defaultSelectionHeightStyle]。

另请参阅：

- [maxLength]，其中讨论了"字符数"的精确含义，以及它可能与直觉理解有何不同。

## 静态属性

### materialMisspelledTextStyle

用于以 Material 风格标示拼写错误单词的 [TextStyle]。

另请参阅：

- [SpellCheckConfiguration.misspelledTextStyle]，用于标记拼写错误单词的配置样式。
- [CupertinoTextField.cupertinoMisspelledTextStyle]，用于以 Cupertino 风格标记拼写错误单词的配置样式。

### noMaxLength

如果 [maxLength] 被设为此值，则字符计数器只显示"当前已输入长度"部分。

## 静态方法

### defaultSpellCheckSuggestionsToolbarBuilder

```dart
Widget defaultSpellCheckSuggestionsToolbarBuilder(
  BuildContext context,
  EditableTextState editableTextState,
)
```

[TextField] 拼写检查建议工具栏的默认构建器。

在 Apple 平台上会构建 iOS 风格的工具栏，在其他所有平台上则构建 Android 风格的工具栏。

另请参阅：

- [spellCheckConfiguration]，通常在 [TextField] 中通过它来指定此构建器。
- [SpellCheckConfiguration.spellCheckSuggestionsToolbarBuilder]，此构建器是该参数在 [TextField] 中的默认值。
- [CupertinoTextField.defaultSpellCheckSuggestionsToolbarBuilder]，与此类似，但指定的是 [CupertinoTextField] 的默认值。

### inferAndroidSpellCheckConfiguration

```dart
SpellCheckConfiguration inferAndroidSpellCheckConfiguration(
  SpellCheckConfiguration? configuration,
)
```

返回一个新的 [SpellCheckConfiguration]，其中给定配置里所有缺失的值都已替换为 Android 平台的默认值。

## 实例属性

### autocorrect

{@macro flutter.widgets.editableText.autocorrect}

### autofillHints

{@macro flutter.widgets.editableText.autofillHints}
{@macro flutter.services.AutofillConfiguration.autofillHints}

### autofocus

{@macro flutter.widgets.editableText.autofocus}

### buildCounter

用于生成自定义 [InputDecoration.counter] 组件的回调。

有关传入参数的说明，请参阅 [InputCounterWidgetBuilder]。返回的组件会被放置在分隔线下方，取代指定 [InputDecoration.counterText] 时构建的默认组件。

返回的组件会被包裹在一个 [Semantics] 组件中以支持无障碍访问，但它本身也需要具备可访问性。例如，如果返回的是 Text 组件，请设置其 [Text.semanticsLabel] 属性。

<callout-box>

```dart
Widget counter(
  BuildContext context,
  {
    required int currentLength,
    required int? maxLength,
    required bool isFocused,
  }
) {
  return Text(
    '$currentLength of $maxLength characters',
    semanticsLabel: 'character count',
  );
}
```

</callout-box>

如果 buildCounter 返回 null，则不会创建计数器，也不会创建 Semantics 组件。

### canRequestFocus

决定此文本框是否可以请求主焦点。

默认为 true。如果为 false，文本框在被点击或其上下文菜单显示时都不会请求焦点。如果为 false，则无法通过 Tab 键将焦点移到该文本框上。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### contentInsertionConfiguration

通过系统输入法插入的媒体内容的处理器配置。

更多信息请参阅 [EditableText.contentInsertionConfiguration]。

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

如果未提供，将根据平台构建一个默认菜单。

另请参阅：

- [AdaptiveTextSelectionToolbar]，默认情况下即由它构建。
- [BrowserContextMenu]，它可以禁用 Web 端浏览器自带的上下文菜单，转而显示由 Flutter 渲染的上下文菜单。

### controller

控制正在编辑的文本。

如果为 null，该组件会自行创建一个 [TextEditingController]。

### cursorColor

光标的颜色。

光标标示了字段中当前的文本插入位置。

如果此值为 null，则默认使用环境中的 [DefaultSelectionStyle.cursorColor]。如果该值也为 null，且 [ThemeData.platform] 为 [TargetPlatform.iOS] 或 [TargetPlatform.macOS]，则会使用 [CupertinoThemeData.primaryColor]；否则会使用 [ThemeData.colorScheme] 的 [ColorScheme.primary] 值。

### cursorErrorColor

[InputDecorator] 显示错误状态时光标的颜色。

如果此值为 null，则默认使用 [InputDecoration.errorStyle] 的 [TextStyle.color]。如果该值也为 null，则会使用 [ThemeData.colorScheme] 的 [ColorScheme.error]。

### cursorHeight

{@macro flutter.widgets.editableText.cursorHeight}

### cursorOpacityAnimates

{@macro flutter.widgets.editableText.cursorOpacityAnimates}

### cursorRadius

{@macro flutter.widgets.editableText.cursorRadius}

### cursorWidth

{@macro flutter.widgets.editableText.cursorWidth}

### decoration

在文本框周围显示的装饰。

默认情况下会在文本框下方绘制一条水平线，但也可以配置为显示图标、标签、提示文本和错误文本。

指定为 null 可完全移除装饰（包括装饰为给标签预留空间而引入的额外内边距）。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### enableIMEPersonalizedLearning

{@macro flutter.services.TextInputConfiguration.enableIMEPersonalizedLearning}

### enableInlinePrediction

{@macro flutter.services.TextInputConfiguration.enableInlinePrediction}

### enableInteractiveSelection

{@macro flutter.widgets.editableText.enableInteractiveSelection}

### enableSuggestions

{@macro flutter.services.TextInputConfiguration.enableSuggestions}

### enabled

如果为 false，文本框将处于"禁用"状态：忽略点击操作，且其 [decoration] 会以灰色渲染。

如果此属性非 null，会覆盖 [decoration] 的 [InputDecoration.enabled] 属性。

文本框禁用时，它的所有子组件也会一并被禁用，包括 [InputDecoration.suffixIcon]。如果需要在禁用文本框的同时保持后缀图标可交互，可以考虑改用 [readOnly] 和 [enableInteractiveSelection]：

```dart
TextField(
  enabled: true,
  readOnly: true,
  enableInteractiveSelection: false,
  decoration: InputDecoration(
    suffixIcon: IconButton(
      onPressed: () {
        // 这里可以正常触发，因为 TextField 是启用状态
      },
      icon: const Icon(Icons.edit_outlined),
    ),
  ),
)
```

### expands

{@macro flutter.widgets.editableText.expands}

### focusNode

定义该组件的键盘焦点。

[focusNode] 是一个长期存在的对象，通常由某个 [StatefulWidget] 父组件管理。更多信息请参阅 [FocusNode]。

要将键盘焦点交给该组件，请提供一个 [focusNode]，然后使用当前的 [FocusScope] 来请求焦点：

```dart
FocusScope.of(context).requestFocus(myFocusNode);
```

当该组件被点击时，这一过程会自动发生。

要在该组件获得或失去焦点时收到通知，请为 [focusNode] 添加一个监听器：

```dart
myFocusNode.addListener(() { print(myFocusNode.hasFocus); });
```

如果为 null，该组件会自行创建一个 [FocusNode]。

## 键盘

请求焦点通常会使键盘弹出（如果尚未显示的话）。

在 Android 上，用户可以在不改变焦点的情况下，通过系统返回键隐藏键盘；点击文本框即可恢复键盘的显示。用户可能是要隐藏键盘并切换到实体键盘，也可能只是暂时需要把键盘挪开，以便看清被它遮住的内容。在这种情况下，再次请求焦点不会改变焦点状态，也不会让键盘重新显示。

该组件会构建一个 [EditableText]，并通过调用 [EditableTextState.requestKeyboard()] 来确保被点击时键盘会显示出来。

### groupId

{@macro flutter.widgets.editableText.groupId}

### hintLocales

{@macro flutter.services.TextInputConfiguration.hintLocales}

### ignorePointers

决定该组件是否忽略指针事件。

默认为 null；为 null 时不做任何处理。

### inputFormatters

{@macro flutter.widgets.editableText.inputFormatters}

### keyboardAppearance

键盘的外观样式。

此设置仅在 iOS 设备上生效。

如果未设置，默认使用 [ThemeData.brightness]。

### keyboardType

{@macro flutter.widgets.editableText.keyboardType}

### magnifierConfiguration

该文本框放大镜的配置。

默认情况下，会在 iOS 上构建 [CupertinoTextMagnifier]，在 Android 上构建 [TextMagnifier]，在其他所有平台上不构建任何内容。要禁用放大镜，可以考虑传入 [TextMagnifierConfiguration.disabled]。

{@macro flutter.widgets.magnifier.intro}

<callout-box>

此示例演示了如何自定义此文本框所使用的放大镜。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_field/text_field_magnifier.0.dart#body}

</callout-box>

### maxLength

文本框中允许的最大字符数（Unicode 字位簇）。

如果设置了此值，字段下方会显示一个字符计数器，展示已输入的字符数。如果设为大于 0 的数字，还会显示允许输入的最大字符数。如果设为 [TextField.noMaxLength]，则只显示当前字符数。要移除计数器，可以将 [InputDecoration.counterText] 设为空字符串，或让 [TextField.buildCounter] 回调返回 null。

输入达到 [maxLength] 个字符后，除非将 [maxLengthEnforcement] 设为 [MaxLengthEnforcement.none]，否则后续输入会被忽略。

文本框通过 [LengthLimitingTextInputFormatter] 强制执行该长度限制，该限制器会在提供的 [inputFormatters]（如果有）之后被求值。

此值必须为 null、[TextField.noMaxLength]，或大于 0。如果为 null（默认值），则对可输入的字符数没有限制。如果设为 [TextField.noMaxLength]，则不会强制执行任何限制，但仍会显示已输入的字符数。

空白字符（例如换行符、空格、制表符）也会计入字符数。

如果 [maxLengthEnforcement] 为 [MaxLengthEnforcement.none]，则允许输入超过 [maxLength] 的字符数，但当超出限制时，错误计数器和分隔线会切换为 [decoration] 的 [InputDecoration.errorStyle] 样式。

{@macro flutter.services.lengthLimitingTextInputFormatter.maxLength}

### maxLengthEnforcement

决定 [maxLength] 限制的强制执行方式。

{@macro flutter.services.textFormatter.effectiveMaxLengthEnforcement}

{@macro flutter.services.textFormatter.maxLengthEnforcement}

### maxLines

{@macro flutter.widgets.editableText.maxLines}

- [expands]，决定该字段是否应填满其父容器的高度。

### minLines

{@macro flutter.widgets.editableText.minLines}

- [expands]，决定该字段是否应填满其父容器的高度。

### mouseCursor

当鼠标指针进入或悬停在该组件上时使用的光标样式。

如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.error]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

如果此属性为 null，将使用 [WidgetStateMouseCursor.textable]。

[mouseCursor] 是 [TextField] 中唯一控制鼠标指针外观的属性。所有其他与"光标"（cursor）相关的属性指的都是文本光标，即编辑位置处通常闪烁的竖线。

### obscureText

{@macro flutter.widgets.editableText.obscureText}

### obscuringCharacter

{@macro flutter.widgets.editableText.obscuringCharacter}

### onAppPrivateCommand

{@macro flutter.widgets.editableText.onAppPrivateCommand}

### onChanged

当用户对 TextField 的值发起更改（插入或删除了文本）时调用。

更多信息请参阅 [EditableText.onChanged]。

另请参阅：

- [inputFormatters]，它们会在 [onChanged] 运行之前被调用，可以对输入值进行校验和更改（即"格式化"）。
- [onEditingComplete]、[onSubmitted]：它们是更具针对性的输入更改通知。

### onEditingComplete

{@macro flutter.widgets.editableText.onEditingComplete}

### onSubmitted

{@macro flutter.widgets.editableText.onSubmitted}

另请参阅：

- [TextInputAction.next] 和 [TextInputAction.previous]，它们会在用户完成编辑后自动将焦点转移到下一个/上一个可获取焦点的项目。

### onTap

{@macro cupertino_ui.textfield.onTap}

如果启用了 [onTapAlwaysCalled]，此回调也会在连续点击时被调用。

### onTapAlwaysCalled

决定是否应在每次点击时都调用 [onTap]。

默认为 false，此时 [onTap] 仅在每次独立的点击时被调用。启用后，[onTap] 会在每次点击（包括连续点击）时都被调用。

### onTapOutside

{@macro flutter.widgets.editableText.onTapOutside}

<callout-box>

此示例展示了如何使用 `TextFieldTapRegion` 来包裹一组用于对 [TextField] 中的值进行增减的"旋钮"按钮，同时不会导致文本框失去键盘焦点。

此示例包含一个通用的 `SpinnerField<T>` 类，你可以将其复制到自己的项目中并进行自定义。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_field/text_field_tap_region.0.dart#body}

</callout-box>

另请参阅：

- 关于区域组是如何确定的，请参阅 [TapRegion]。

### onTapUpOutside

{@macro flutter.widgets.editableText.onTapUpOutside}

### readOnly

{@macro flutter.widgets.editableText.readOnly}

### restorationId

{@macro cupertino_ui.textfield.restorationId}

### scribbleEnabled

{@macro flutter.widgets.editableText.scribbleEnabled}

### scrollController

{@macro flutter.widgets.editableText.scrollController}

### scrollPadding

{@macro flutter.widgets.editableText.scrollPadding}

### scrollPhysics

{@macro flutter.widgets.editableText.scrollPhysics}

### selectAllOnFocus

{@macro flutter.widgets.editableText.selectAllOnFocus}

### selectionControls

{@macro flutter.widgets.editableText.selectionControls}

### selectionEnabled

无 setter
{@macro flutter.widgets.editableText.selectionEnabled}

### selectionHeightStyle

控制选区高亮框的计算高度。

有关可用样式的详细信息，请参阅 [ui.BoxHeightStyle]。

### selectionWidthStyle

控制选区高亮框的计算宽度。

有关可用样式的详细信息，请参阅 [ui.BoxWidthStyle]。

### showCursor

{@macro flutter.widgets.editableText.showCursor}

### smartDashesType

{@macro flutter.services.TextInputConfiguration.smartDashesType}

### smartQuotesType

{@macro flutter.services.TextInputConfiguration.smartQuotesType}

### spellCheckConfiguration

{@macro flutter.widgets.EditableText.spellCheckConfiguration}

如果此配置中未指定 [SpellCheckConfiguration.misspelledTextStyle]，则默认使用 [materialMisspelledTextStyle]。

### statesController

以一组 [WidgetState] 来表示该组件的交互"状态"，包括 [WidgetState.disabled]、[WidgetState.hovered]、[WidgetState.error] 和 [WidgetState.focused]。

基于此类构建的类可以提供各自的 [WidgetStatesController]，并为其添加监听器。它们也可以更新控制器的 [WidgetStatesController.value]，但这只能在可以安全调用 [State.setState] 的时机进行（例如在事件处理函数中）。

控制器的 [WidgetStatesController.value] 表示组件的可视属性（通常是 [WidgetStateProperty] 值）据以解析的一组状态。它 _并非_ 组件的固有状态。组件自身需要负责确保控制器的 [WidgetStatesController.value] 与其固有状态保持同步。例如，不能通过向控制器添加 [WidgetState.focused] 来为组件请求键盘焦点。当组件获得或失去焦点时，它会 [WidgetStatesController.update] 其控制器的 [WidgetStatesController.value] 并通知监听器发生了变化。

### strutStyle

{@macro flutter.widgets.editableText.strutStyle}

### style

用于正在编辑的文本的样式。

该文本样式也会作为 [decoration] 的基础样式。

如果为 null，将使用 [TextTheme.bodyLarge]。文本框禁用时，则会改用不透明度为 0.38 的 [TextTheme.bodyLarge]。

如果为 null 且 [ThemeData.useMaterial3] 为 false，将使用 [TextTheme.titleMedium]。文本框禁用时，则会改用带有 [ThemeData.disabledColor] 的 [TextTheme.titleMedium]。

### stylusHandwritingEnabled

{@macro flutter.widgets.editableText.stylusHandwritingEnabled}

### textAlign

{@macro flutter.widgets.editableText.textAlign}

### textAlignVertical

{@macro cupertino_ui.InputDecorator.textAlignVertical}

### textCapitalization

{@macro flutter.widgets.editableText.textCapitalization}

### textDirection

{@macro flutter.widgets.editableText.textDirection}

### textInputAction

{@template material_ui.TextField.textInputAction}
键盘所使用的动作按钮类型。

如果 [keyboardType] 为 [TextInputType.multiline]，默认为 [TextInputAction.newline]；否则默认为 [TextInputAction.done]。
{@endtemplate}

### toolbarOptions

工具栏选项的配置。

如果未设置，全选和粘贴默认会被启用。如果 [obscureText] 为 true，复制和剪切会被禁用。如果 [readOnly] 为 true，则无论如何粘贴和剪切都会被禁用。

### undoController

{@macro flutter.widgets.undoHistory.controller}
