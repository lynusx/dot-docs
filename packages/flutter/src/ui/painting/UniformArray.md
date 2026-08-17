---
title: UniformArray
slug: UniformArray-class
---

一组指向同一类型 T 的 uniform 绑定的数组。通过 `[]` 访问各个元素，并可分别对其赋值。示例：

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformVec4Slot> colors = shader.getUniformVec4Array('uColorArray');
  colors[0].set(1.0, 0.0, 1.0, 0.3);
}
```

另请参阅：[FragmentShader.getUniformFloatArray]——[UniformArray\<Float\>] 实例的获取方式。

## 实例属性

### length

无设置器（no setter）
UniformArray 中 Uniform 的数量。

## 操作符

### []

```dart
T operator [](int index)
```

访问 UniformArray 中的一个元素。
