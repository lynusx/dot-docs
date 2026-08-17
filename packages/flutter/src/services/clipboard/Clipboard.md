---
title: Clipboard
slug: Clipboard-class
---

用于与系统剪贴板交互的工具方法。

## 静态属性

### kTextPlain

纯文本数据格式字符串。

与 [getData] 一起使用。

## 静态方法

### getData

```dart
Future<ClipboardData?> getData(String format)
```

从剪贴板中检索与给定格式匹配的数据。

`format` 参数指定要获取数据的媒体类型，例如 `text/plain`。

返回一个 future，如果无法获取数据，则完成结果为 null；如果能获取到，则完成结果为一个 [ClipboardData] 对象。

### hasStrings

```dart
Future<bool> hasStrings()
```

返回一个 future，当且仅当剪贴板包含字符串数据时，其完成结果为 true。

另请参阅：

- [iOS 的 hasStrings 方法](https://developer.apple.com/documentation/uikit/uipasteboard/1829416-hasstrings?language=objc)。

### setData

```dart
Future<void> setData(ClipboardData data)
```

将给定的剪贴板数据存储到剪贴板中。
