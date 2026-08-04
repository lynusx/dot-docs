---
title: MissingPluginException
slug: MissingPluginException-class
---

Thrown to indicate that a platform interaction failed to find a handling plugin.

See also:

- [MethodChannel.invokeMethod], which completes the returned future with a [MissingPluginException], if no plugin handler for the method call was found.
- [OptionalMethodChannel.invokeMethod], which completes the returned future with null, if no plugin handler for the method call was found.

## 构造函数

### new

```dart
MissingPluginException([String? message])
```

Creates a [MissingPluginException] with an optional human-readable error message.

## 实例属性

### message
A human-readable error message, possibly null.

