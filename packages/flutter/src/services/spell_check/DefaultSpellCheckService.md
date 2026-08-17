---
title: DefaultSpellCheckService
slug: DefaultSpellCheckService-class
---

默认用于获取文本输入拼写检查结果的服务。

任何组件都可以使用此类的实例，通过调用 `fetchSpellCheckSuggestions(locale, text)` 来对文本进行拼写检查。目前仅 Android 和 iOS 支持此功能。

另请参阅：

- [SpellCheckService]，此类实现的服务，可以被重写以供 [EditableText] 使用。
- [EditableText]，可能会使用此服务来获取结果。

## 构造函数

### new

```dart
DefaultSpellCheckService()
```

创建一个服务，通过 spell check [MethodChannel] 进行通信，默认对文本输入进行拼写检查。

## 静态方法

### mergeResults

```dart
List<SuggestionSpan> mergeResults(
  List<SuggestionSpan> oldResults,
  List<SuggestionSpan> newResults,
)
```

合并两个拼写检查 [SuggestionSpan] 列表。

用于文本没有变化、但从 shell 端收到的拼写检查结果发生了变化的情况。这种情况是由某些输入法（例如 GBoard）在拼写检查文本时忽略组合区域（composing region）所导致的。

假定作为参数提供的两个列表都按范围起始位置排序，且两个 [SuggestionSpan] 列表针对的是同一段文本。

## 实例属性

### lastSavedResults

从 shell 端收到的最后一批结果。

### spellCheckChannel

用于与 shell 端通信、完成拼写检查请求的通道。
