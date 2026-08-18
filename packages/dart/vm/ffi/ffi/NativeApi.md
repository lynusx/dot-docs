---
title: NativeApi
slug: NativeApi-class
---

Utilities for accessing the Dart VM API from Dart code or from C code via `dart_api_dl.h`.

## 静态属性

### closeNativePort

no setter
A function pointer to `bool Dart_CloseNativePort(Dart_Port native_port_id)` in `dart_native_api.h`.

### initializeApiDLData

no setter
Pass this to `Dart_InitializeApiDL` in your native code to enable using the symbols in `dart_api_dl.h`.

### majorVersion

no setter
On breaking changes the major version is increased.

The versioning covers the API surface in `dart_api_dl.h`.

### minorVersion

no setter
On backwards compatible changes the minor version is increased.

The versioning covers the API surface in `dart_api_dl.h`.

### newNativePort

no setter
A function pointer to

```c
Dart_Port Dart_NewNativePort(const char* name,
                             Dart_NativeMessageHandler handler,
                             bool handle_concurrently)
```

in `dart_native_api.h`.

### postCObject

no setter
A function pointer to `bool Dart_PostCObject(Dart_Port port_id, Dart_CObject* message)` in `dart_native_api.h`.
