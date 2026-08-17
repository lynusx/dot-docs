---
title: SemanticsUpdate
slug: SemanticsUpdate-class
---

表示一批语义更新的不透明对象。

要创建一个 SemanticsUpdate 对象，请使用 [SemanticsUpdateBuilder]。

可以使用 [PlatformDispatcher.updateSemantics] 方法将语义更新应用到系统保留的语义树上。

## 实例方法

### dispose

```dart
void dispose()
```

释放此语义更新占用的资源。

调用此函数后，该语义更新将无法继续使用。

由于该原生函数会调用 Dart API（`Dart_SetNativeInstanceField`），因此不能是叶子调用。
