---
title: NativeApi
slug: NativeApi-class
---

用于从 Dart 代码或通过 `dart_api_dl.h` 从 C 代码访问 Dart VM API 的工具集。

## 静态属性

### closeNativePort

无设置器
指向 `dart_native_api.h` 中 `bool Dart_CloseNativePort(Dart_Port native_port_id)` 的函数指针。

### initializeApiDLData

无设置器
在原生代码中将此值传给 `Dart_InitializeApiDL`，以启用 `dart_api_dl.h` 中的符号。

### majorVersion

无设置器
出现破坏性变更时，主版本号会递增。

版本号涵盖 `dart_api_dl.h` 中的 API 接口。

### minorVersion

无设置器
出现向后兼容的变更时，次版本号会递增。

版本号涵盖 `dart_api_dl.h` 中的 API 接口。

### newNativePort

无设置器
指向以下函数的函数指针：

```c
Dart_Port Dart_NewNativePort(const char* name,
                             Dart_NativeMessageHandler handler,
                             bool handle_concurrently)
```

位于 `dart_native_api.h` 中。

### postCObject

无设置器
指向 `dart_native_api.h` 中 `bool Dart_PostCObject(Dart_Port port_id, Dart_CObject* message)` 的函数指针。
