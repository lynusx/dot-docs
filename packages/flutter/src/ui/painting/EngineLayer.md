---
title: EngineLayer
slug: EngineLayer-class
---

供框架持有并在多帧之间保留一个引擎图层的句柄。

## 实例方法

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

EngineLayer 间接持有特定平台的图形资源，其中一些资源（例如图像）可能占用大量内存。应尽快释放不再使用的 EngineLayer 对象，以避免这些资源被一直保留到下一次垃圾回收。

一旦此 EngineLayer 被释放，它就不能再作为保留图层使用，也不能作为 `oldLayer` 参数传给任何接受该参数的 [SceneBuilder] 方法。

由于该原生函数会调用 Dart API（`Dart_SetNativeInstanceField`），因此不能是叶子调用。
