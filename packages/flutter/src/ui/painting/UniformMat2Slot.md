---
title: UniformMat2Slot
slug: UniformMat2Slot-class
---

A binding to a uniform of type mat2. Calling [set] on this object updates the uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat2('uIdentity').set(
    1.0, 0.0,
    0.0, 1.0
  );
}
```

See also: [FragmentShader.getUniformMat2] - How [UniformMat2Slot] instances are acquired.

## 实例方法

### set

```dart
void set(double m00, double m01, double m10, double m11)
```

Set the float value of the matrix in row-major order.

