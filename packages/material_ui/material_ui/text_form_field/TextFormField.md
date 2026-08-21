---
title: TextFormField
slug: TextFormField-class
---

一个包含 [TextField] 的 [FormField]。

此组件是将 [TextField] 组件包裹在 [FormField] 中的一个便捷组件。

不需要 [Form] 祖先节点。[Form] 允许一次性保存、重置或校验多个字段。要在没有 [Form] 的情况下使用，可以向构造函数传入一个 `GlobalKey<FormFieldState>`（参见 [GlobalKey]），并使用 [GlobalKey.currentState] 保存或重置该表单字段。

当指定了 [controller] 时，其 [TextEditingController.text] 定义了 [initialValue]。如果此 [FormField] 是某个懒加载构建其子组件的滚动容器（如 [ListView] 或 [CustomScrollView]）的一部分，则应指定 [controller]。该控制器的生命周期应由滚动容器的某个有状态组件祖先节点管理。

如果未指定 [controller]，可以使用 [initialValue] 为自动生成的控制器提供一个初始值。

{@macro cupertino_ui.textfield.wantKeepAlive}

请记住，在不再需要 [TextEditingController] 时调用其 [TextEditingController.dispose]。这样可以确保该对象所使用的所有资源都被释放。

默认情况下，`decoration` 会将当前上下文中所处环境的 [InputDecorationThemeData] 应用于 [InputDecoration]，参见 [InputDecoration.applyDefaults]。

有关各个参数的文档，请参阅 [TextField]。

<callout-box>

创建一个带有 [InputDecoration] 和校验函数的 [TextFormField]。

![如果用户输入了有效文本，TextField 会正常显示，不会向用户显示任何警告](https://flutter.github.io/assets-for-api-docs/assets/material/text_form_field.png)

![如果用户输入了无效文本，校验函数返回的错误消息会以深红色显示在输入框下方](https://flutter.github.io/assets-for-api-docs/assets/material/text_form_field_error.png)

```dart
TextFormField(
  decoration: const InputDecoration(
    icon: Icon(Icons.person),
    hintText: 'What do people call you?',
    labelText: 'Name *',
  ),
  onSaved: (String? value) {
    // 这一段可选代码可用于在用户保存表单时
    // 运行相应的代码。
  },
  validator: (String? value) {
    return (value != null && value.contains('@')) ? 'Do not use the @ char.' : null;
  },
)
```

</callout-box>

<callout-box>

此示例展示了当用户按下空格键时如何将焦点移动到下一个字段。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_form_field/text_form_field.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何在完成一次异步调用后强制为字段设置错误文本。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_form_field/text_form_field.2.dart#body}

</callout-box>

另请参阅：

- <https://material.io/design/components/text-fields.html>
- [TextField]，不含 [Form] 集成的底层文本框。
- [InputDecorator]，用于显示环绕实际文本编辑组件的标签和其他视觉元素。
- 可以在我们的[实用手册](https://docs.flutter.dev/cookbook/forms/text-field-changes#2-use-a-texteditingcontroller)中了解如何使用 [TextEditingController]。

## 构造函数

### new

```dart
TextFormField({
  super.key,
  Object groupId = EditableText,
  TextEditingController? controller,
  String? initialValue,
  FocusNode? focusNode,
  super.forceErrorText,
  InputDecoration? decoration = const InputDecoration(),
  TextInputType? keyboardType,
  TextCapitalization textCapitalization = TextCapitalization.none,
  TextInputAction? textInputAction,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextDirection? textDirection,
  TextAlign textAlign = TextAlign.start,
  TextAlignVertical? textAlignVertical,
  bool autofocus = false,
  bool readOnly = false,
  @Deprecated(
    'Use `contextMenuBuilder` instead. '
    'This feature was deprecated after v3.3.0-0.5.pre.',
  )
  ToolbarOptions? toolbarOptions,
  bool? showCursor,
  String obscuringCharacter = '•',
  bool obscureText = false,
  bool autocorrect = true,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
  bool enableSuggestions = true,
  MaxLengthEnforcement? maxLengthEnforcement,
  int? maxLines = 1,
  int? minLines,
  bool expands = false,
  int? maxLength,
  ValueChanged<String>? onChanged,
  GestureTapCallback? onTap,
  bool onTapAlwaysCalled = false,
  TapRegionCallback? onTapOutside,
  TapRegionUpCallback? onTapUpOutside,
  VoidCallback? onEditingComplete,
  ValueChanged<String>? onFieldSubmitted,
  super.onSaved,
  super.validator,
  super.errorBuilder,
  List<TextInputFormatter>? inputFormatters,
  bool? enabled,
  bool? ignorePointers,
  double cursorWidth = 2.0,
  double? cursorHeight,
  Radius? cursorRadius,
  Color? cursorColor,
  Color? cursorErrorColor,
  Brightness? keyboardAppearance,
  EdgeInsets scrollPadding = const EdgeInsets.all(20.0),
  bool? enableInteractiveSelection,
  bool? selectAllOnFocus,
  TextSelectionControls? selectionControls,
  InputCounterWidgetBuilder? buildCounter,
  ScrollPhysics? scrollPhysics,
  Iterable<String>? autofillHints,
  AutovalidateMode? autovalidateMode,
  ScrollController? scrollController,
  super.restorationId,
  bool enableIMEPersonalizedLearning = true,
  MouseCursor? mouseCursor,
  EditableTextContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  SpellCheckConfiguration? spellCheckConfiguration,
  TextMagnifierConfiguration? magnifierConfiguration,
  UndoHistoryController? undoController,
  AppPrivateCommandCallback? onAppPrivateCommand,
  bool? cursorOpacityAnimates,
  ui.BoxHeightStyle? selectionHeightStyle,
  ui.BoxWidthStyle? selectionWidthStyle,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ContentInsertionConfiguration? contentInsertionConfiguration,
  MaterialStatesController? statesController,
  Clip clipBehavior = Clip.hardEdge,
  @Deprecated(
    'Use `stylusHandwritingEnabled` instead. '
    'This feature was deprecated after v3.27.0-0.2.pre.',
  )
  bool scribbleEnabled = true,
  bool stylusHandwritingEnabled =
      EditableText.defaultStylusHandwritingEnabled,
  bool canRequestFocus = true,
  List<Locale>? hintLocales,
})
```

创建一个包含 [TextField] 的 [FormField]。

当指定了 [controller] 时，[initialValue] 必须为 null（默认值）。如果 [controller] 为 null，则会自动构造一个 [TextEditingController]，并将其 `text` 初始化为 [initialValue] 或空字符串。

有关各个参数的文档，请参阅 [TextField] 类及其构造函数 [TextField.new]。

## 实例属性

### controller

控制正在编辑的文本。

如果为 null，此组件会创建自己的 [TextEditingController]，并以 [initialValue] 初始化其 [TextEditingController.text]。

### groupId

{@macro flutter.widgets.editableText.groupId}

### onChanged

{@macro cupertino_ui.TextFormField.onChanged}
