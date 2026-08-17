---
title: TextInputConfiguration
slug: TextInputConfiguration-class
---

控制文本输入控件的视觉外观。

许多 [TextInputAction] 在 Android 和 iOS 之间是通用的。但是，如果在调试模式下提供了当前平台不支持的 [inputAction]，则在相应的文本输入连接（attach）时会抛出错误。例如，在 Android 设备上运行时提供 iOS 的 "emergencyCall" 操作，会在调试模式下导致错误。在发布模式下，不兼容的 [TextInputAction] 会被替换：在 Android 上替换为 "unspecified"，在 iOS 上替换为 "default"。可以通过检查当前平台，然后选择合适的操作，来选取恰当的 [inputAction]。

另请参阅：

- [TextInput.attach]
- [TextInputAction]

## 构造函数

### new

```dart
const TextInputConfiguration({
  int? viewId,
  TextInputType inputType = TextInputType.text,
  bool readOnly = false,
  bool obscureText = false,
  bool autocorrect = true,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
  bool enableSuggestions = true,
  bool enableInteractiveSelection = true,
  String? actionLabel,
  TextInputAction inputAction = TextInputAction.done,
  Brightness keyboardAppearance = Brightness.light,
  TextCapitalization textCapitalization = TextCapitalization.none,
  AutofillConfiguration autofillConfiguration =
      AutofillConfiguration.disabled,
  bool enableIMEPersonalizedLearning = true,
  List<String> allowedMimeTypes = const <String>[],
  bool enableDeltaModel = false,
  List<Locale>? hintLocales = const <Locale>[],
  bool? enableInlinePrediction,
})
```

为文本输入控件创建配置信息。

除 [actionLabel] 外，所有参数都有默认值。只有 [actionLabel] 可以为 null。

## 实例属性

### actionLabel

文本输入控件操作按钮中要显示的文本。

### allowedMimeTypes

{@macro flutter.widgets.contentInsertionConfiguration.allowedMimeTypes}

### autocorrect

是否启用自动更正。

默认值为 true。

### autofillConfiguration

用于自动填充的配置。

默认值为 null，此时不会向平台提供任何自动填充信息。这会阻止相应的输入字段参与由其他字段触发的自动填充。此外，在 Android 和 web 上，将 [autofillConfiguration] 设为 null 会禁用自动填充。

### enableDeltaModel

是否启用引擎以 [TextEditingDelta] 的形式向框架发送文本输入更新，而不是以单一 [TextEditingValue] 的形式发送。

启用此标志会使得从平台文本输入控件接收到细粒度的文本更新。

启用此标志时：

- 必须实现 [DeltaTextInputClient] 而不是 [TextInputClient]，才能从平台文本输入接收细粒度更新。
- 平台文本输入更新将通过 [DeltaTextInputClient.updateEditingValueWithDeltas] 传入。
- 如果在启用此属性的情况下实现的是 [TextInputClient]，会出现意料之外的行为，因为 [TextInputClient] 没有实现增量（delta）通道。

禁用此标志时：

- 如果实现的是 [DeltaTextInputClient]，编辑状态的更新将继续通过 [DeltaTextInputClient.updateEditingValue] 通道传入。
- 如果实现的是 [TextInputClient]，编辑状态的更新将通过 [TextInputClient.updateEditingValue] 传入。

默认值为 false。

### enableIMEPersonalizedLearning

{@template flutter.services.TextInputConfiguration.enableIMEPersonalizedLearning}
是否允许输入法（IME）更新个性化数据，例如输入历史和用户词典数据。

此标志仅影响 Android。iOS 上没有等效的标志。

默认值为 true。

另请参阅：

- <https://developer.android.com/reference/android/view/inputmethod/EditorInfo#IME_FLAG_NO_PERSONALIZED_LEARNING>
  {@endtemplate}

### enableInlinePrediction

{@template flutter.services.TextInputConfiguration.enableInlinePrediction}
是否启用行内预测文本。

此功能是 iOS 17 及以上版本专属的功能，在其他平台上没有效果。

默认情况下，此属性为 null，表示在 iOS 上禁用行内预测。设置此标志会覆盖平台的默认行为：为 true 时启用行内预测；为 false 时禁用。
{@endtemplate}

### enableInteractiveSelection

用户是否可以更改其选区。

此标志仅影响 iOS 的 VoiceOver。在 Android TalkBack 上，选区变化通过语义化操作发送，并直接从组件层面禁用。

默认值为 true。

### enableSuggestions

{@template flutter.services.TextInputConfiguration.enableSuggestions}
是否在用户输入时显示输入建议。

此标志仅影响 Android。在 iOS 上，建议直接与 [autocorrect] 关联，因此只有当 [autocorrect] 为 true 时才会显示建议。在 Android 上，自动更正和建议是分别控制的。

