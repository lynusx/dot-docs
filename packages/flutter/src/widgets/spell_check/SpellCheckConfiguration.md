---
title: SpellCheckConfiguration
slug: SpellCheckConfiguration-class
---

控制文本输入的拼写检查执行方式。

此配置决定了用于获取 [List<SuggestionSpan>] 拼写检查结果的 [SpellCheckService]，以及用于在文本输入中标记拼写错误单词的 [TextStyle]。

## 构造函数

### new

```dart
const SpellCheckConfiguration({
  SpellCheckService? spellCheckService,
  Color? misspelledSelectionColor,
  TextStyle? misspelledTextStyle,
  EditableTextContextMenuBuilder? spellCheckSuggestionsToolbarBuilder,
})
```

创建一个指定拼写检查所用服务和建议处理器的配置。

### disabled

```dart
const SpellCheckConfiguration.disabled()
```

创建一个禁用拼写检查的配置。

## 实例属性

### misspelledSelectionColor

当拼写检查正在为拼写错误的单词显示建议时，用于绘制选区高亮的颜色。

例如，在 iOS 上，拼写检查菜单显示时选区会呈现红色。

### misspelledTextStyle

用于标示拼写错误单词的样式。

将其设为可空是为了让 [EditableText] 的特定样式包装器可以自行推断该值，但如果此配置被直接提供给 [EditableText]，则必须指定该值，否则构造时会因断言错误而失败。

### spellCheckEnabled

无 setter
该配置是否应启用或禁用拼写检查。

### spellCheckService

用于获取文本输入拼写检查结果的服务。

### spellCheckSuggestionsToolbarBuilder

构建用于显示拼写错误单词建议的工具栏。

## 实例方法

### copyWith

```dart
SpellCheckConfiguration copyWith({
  SpellCheckService? spellCheckService,
  Color? misspelledSelectionColor,
  TextStyle? misspelledTextStyle,
  EditableTextContextMenuBuilder? spellCheckSuggestionsToolbarBuilder,
})
```

返回当前 [SpellCheckConfiguration] 实例的一个副本，并应用指定的覆盖值。
