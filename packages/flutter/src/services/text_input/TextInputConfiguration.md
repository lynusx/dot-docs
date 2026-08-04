---
title: TextInputConfiguration
slug: TextInputConfiguration-class
---

Controls the visual appearance of the text input control.

Many [TextInputAction]s are common between Android and iOS. However, if an [inputAction] is provided that is not supported by the current platform in debug mode, an error will be thrown when the corresponding text input is attached. For example, providing iOS's "emergencyCall" action when running on an Android device will result in an error when in debug mode. In release mode, incompatible [TextInputAction]s are replaced either with "unspecified" on Android, or "default" on iOS. Appropriate [inputAction]s can be chosen by checking the current platform and then selecting the appropriate action.

See also:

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

Creates configuration information for a text input control.

All arguments have default values, except [actionLabel]. Only [actionLabel] may be null.

## 实例属性

### actionLabel
What text to display in the text input control's action button.

### allowedMimeTypes
{@macro flutter.widgets.contentInsertionConfiguration.allowedMimeTypes}

### autocorrect
Whether to enable autocorrection.

Defaults to true.

### autofillConfiguration
The configuration to use for autofill.

Defaults to null, in which case no autofill information will be provided to the platform. This will prevent the corresponding input field from participating in autofills triggered by other fields. Additionally, on Android and web, setting [autofillConfiguration] to null disables autofill.

### enableDeltaModel
Whether to enable that the engine sends text input updates to the framework as [TextEditingDelta]'s or as one [TextEditingValue].

Enabling this flag results in granular text updates being received from the platform's text input control.

When this is enabled:
- You must implement [DeltaTextInputClient] and not [TextInputClient] to receive granular updates from the platform's text input.
- Platform text input updates will come through [DeltaTextInputClient.updateEditingValueWithDeltas].
- If [TextInputClient] is implemented with this property enabled then you will experience unexpected behavior as [TextInputClient] does not implement a delta channel.

When this is disabled:
- If [DeltaTextInputClient] is implemented then updates for the editing state will continue to come through the [DeltaTextInputClient.updateEditingValue] channel.
- If [TextInputClient] is implemented then updates for the editing state will come through [TextInputClient.updateEditingValue].

Defaults to false.

### enableIMEPersonalizedLearning
{@template flutter.services.TextInputConfiguration.enableIMEPersonalizedLearning}
Whether to enable that the IME update personalized data such as typing history and user dictionary data.

This flag only affects Android. On iOS, there is no equivalent flag.

Defaults to true.

See also:

- <https://developer.android.com/reference/android/view/inputmethod/EditorInfo#IME_FLAG_NO_PERSONALIZED_LEARNING>
{@endtemplate}

### enableInlinePrediction
{@template flutter.services.TextInputConfiguration.enableInlinePrediction}
Whether to enable inline predictive text.

This feature is specific to iOS 17 and later. It has no effect on other platforms.

By default, this property is null, which means inline prediction is disabled on iOS. Setting this flag overrides the platform behavior: when true, inline prediction is enabled; when false, it is disabled.
{@endtemplate}

### enableInteractiveSelection
Whether a user can change its selection.

This flag only affects iOS VoiceOver. On Android Talkback, the selection change is sent through semantics actions and is directly disabled from the widget side.

Defaults to true.

### enableSuggestions
{@template flutter.services.TextInputConfiguration.enableSuggestions}
Whether to show input suggestions as the user types.

This flag only affects Android. On iOS, suggestions are tied directly to [autocorrect], so that suggestions are only shown when [autocorrect] is true. On Android autocorrection and suggestion are controlled separately.

Defaults to true.

See also:

- <https://developer.android.com/reference/android/text/InputType.html#TYPE_TEXT_FLAG_NO_SUGGESTIONS>
{@endtemplate}

### hintLocales
{@template flutter.services.TextInputConfiguration.hintLocales}
List of the languages that the user is expected to use.

This special "hint" can be used mainly for, but not limited to, multilingual users who want IMEs to switch language based on editor's context.

Pass an empty list to express the intention that a specific hint should not be set.

Defaults to null, which indicates no preference in keyboard language.

This setting is only honored on Android devices running API 24 and above.

See also:

- <https://developer.android.com/reference/android/view/inputmethod/EditorInfo#hintLocales>
{@endtemplate}

### inputAction
What kind of action to request for the action button on the IME.

### inputType
The type of information for which to optimize the text input control.

### keyboardAppearance
The appearance of the keyboard.

This setting is only honored on iOS devices.

Defaults to [Brightness.light].

### obscureText
Whether to hide the text being edited (e.g., for passwords).

Defaults to false.

### readOnly
Whether the text field can be edited or not.

Defaults to false.

### smartDashesType
{@template flutter.services.TextInputConfiguration.smartDashesType}
Whether to allow the platform to automatically format dashes.

This flag only affects iOS versions 11 and above. It sets [`UITextSmartDashesType`](https://developer.apple.com/documentation/uikit/uitextsmartdashestype?language=objc) in the engine. When true, it passes [`UITextSmartDashesTypeYes`](https://developer.apple.com/documentation/uikit/uitextsmartdashestype/uitextsmartdashestypeyes?language=objc), and when false, it passes [`UITextSmartDashesTypeNo`](https://developer.apple.com/documentation/uikit/uitextsmartdashestype/uitextsmartdashestypeno?language=objc).

As an example of what this does, two consecutive hyphen characters will be automatically replaced with one en dash, and three consecutive hyphens will become one em dash.

Defaults to true, unless [obscureText] is true, when it defaults to false. This is to avoid the problem where password fields receive autoformatted characters.

See also:

- [smartQuotesType]
- <https://developer.apple.com/documentation/uikit/uitextinputtraits>
{@endtemplate}

### smartQuotesType
{@template flutter.services.TextInputConfiguration.smartQuotesType}
Whether to allow the platform to automatically format quotes.

This flag only affects iOS. It sets [`UITextSmartQuotesType`](https://developer.apple.com/documentation/uikit/uitextsmartquotestype?language=objc) in the engine. When true, it passes [`UITextSmartQuotesTypeYes`](https://developer.apple.com/documentation/uikit/uitextsmartquotestype/uitextsmartquotestypeyes?language=objc), and when false, it passes [`UITextSmartQuotesTypeNo`](https://developer.apple.com/documentation/uikit/uitextsmartquotestype/uitextsmartquotestypeno?language=objc).

As an example of what this does, a standard vertical double quote character will be automatically replaced by a left or right double quote depending on its position in a word.

Defaults to true, unless [obscureText] is true, when it defaults to false. This is to avoid the problem where password fields receive autoformatted characters.

See also:

- [smartDashesType]
- <https://developer.apple.com/documentation/uikit/uitextinputtraits>
{@endtemplate}

### textCapitalization
Specifies how platforms may automatically capitalize text entered by the user.

Defaults to [TextCapitalization.none].

See also:

- [TextCapitalization], for a description of each capitalization behavior.

### viewId
The ID of the view that the text input belongs to.

See also:

- [FlutterView], which is the view that the ID points to.
- [View], which is a widget that wraps a [FlutterView].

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

Creates a copy of this [TextInputConfiguration] with the given fields replaced with new values.

### toJson

```dart
Map<String, dynamic> toJson()
```

Returns a representation of this object as a JSON object.