默认值为 true。

另请参阅：

- <https://developer.android.com/reference/android/text/InputType.html#TYPE_TEXT_FLAG_NO_SUGGESTIONS>
  {@endtemplate}

### hintLocales

{@template flutter.services.TextInputConfiguration.hintLocales}
用户预期使用的语言列表。

这个特殊的“提示”主要（但不限于）可用于多语言用户，他们希望输入法根据编辑器上下文切换语言。

传入空列表表示明确不设置特定提示的意图。

默认值为 null，表示对键盘语言没有偏好。

此设置仅在运行 API 24 及以上版本的 Android 设备上生效。

另请参阅：

- <https://developer.android.com/reference/android/view/inputmethod/EditorInfo#hintLocales>
  {@endtemplate}

### inputAction

为输入法（IME）操作按钮请求何种操作。

### inputType

文本输入控件要针对哪种类型的信息进行优化。

### keyboardAppearance

键盘的外观。

此设置仅在 iOS 设备上生效。

默认值为 [Brightness.light]。

### obscureText

是否隐藏正在编辑的文本（例如用于密码）。

默认值为 false。

### readOnly

文本框是否可以编辑。

默认值为 false。

### smartDashesType

{@template flutter.services.TextInputConfiguration.smartDashesType}
是否允许平台自动格式化破折号。

此标志仅影响 iOS 11 及以上版本。它会在引擎中设置 [`UITextSmartDashesType`](https://developer.apple.com/documentation/uikit/uitextsmartdashestype?language=objc)。为 true 时传入 [`UITextSmartDashesTypeYes`](https://developer.apple.com/documentation/uikit/uitextsmartdashestype/uitextsmartdashestypeyes?language=objc)，为 false 时传入 [`UITextSmartDashesTypeNo`](https://developer.apple.com/documentation/uikit/uitextsmartdashestype/uitextsmartdashestypeno?language=objc)。

举例来说，此功能会将两个连续的连字符自动替换为一个短破折号，将三个连续的连字符替换为一个长破折号。

默认值为 true，除非 [obscureText] 为 true，此时默认值为 false。这是为了避免密码输入框接收到自动格式化字符的问题。

另请参阅：

- [smartQuotesType]
- <https://developer.apple.com/documentation/uikit/uitextinputtraits>
  {@endtemplate}

### smartQuotesType

{@template flutter.services.TextInputConfiguration.smartQuotesType}
是否允许平台自动格式化引号。

此标志仅影响 iOS。它会在引擎中设置 [`UITextSmartQuotesType`](https://developer.apple.com/documentation/uikit/uitextsmartquotestype?language=objc)。为 true 时传入 [`UITextSmartQuotesTypeYes`](https://developer.apple.com/documentation/uikit/uitextsmartquotestype/uitextsmartquotestypeyes?language=objc)，为 false 时传入 [`UITextSmartQuotesTypeNo`](https://developer.apple.com/documentation/uikit/uitextsmartquotestype/uitextsmartquotestypeno?language=objc)。

举例来说，此功能会根据标准竖直双引号字符在单词中的位置，将其自动替换为左双引号或右双引号。

默认值为 true，除非 [obscureText] 为 true，此时默认值为 false。这是为了避免密码输入框接收到自动格式化字符的问题。

另请参阅：

- [smartDashesType]
- <https://developer.apple.com/documentation/uikit/uitextinputtraits>
  {@endtemplate}

### textCapitalization

指定平台如何自动将用户输入的文本大写。

默认值为 [TextCapitalization.none]。

另请参阅：

- [TextCapitalization]，其中描述了各种大写行为。

### viewId

文本输入所属视图的 ID。

另请参阅：

- [FlutterView]，此 ID 所指向的视图。
- [View]，一个封装 [FlutterView] 的组件。

## 实例方法

### copyWith

```dart
TextInputConfiguration copyWith({
  int? viewId,
  TextInputType? inputType,
  bool? readOnly,
  bool? obscureText,
  bool? autocorrect,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
  bool? enableSuggestions,
  bool? enableInteractiveSelection,
  String? actionLabel,
  TextInputAction? inputAction,
  Brightness? keyboardAppearance,
  TextCapitalization? textCapitalization,
  bool? enableIMEPersonalizedLearning,
  List<String>? allowedMimeTypes,
  AutofillConfiguration? autofillConfiguration,
  bool? enableDeltaModel,
  List<Locale>? hintLocales,
  bool? enableInlinePrediction,
})
```

创建此 [TextInputConfiguration] 的副本，并用给定的值替换指定字段。

### toJson

```dart
Map<String, dynamic> toJson()
```

返回此对象表示为 JSON 对象的形式。
