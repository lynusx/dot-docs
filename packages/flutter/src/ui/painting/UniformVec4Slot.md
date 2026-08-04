---
title: UniformVec4Slot
slug: UniformVec4Slot-class
---

A binding to a uniform of type vec4. Calling [set] on this object updates the uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformVec4('uColor').set(1.0, 0.0, 1.0, 1.0);
}
```

See also: [FragmentShader.getUniformVec4] - How [UniformVec4Slot] instances are acquired.

## 实例方法

### set

```dart
void set(double x, double y, double z, double w)
```

Set the float value of the bound uniform.

