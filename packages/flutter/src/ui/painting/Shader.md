---
title: Shader
slug: Shader-class
---

[Gradient]、[ImageShader] 等对象的基类，这些对象对应 [Paint.shader] 所使用的着色器。

## 构造函数

### _

```dart
Shader._()
```

此类由引擎创建，不应直接实例化或继承。

## 实例属性

### debugDisposed

无设置器（no setter）
是否已调用过 [dispose]。

此属性只能在启用断言时使用，否则会抛出异常。

## 实例方法

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

如果此对象分配的底层内存仍被另一个尚未释放的对象需要，该内存会在此调用之后继续保留。例如，一个尚未释放、引用了某个 [ImageShader] 的 [Picture]，可能会使其底层资源继续存活。

重写此方法的子类必须调用 `super.dispose()`。
