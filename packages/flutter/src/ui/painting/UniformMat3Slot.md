---
title: UniformMat3Slot
slug: UniformMat3Slot-class
---

A binding to a uniform of type mat3. Calling [set] on this object updates the uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat3('uIdentity').set(
    1.0, 0.0, 0.0,
    0.0, 1.0, 0.0,
    0.0, 0.0, 1.0
  );
}
```

See also: [FragmentShader.getUniformMat3] - How [UniformMat3Slot] instances are acquired.

## 实例方法

### set

```dart
void set(
  double m00,
  double m01,
  double m02,
  double m10,
  double m11,
  double m12,
  double m20,
  double m21,
  double m22,
)
```

Set the float value of the matrix in row-major order.

