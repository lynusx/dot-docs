---
title: UniformMat4Slot
slug: UniformMat4Slot-class
---

A binding to a uniform of type mat4. Calling [set] on this object updates the uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat4('uIdentity').set(
    1.0, 0.0, 0.0, 0.0,
    0.0, 1.0, 0.0, 0.0,
    0.0, 0.0, 1.0, 0.0,
    0.0, 0.0, 0.0, 1.0
  );
}
```

See also: [FragmentShader.getUniformMat4] - How [UniformMat4Slot] instances are acquired.

## 实例方法

### set

```dart
void set(
  double m00,
  double m01,
  double m02,
  double m03,
  double m10,
  double m11,
  double m12,
  double m13,
  double m20,
  double m21,
  double m22,
  double m23,
  double m30,
  double m31,
  double m32,
  double m33,
)
```

Set the float value of the matrix in row-major order.

