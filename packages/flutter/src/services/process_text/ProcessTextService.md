---
title: ProcessTextService
slug: ProcessTextService-class
---

Determines how to interact with the text processing feature.

## 实例方法

### processTextAction

```dart
Future<String?> processTextAction(
  String id,
  String text,
  bool readOnly,
)
```

Returns a [Future] that resolves to a [String] when the text action returns a transformed text or null when the text action did not return a transformed text.

The `id` parameter is the text action unique identifier returned by [queryTextActions].

The `text` parameter is the text to be processed.

The `readOnly` parameter indicates that the transformed text, if it exists, will be used as read-only.

### queryTextActions

```dart
Future<List<ProcessTextAction>> queryTextActions()
```

Returns a [Future] that resolves to a [List] of [ProcessTextAction]s containing all text processing actions available.

If there are no actions available, an empty list will be returned.

