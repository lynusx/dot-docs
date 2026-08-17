---
title: ProcessTextService
slug: ProcessTextService-class
---

决定如何与文本处理功能进行交互。

## 实例方法

### processTextAction

```dart
Future<String?> processTextAction(
  String id,
  String text,
  bool readOnly,
)
```

返回一个 [Future]：如果该文本操作返回了转换后的文本，则解析为一个 [String]；如果没有返回转换后的文本，则解析为 null。

`id` 参数是 [queryTextActions] 返回的文本操作唯一标识符。

`text` 参数是待处理的文本。

`readOnly` 参数指示转换后的文本（如果存在）将以只读方式使用。

### queryTextActions

```dart
Future<List<ProcessTextAction>> queryTextActions()
```

返回一个 [Future]，解析为一个包含所有可用文本处理操作的 [ProcessTextAction] [List]。

如果没有可用的操作，将返回一个空列表。

