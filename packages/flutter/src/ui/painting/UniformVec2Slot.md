---
title: UniformVec2Slot
slug: UniformVec2Slot-class
---

A binding to a uniform of type vec2. Calling [set] on this object updates the uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformVec2('uSize').set(100, 100);
}
```

See also: [FragmentShader.getUniformVec2] - How [UniformVec2Slot] instances are acquired.

## 实例方法

### set

```dart
void set(double x, double y)
```

Set the float value of the bound uniform.

