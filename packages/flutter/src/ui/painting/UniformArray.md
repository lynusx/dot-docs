---
title: UniformArray
slug: UniformArray-class
---

An array of bindings to uniforms of the same type T. Access elements via [] and set them individually. Example:

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformVec4Slot> colors = shader.getUniformVec4Array('uColorArray');
  colors[0].set(1.0, 0.0, 1.0, 0.3);
}
```

See also: [FragmentShader.getUniformFloatArray] - How [UniformArray<Float>] instances are acquired.

## 实例属性

### length
no setter
The number of Uniforms in the UniformArray.

## 操作符

### []

```dart
T operator [](int index)
```

Access an element of the UniformArray.

