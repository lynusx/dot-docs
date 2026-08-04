---
title: PluginUtilities
slug: PluginUtilities-class
---

Functionality for Flutter plugin authors.

See also:

- [IsolateNameServer], which provides utilities for dealing with [Isolate]s.

## 静态方法

### getCallbackFromHandle

```dart
Function? getCallbackFromHandle(CallbackHandle handle)
```

Get a tear-off of a named top-level or static callback represented by a handle.

The `handle` argument must not be null.

If `handle` is not a valid handle returned by [PluginUtilities.getCallbackHandle], null is returned. Otherwise, a tear-off of the callback associated with `handle` is returned.

### getCallbackHandle

```dart
CallbackHandle? getCallbackHandle(Function callback)
```

Get a handle to a named top-level or static callback function which can be easily passed between isolates.

The `callback` argument must not be null.

Returns a [CallbackHandle] that can be provided to [PluginUtilities.getCallbackFromHandle] to retrieve a tear-off of the original callback. If `callback` is not a top-level or static function, null is returned.

