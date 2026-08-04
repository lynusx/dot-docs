---
title: Shader
slug: Shader-class
---

Base class for objects such as [Gradient] and [ImageShader] which correspond to shaders as used by [Paint.shader].

## 构造函数

### _

```dart
Shader._()
```

This class is created by the engine, and should not be instantiated or extended directly.

## 实例属性

### debugDisposed
no setter
Whether [dispose] has been called.

This must only be used when asserts are enabled. Otherwise, it will throw.

## 实例方法

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

The underlying memory allocated by this object will be retained beyond this call if it is still needed by another object that has not been disposed. For example, a [Picture] that has not been disposed that refers to an [ImageShader] may keep its underlying resources alive.

Classes that override this method must call `super.dispose()`.

