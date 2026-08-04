---
title: UniformVec3Slot
slug: UniformVec3Slot-class
---

A binding to a uniform of type vec3. Calling [set] on this object updates the uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader, double time) {
  shader.getUniformVec3('uScaledTime').set(time, time*0.1, time*0.01);
}
```

See also: [FragmentShader.getUniformVec3] - How [UniformVec3Slot] instances are acquired.

## 实例方法

### set

```dart
void set(double x, double y, double z)
```

Set the float value of the bound uniform.

