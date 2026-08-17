---
title: AutofillConfiguration
slug: AutofillConfiguration-class
---

代表一个 [AutofillClient] 的自动填充相关信息集合。

通常用于 [TextInputConfiguration.autofillConfiguration]。

## 构造函数

### new

```dart
const AutofillConfiguration({
  required String uniqueIdentifier,
  required List<String> autofillHints,
  required TextEditingValue currentEditingValue,
  String? hintText,
})
```

创建可发送给平台的自动填充相关配置信息。

## 静态属性

### disabled

一个 [AutofillConfiguration]，表示该 [AutofillClient] 不希望被自动填充。

## 实例属性

### autofillHints

一组字符串，帮助自动填充服务识别该 [AutofillClient] 的类型。

{@template flutter.services.AutofillConfiguration.autofillHints}
为获得最佳效果，提示字符串需要能被平台的自动填充服务理解。常用的提示字符串值可以在 [AutofillHints] 中找到，其中也说明了它们在不同平台上的可用性。

如果一个可自动填充的输入字段需要使用自定义提示，且该提示在不同平台上要转换为不同的字符串，最简单的做法是根据 [defaultTargetPlatform] 的值返回不同的提示字符串。

列表中的每个提示（如果没有被忽略）都会被转换为其自动填充服务所理解的平台自动填充提示类型：

- 在 iOS 上，只有列表中的第一个提示会被采用。该提示会被转换为 [UITextContentType](https://developer.apple.com/documentation/uikit/uitextcontenttype)。

- 在 Android 上，列表中的所有提示都会被转换为 Android 提示字符串。

- 在 Web 上，只有第一个提示会被采用，并会被转换为“autocomplete”字符串。

提供一个在平台上预定义的自动填充提示，并不会自动使该输入字段获得自动填充资格。最终，是否适合自动填充以及自动填充的候选项是什么，取决于当前负责的自动填充服务。

另请参阅：

- [AutofillHints]，一份在至少一个平台上预定义的自动填充提示字符串列表。

- [UITextContentType](https://developer.apple.com/documentation/uikit/uitextcontenttype)，其 iOS 对应项。

- Android 的 [autofillHints](<https://developer.android.com/reference/android/view/View#setAutofillHints(java.lang.String...)>)，其 Android 对应项。

- [autocomplete](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete) 属性，其 Web 对应项。
  {@endtemplate}

### currentEditingValue

该 [AutofillClient] 当前的 [TextEditingValue]。

### enabled

该 [AutofillClient] 是否应启用自动填充。

若要获取一个已禁用的 [AutofillConfiguration]，请使用 [disabled]。

### hintText

放置在视图上的可选提示文本，通常用于提示该字段接受哪种类型的输入，例如“在此输入你的密码”。

如果开发者没有指定任何 [autofillHints]，[hintText] 可以为平台自动填充服务提供有用的指示。

### uniqueIdentifier

唯一标识当前 [AutofillClient] 的字符串。

该标识符需要在 [AutofillScope] 内保持唯一，[AutofillClient] 才能收到正确的自动填充值。

## 实例方法

### toJson

```dart
Map<String, dynamic>? toJson()
```

以 JSON 对象的形式返回此对象的表示。
