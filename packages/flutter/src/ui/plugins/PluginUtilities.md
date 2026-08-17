---
title: PluginUtilities
slug: PluginUtilities-class
---

供 Flutter 插件作者使用的功能。

另请参阅：

- [IsolateNameServer]，提供用于处理 [Isolate] 的工具方法。

## 静态方法

### getCallbackFromHandle

```dart
Function? getCallbackFromHandle(CallbackHandle handle)
```

获取一个句柄所代表的具名顶层函数或静态回调的 tear-off。

`handle` 参数不能为空。

如果 `handle` 不是 [PluginUtilities.getCallbackHandle] 返回的合法句柄，则返回空；否则返回与 `handle` 关联的回调的 tear-off。

### getCallbackHandle

```dart
CallbackHandle? getCallbackHandle(Function callback)
```

获取一个指向具名顶层函数或静态回调函数的句柄，该句柄可以方便地在 isolate 之间传递。

`callback` 参数不能为空。

返回一个 [CallbackHandle]，可传给 [PluginUtilities.getCallbackFromHandle] 以获取原始回调的 tear-off。如果 `callback` 不是顶层函数或静态函数，则返回空。
